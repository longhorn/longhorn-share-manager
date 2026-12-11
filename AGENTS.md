# Longhorn Share Manager: guide for contributors and coding agents

This file is the single source of truth for humans and coding agents (GitHub
Copilot, Claude, Cursor, etc.) working on `longhorn-share-manager`. When it
disagrees with a tool-specific file, this file wins.

Read [Rules for changes](#rules-for-changes), [Build, test and validate](#build-test-and-validate)
and [Commits and pull requests](#commits-and-pull-requests) before changing
anything, and [Code review](#code-review) before reviewing a pull request. The
rest is a map of the codebase.

## Project overview

Longhorn Share Manager exports a Longhorn ReadWriteMany (RWX) volume over NFSv4.
Longhorn Manager creates one share-manager pod per RWX volume. Inside that pod
this binary:

1. waits for the volume block device (`/dev/longhorn/<volume>`) to appear,
2. optionally formats and opens it with LUKS (encrypted volumes),
3. mounts the filesystem at `/export/<volume>`,
4. generates the NFS-Ganesha config and runs `ganesha.nfsd` as a child process,
5. serves a gRPC API (port `9600`) that Longhorn Manager uses to mount, unmount,
   trim and resize the filesystem and to probe health.

The binary has a single subcommand, `daemon`. It is configured by CLI flags and
environment variables, not by Kubernetes CRDs. It talks to the Kubernetes API
only when fast failover is enabled (a `Lease` object per volume).

The main issue tracker is `longhorn/longhorn`, not this repository. Design
context for a change usually lives in the linked issue.

### How it fits into Longhorn

| Component | Relationship |
| --- | --- |
| `longhorn/longhorn-manager` | The only consumer. It creates the pod, sets the flags/env, imports `pkg/client` to call the gRPC API, and implements the Ganesha recovery backend (`RecoveryBackend = longhorn`) in its `recovery_backend/` package |
| `longhorn/types` | Owns the protobuf definitions. The generated `smrpc` package (`github.com/longhorn/types/pkg/generated/smrpc`) is vendored here. RPC messages and services are changed in that repository, not here |
| `longhorn/go-common-libs` | Shared helpers used here for namespace execution (`ns`), command execution (`exec`) and constants (`types`) |
| `longhorn/dep-versions` | Pins the NFS-Ganesha version and its build script, used by `package/Dockerfile` |

## Repository structure

| Path | Purpose |
| --- | --- |
| `main.go` | CLI entrypoint: logging setup, the global `--debug` flag, registers `cmd.ServerCmd()`. `Version`, `GitCommit`, `BuildDate` are injected through `-ldflags` |
| `app/cmd/server.go` | The `daemon` command: flag and env parsing, input validation, starts the share manager, the gRPC server (`:9600`, with health and reflection services) and signal handling |
| `pkg/server/share_manager.go` | `ShareManager`: the main loop (wait for device, set up crypto, mount, resize, export, run Ganesha), health check loop, read-only recovery by remount, lease take/renew for fast failover, teardown |
| `pkg/server/nfs/` | `nfs_server.go` renders the Ganesha config template and runs `ganesha.nfsd`; `export.go` adds and removes `EXPORT` blocks in the config file and sends `SIGHUP` to reload |
| `pkg/rpc/server.go` | gRPC handlers (`Mount`, `Unmount`, `FilesystemTrim`, `FilesystemResize`) and the gRPC health server |
| `pkg/client/` | Go client for the gRPC API. Imported by Longhorn Manager |
| `pkg/crypto/` | LUKS format, open, close, resize and status, executed in the host mount and IPC namespaces through `go-common-libs` |
| `pkg/volume/` | `Volume` struct plus mount, format, resize and permission helpers built on `k8s.io/mount-utils` |
| `pkg/types/` | Constants (env names, paths, data engine types, timeouts) and device/mount path helpers |
| `pkg/util/` | Logger, device number lookup, process lookup by name |
| `package/Dockerfile` | Release image: builds NFS-Ganesha from source, installs runtime packages, copies the Go binary |
| `Dockerfile` | Build/validate/test environment (Go toolchain and golangci-lint are pinned here) |
| `scripts/` | `build`, `validate`, `test`, `ci`, `package`, `version`, called by the Makefile and Dockerfiles |
| `.github/` | CI workflows, PR template, Mergify rules |
| `vendor/` | Vendored dependencies (checked in) |

## Architecture notes

### Lifecycle

`ShareManager.Run` polls every 5 seconds until the device exists, then runs the
setup once and blocks on `ganesha.nfsd`. When the context is cancelled (SIGINT,
SIGTERM, unhealthy volume, or Ganesha exit) a deferred function unmounts the
volume and closes the crypto device before the process exits. Keep teardown
best-effort and always attempted. Never skip it on an error path.

### gRPC API

- Every handler takes `s.Lock()` on `ShareManagerServer`. Keep that: `Mount`,
  `Unmount`, `FilesystemTrim` and `FilesystemResize` must not interleave.
- Handlers must be idempotent. Longhorn Manager retries them, and `Mount` is
  called while the share may already be mounted and exported.
- Return `grpcstatus` errors with a meaningful code (`FailedPrecondition`,
  `InvalidArgument`, `Internal`). Longhorn Manager and users see these messages.
- `Mount`/`Unmount` are no-ops when `ganesha.nfsd` is not running. That is
  intentional, so do not turn it into an error without checking the manager side.
- Adding or changing an RPC needs a change in `longhorn/types` first, then a
  vendor bump here, then the matching change in `longhorn-manager`.

### Compatibility contract with Longhorn Manager

This repository is released and consumed on its own schedule, so treat these as
public interfaces and do not change them without an issue that covers both
repositories:

- CLI flags and environment variables set by Longhorn Manager: `--volume`,
  `--data-engine`, `--fs`, `--mount`, `--encrypted`, `POD_NAME`, `POD_NAMESPACE`,
  `FAST_FAILOVER`, `LEASE_LIFETIME`, `GRACE_PERIOD`, `FS_FORMAT_OPTIONS`,
  `PASSPHRASE` and the `CRYPTO*` variables.
- The gRPC port (`9600`) and the standard gRPC health service. The health result
  must mean "NFS share is exported and the volume is healthy".
- The exported API of `pkg/client`.
- Paths: `/export/<volume>`, `/dev/longhorn/<volume>`, `/dev/mapper/<volume>`
  (`<volume>-encrypted` for the v2 data engine).
- The Ganesha config location `/tmp/vfs.conf` and the `#Volume=<name>` marker on
  each `Export_Id` line, which is how existing export IDs are recovered.

### NFS exports and Ganesha config

- The config file is the shared state between `nfs.Server` (started from
  `ShareManager`) and the `Exporter` instances created inside the gRPC
  handlers. An `Exporter` only reloads its ID map from the file when it is
  created, so do not rely on one instance's in-memory map being current.
- Export blocks are removed by exact string match (`generateExportBlock`).
  Changing the block format breaks removal for configs written by the old
  format. Keep `generateExportBlock` and the parsing regexp in sync.
- Ganesha is reloaded with `SIGHUP`. It is found by process name.
- NFS grace period and lease lifetime come from the environment and are rendered
  into the config. Changing their defaults changes failover timing for every
  RWX volume.

### Encrypted volumes

LUKS operations run in the host namespaces (`lhns.NewNamespaceExecutor`). The
passphrase arrives through the `PASSPHRASE` environment variable. See
[Security](#security).

### Fast failover and health checks

- With `FAST_FAILOVER=true` the pod reads its node name from the Kubernetes API,
  takes over the per-volume `Lease`, and renews it every 3 seconds. A failed
  renewal is only logged: the pod is expected to be terminated by the manager.
- The health loop treats a volume as unhealthy (terminate) or read-only (try
  `mount -o remount,rw`, terminate on failure). The two cases are currently
  distinguished by checking whether the error text contains `UNHEALTHY` or
  `READONLY` (see the `UnhealthyErr`/`ReadOnlyErr` constants). If you touch that
  code, keep the constants and the string checks in sync.

## Rules for changes

- Keep changes small and focused on the linked issue. Do not mix unrelated
  refactors with a fix.
- **Do not change behavior unintentionally.** For refactors and fixes, preserve
  existing logic, return values, error semantics, log messages that users or
  tests grep for, and gRPC status codes unless the issue says otherwise.
- **Data safety comes first.** This process mounts, unmounts, formats and
  resizes user filesystems. Never add a code path that formats a device that
  already holds data, unmounts a volume that is still exported, or detaches a
  crypto device that is in use. When in doubt, fail and let the caller retry.
- Errors must not be dropped. Wrap them with actionable context using
  `github.com/cockroachdb/errors` (`errors.Wrap`, `errors.Wrapf`). Some older
  code uses `fmt.Errorf`; use `errors` in new code but do not rewrite old code
  as a drive-by change.
- Logging uses `logrus` (`WithError`, `WithField`). Prefer the `logger` carried by
  the struct, which already has `volume` and `encrypted` fields, over the global
  `logrus` calls.
- Be careful with concurrency: avoid goroutine leaks, always honor the
  `ShareManager` context, and keep the gRPC handler locking intact. Remember
  that `shutdownCh` in `app/cmd/server.go` is shared by several goroutines.
- Distinguish retryable errors (return them so the caller retries) from terminal
  ones. In `Run`, returning an error terminates the pod.
- Shell-outs (`ls`, `mount`, `ganesha.nfsd`, `fstrim`, `cryptsetup`) must use
  `exec.CommandContext` or the `go-common-libs` executor with a timeout, and
  must not build a command line from unvalidated input.
- Do not edit files under `vendor/` by hand. Change `go.mod`, then run
  `go mod tidy && go mod vendor`. Dependency bumps are normally done by Renovate
  and are not part of feature/fix PRs.
- Do not add new dependencies without a clear need. The binary is built static
  (`CGO_ENABLED=0`) and must stay that way.
- Do not bump the Go version, golangci-lint version or base image digests by
  hand. Renovate owns them.
- Use `any` instead of `interface{}` in new code.

## Code style

- Format with `gofmt`/`go fmt`; `go vet` and `golangci-lint` must pass (the
  repository uses the default golangci-lint configuration).
- Import groups, separated by a blank line, in this order (not enforced by a
  script in this repository, so follow the surrounding files):
  1. standard library
  2. third-party, non-Kubernetes
  3. Kubernetes (`k8s.io/...`) without alias
  4. Kubernetes with alias (e.g. `metav1 "k8s.io/apimachinery/..."`)
  5. other Longhorn modules (`github.com/longhorn/...` except this repo)
  6. this repo (`github.com/longhorn/longhorn-share-manager/...`)
- Comment only what needs clarification: non-obvious reasons, invariants and
  workarounds (for example, a link to the issue that motivated it). Do not
  narrate the code.
- Spell-check is enforced by `codespell` on pull requests (`./scripts`,
  `./vendor`, YAML files, `go.mod` and `go.sum` are skipped).

## Build, test and validate

Official builds run in Docker (the Go toolchain and golangci-lint are pinned in
the `Dockerfile`):

```bash
make            # default target (ci): build + validate + test
make build      # build binaries into ./bin
make validate   # go vet, golangci-lint, go fmt
make test       # run the unit tests in a container
make package    # build the release image locally (compiles NFS-Ganesha, slow)
```

Notes:

- The `Makefile` runs `curl` against `longhorn/dep-versions` while it is being
  parsed to derive `SRC_BRANCH`, so every `make` target needs network access.
- `scripts/build` produces `bin/longhorn-share-manager-<arch>` for the host
  architecture only (override with `ARCHS`). On `master` and `v*.x` branches
  without a tag it adds coverage instrumentation.
- `scripts/test` runs `go test` on every package, with `-race` on amd64 only.
- The runtime image needs NFS-Ganesha, `cryptsetup`, host namespaces and a real
  block device. The `daemon` cannot be meaningfully run on a developer laptop,
  so verify behavior changes in a Longhorn cluster and say so in the PR.

For quick iteration on a developer machine with the Go version from `go.mod`
installed (vendoring is used because `vendor/` exists):

```bash
go build ./...
go vet ./...
gofmt -l app pkg main.go
go test ./pkg/... -count=1
```

Before sending a PR run at least `go build ./...`, `go vet ./...`, `gofmt -l`
on touched files and the tests of touched packages. If you changed anything
under `package/` or `Dockerfile`, build the image with `make package` or explain
why you could not.

## Testing

- The repository currently has **no `_test.go` files**, so CI mostly proves that
  the code compiles, vets and lints. Do not read a green build as proof that
  behavior is correct.
- New logic should come with a unit test next to the code. The pure parts are
  the easiest to cover and are good places to start:
  - `pkg/types` path helpers (`GetVolumeDevicePath`, `GetEncryptVolumeName`),
  - `pkg/server/nfs` config generation and parsing (`generateExportBlock`,
    `getIDsFromConfig`, `getUpdatedGaneshConfig`, `Exporter` add/remove against
    a temp file),
  - env parsing helpers in `pkg/server`.
- Prefer table-driven tests with the standard `testing` package. Use
  `t.TempDir()` for config files. Unit tests must not need root, a block device,
  Ganesha, cryptsetup or a Kubernetes cluster. Use the fake clientset
  (`k8s.io/client-go/kubernetes/fake`) for lease logic if you add tests there.
- A bug fix should come with a test that fails without the fix. If the fix is
  not unit-testable (mount, LUKS, Ganesha, failover), state how it was verified
  in the PR.
- End-to-end behavior is tested in `longhorn/longhorn-tests`, not in this repo.

## Commits and pull requests

- Base branch is `master`. Maintenance branches are `v*` (for example `v1.13.x`).
  Backport PRs are linked to the original issue by the `Link-Backport-PR-Issue`
  workflow. Follow the Longhorn backport process on the issue rather than
  cherry-picking by hand.
- Commit messages and PR titles follow Conventional Commits (enforced by CI).
  Allowed types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`,
  `chore`, `vendor`, `build`, `ci`, `revert`, `BREAKING`. Example:
  `fix(nfs): remove export block when the volume name contains a regexp character`
- Reference the issue in the commit body as `longhorn/longhorn-1234`. Do not
  write `longhorn/longhorn#1234`, `#1234`, or an issue or PR URL in a commit
  message: GitHub adds an entry to the timeline of the issue or PR for each
  push or rebase of the commit. The PR description keeps the `#` form.
- Sign off commits (`git commit -s`).
- Commits generated by a coding agent must end with a `Co-authored-by:` trailer
  naming the agent and model, with the vendor's noreply email, for example:

  ```text
  Co-authored-by: Claude Opus 5.5 <noreply@anthropic.com>
  ```

  Keep the human author's `Signed-off-by:` line.
- Use the PR template. In "Which issue(s) this PR fixes", write
  `Issue #<number>` or `Issue longhorn/longhorn#<number>`. **Do not** use
  `Fixes`/`Closes` keywords, because they would auto-close the issue before QA.
- Merging needs two approvals including a `@longhorn/maintainer`, and the
  `Build binaries` check must pass. Renovate PRs are merged automatically.
- Keep the PR description honest about scope, risk and how it was tested.

## Code review

Act as an expert reviewer for distributed systems, storage, and cloud-native Go
services.

### Workflow

Follow this order strictly. Do not start line-by-line diff review before steps
1-4 are done.

1. Read the PR title and description.
2. Extract linked issue references (`Issue #1234`, `Issue longhorn/longhorn#1234`,
   an issue URL, `fixes/closes/resolves/refs`).
3. Read the linked issue(s) and confirm the problem statement, expected behavior
   and constraints.
4. Read the files modified in the diff and their direct callers/callees to learn
   the existing patterns.
5. Validate the implementation against the issue intent.
6. Perform the detailed code review and testing assessment.

### Source of truth and missing context

- The linked issue is the source of truth for intent.
- No issue linked: report `Missing issue reference`.
- Issue unavailable: report `Issue context unavailable`, perform a partial review
  limited to code correctness, and do not assess issue alignment.
- When context is missing, do not invent assumptions. Ask for it and limit the
  findings accordingly.

### What to check

Prioritize correctness, safety, stability and maintainability over style. Most
important first:

- **Data safety:** formatting a device that holds data, unmounting or closing a
  crypto device while the share is still exported or in use, `chmod` or `mount`
  on the wrong path, a failed teardown that leaves a device busy and blocks
  detach.
- **Correctness and concurrency:** races, deadlocks, goroutine leaks, missing
  context propagation, writes to `shutdownCh` after it is closed, gRPC handlers
  that bypass the server lock.
- **Unintended behavior change:** compare old and new code for gRPC status codes,
  error text that callers match on (`UNHEALTHY`, `READONLY`, `target is busy`),
  flags, env defaults, paths and the Ganesha config output. Say explicitly
  whether behavior is preserved.
- **Compatibility with Longhorn Manager:** changes to flags, env names, the gRPC
  port, health semantics or `pkg/client` signatures need a matching change and a
  version story on the manager side.
- **Retry and idempotency:** `Mount`, `Unmount` and the export add/remove path
  must tolerate being called twice and being interrupted halfway.
- **Failover timing:** lease, grace period and health-check interval changes
  affect how long RWX workloads are stalled during node failure.
- **Error handling:** no dropped errors, actionable context, cleanup on failure
  paths, retryable vs terminal handling.
- **Security:** see below. Passphrases in logs or command lines are a blocker.
- **Scope:** flag refactors unrelated to the issue.
- **Tests:** the fix has a test that would fail without it (or the PR explains
  the manual verification); edge cases and error paths are covered.

### Output format

Return the review in this order:

1. **Context Check**
2. **Issue Alignment**, one of:
   - `Fully aligned`: the implementation matches the linked issue intent and constraints.
   - `Partially aligned`: it addresses part of the intent but leaves meaningful gaps.
   - `Not aligned`: it does not solve the issue or conflicts with its intent.
   - `Unable to verify`: issue context is missing or unavailable.
3. **Key Findings**, ordered by severity:
   - Critical: data loss risk, deadlock or race conditions, secret exposure.
   - Major: regression risk, missing error handling, unsafe state transitions,
     compatibility break with Longhorn Manager.
   - Minor: maintainability issues, inconsistent patterns, suboptimal logic.
   - Informational: style and naming, reported last and briefly.
4. **Architectural and Logic Assessment**
5. **Testing Status**

Illustrative example (the issue number and line numbers are made up):

```text
1. Context Check
The PR description references Issue longhorn/longhorn#4567 (RWX volume stays
read-only after a transient I/O error). The PR changes pkg/server/share_manager.go.

2. Issue Alignment
Partially aligned: the remount retry is added, but a failed remount still keeps
the pod alive without terminating it, as the issue expects.

3. Key Findings
- Critical: share_manager.go:350-360 - Shutdown() is called while the health loop
  still holds the old mount path, so teardown can unmount a volume that the
  remount just re-attached.
- Major: share_manager.go:372 - The new error text no longer starts with
  "READONLY", so runHealthCheck takes the terminate path.
- Minor: share_manager.go:380 - Uses fmt.Errorf where the rest of the function
  uses errors.Wrapf.

4. Architectural and Logic Assessment
- Fits the existing health-check loop and keeps the context-based shutdown.
- The remount and the teardown should share one place that owns the mount state.

5. Testing Status
- No tests were added; the PR describes a manual cluster test of the fix only.
```

### Behavioral constraints

- Begin findings with the most severe issue found, not with style or lint feedback.
- Justify each correctness or safety assessment with a specific reason tied to
  the code or the linked issue.
- Claim issue resolution only after citing the issue requirement and the code
  that satisfies it.
- Do not report issues that `gofmt`, `go vet` or `golangci-lint` already catch.

## Security

- Never commit secrets, tokens, kubeconfigs or encryption passphrases.
- Never log the volume passphrase or any `CRYPTO*` value that could help an
  attacker, and never pass the passphrase on a command line. It reaches
  `cryptsetup` through stdin (`-d -`) by way of `go-common-libs`. Log the volume
  name, not the secret. Note that `crypto.EncryptVolume` logs the LUKS format
  options at debug level, so do not add the passphrase to that structure.
- Validate everything that becomes part of a path, an NFS export block or a
  command argument (volume name, filesystem type, mount options, format options).
- The gRPC server has no authentication or TLS and relies on pod network
  isolation. Do not add handlers that expose secrets, arbitrary command
  execution or arbitrary paths.
- Report vulnerabilities through the Longhorn security policy
  (<https://github.com/longhorn/longhorn/security>), not in public issues or PRs.
