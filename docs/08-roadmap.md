# Roadmap

What's built, what's designed but not built, and what hasn't been looked
at yet. The order below is my current thinking, not a commitment.

## Where things stand

**Done:** single-controller
orchestration (postgres, mariadb, filesystem, logs and informix plugins,
restic storage, SQLite or Postgres metadata, cron scheduling,
three-level verification), the HTTP API with separate read and write
tokens, stored and age-pruned events, the embedded web UI, and a release
pipeline with pull-based deployment. CI builds, vets, checks formatting
and runs the race detector on every push. [README.md](../README.md) has
the summary.

## What's blocking production use

### 1. No high availability

One controller and one in-memory queue. If the controller host goes
down, scheduling stops until it's back (stored backups are fine, see
[docs/05-operations.md](05-operations.md#known-operational-behavior-read-before-youre-paged)).
The design is in [docs/06-high-availability.md](06-high-availability.md):
active-passive, leader election with Postgres advisory locks, and a
Postgres queue table.

Two steps:

1. **Done: `metadata.driver: postgres`.** A single controller can use
   Postgres instead of SQLite (`internal/metadata`, pgx, which is pure Go
   so cross-compiling with `CGO_ENABLED=0` still works). The full
   metadata test suite passes against a real Postgres, and CI runs it on
   every push. SQLite is still the default.
2. **Not started: leader election and the shared queue.** This is the
   riskiest piece left, since it brings real multi-process concurrency
   and touches crash recovery. It needs its own testing against real
   infrastructure.

### 2. Release & distribution

Done. [release.yml](../.github/workflows/release.yml) builds Windows and
Linux amd64 binaries and publishes them to GitHub Releases when a tag is
pushed. Hosts update themselves from releases, see
[deploy/README.md](../deploy/README.md).

### 3. Restore is CLI-only

`bop restore` has no API endpoint on purpose. Restoring can overwrite
real data, so it's riskier than triggering a backup and needs its own
design before it goes in the API.

### 4. Frontend test coverage

Done for every piece of real logic. Vitest and React Testing Library run
via `make test-web` and in CI. The suite covers:

- `src/api/client.ts` and `src/state/auth.tsx`, including a regression
  test for a bug where a read-only token's 401 logged the user out.
- `src/lib/format.ts` and `src/lib/activity.ts`.
- `sealTierForEvents` in `src/components/Seal.tsx`.
- `src/hooks/useApi.ts`: ignoring stale responses, quiet background
  refresh on error, pausing polling when the tab is hidden.
- The write-scope error in `src/components/TriggerBackupModal.tsx`.
- All seven pages under `src/pages/`, with the recharts `ActivityChart`
  mocked because jsdom has no `ResizeObserver`.

For regression tests on non-obvious behavior, I broke the code on
purpose to confirm the test fails, then reverted. Pure layout components
(`AppShell`, `Page`, `StatusPill`) have no tests, since there's no logic
in them.

### 5. Secrets at rest are minimal on purpose

BOP doesn't encrypt secrets or load `.env` files. Everything comes in
through `*_file` or `*_env`, which systemd's
`EnvironmentFile=`/`LoadCredential=` handle in production. That's worth
revisiting if BOP runs somewhere systemd doesn't, though on Kubernetes a
mounted Secret already works with `*_file`.

## Extensibility

### Out-of-process plugin loading

Designed in [docs/07-out-of-process-plugins.md](07-out-of-process-plugins.md)
(subprocess + gRPC using go-plugin, minisign signing). Still open:

- minisign vs cosign/GPG for signing.
- Whether a bad signature should stop the controller from starting or
  just skip that plugin.

It comes after HA.

## Not planned

These were considered and rejected: gRPC next to REST (until something
needs it), a plugin marketplace, hot-reloading plugins, OS-level
sandboxing for external plugins, and plugin SDKs in other languages.
