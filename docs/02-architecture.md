# Architecture

## High‑Level System Diagram

![](resources/high-level-systems-diagram.png)

Each layer has one job:

- **Inventory**: *what* to back up, *when*, and under *which* policies.
- **Scheduler**: creates jobs from the inventory. It never runs a backup
  itself.
- **Controller**: takes jobs, calls plugins, runs the workflow, talks to
  storage, emits events.
- **Plugin Engine**: runs a plugin's `Discover()`, `Backup()`,
  `Restore()` and `Verify()`.
- **Storage Provider**: stores and retrieves artifacts, applies
  retention, checks integrity.
- **Metadata Service**: records jobs, snapshots and events.
- **API**: exposes the controller and metadata to other tools.
- **Event System**: emits a structured event at every step.

## Component Responsibilities

### Inventory

The inventory is the source of truth for infrastructure. It covers:

- Hosts (address, SSH credentials, labels)
- Which plugins run on each host
- Retention policies (daily/weekly/monthly/yearly)
- Schedules (cron expressions)
- Capabilities (e.g. "this host only gets filesystem backups")

It's a YAML file for now, and could move to a database or Kubernetes
CRDs later. The controller reads it and builds an execution plan.

### Scheduler

The scheduler only creates jobs at the right time. A job means "back up
this host with this plugin, using this retention profile."

Jobs go into a `Queue`, which is an interface (see Engineering Standards
below). The controller picks them up from there. Keeping the two apart
leaves room for:

- Limiting how many jobs run at once
- Priorities (production databases before file shares)
- Maintenance windows
- Dependencies (e.g. "back up the filesystem after the database dump")

Right now the scheduler runs inside the controller process and the
`Queue` is in memory, so it's one binary with no external dependencies.
Because `Queue` is an interface, a shared queue (NATS, Redis) for
multiple controllers would be a new adapter rather than a redesign.

**How it works today**: `internal/scheduler` reads each server's
`schedule` field as a standard 5-field cron expression (using
`robfig/cron`). All schedules are validated at startup, so a typo makes
`bop controller` fail immediately instead of silently never running. A
server with no `schedule` is manual-only (`bop backup`). Each tick
creates one job per plugin on the server (a host with `postgres` and
`filesystem` gets two jobs), saves each job as `queued` in metadata
before putting it on the queue, and emits `BackupRequested`.

`bop controller` processes jobs one at a time with a single consumer.
That's on purpose: retention runs `restic forget --prune`, which takes an
exclusive lock on the repository, so parallel jobs on the same repository
would fight over it. `controller.concurrency` exists in the config but
isn't enforced yet. A worker pool will need per-repository locking first.

On startup, `bop controller` re-queues any job still marked `queued` in
metadata (left over from a crash or a full queue) before starting the
scheduler. That's what makes the metadata database, not the in-memory
queue, the real record of pending work.

### Controller

The controller loops over the queue. For each job it:

1. Reads the inventory entry for the host and plugin.
2. Gets the plugin from the Plugin Engine.
3. Calls `plugin.Discover()` to find resources.
4. For each resource, calls `plugin.Backup()` to produce an **artifact**.
5. Calls `plugin.Verify()` as a quick structural check, failing early
   before any expensive work.
6. Computes a checksum.
7. Encryption hook: not implemented yet (the artifact is left unencrypted here). restic encrypts the repository itself.
8. Hands it to the storage provider (`Store()`).
9. Records metadata (snapshot ID, host, plugin, timestamps, size,
   checksum).
10. Runs `StorageProvider.Verify()` to confirm the snapshot is intact.
11. Optionally runs `plugin.Restore()` into a temporary target to test
    the restore.
12. Applies retention.
13. Emits events and metrics.

The [Backup Job Lifecycle diagram](#backup-job-lifecycle) below is older
than the `plugin.Verify()` step and still needs that step added between
"Artifact Creation" and "Checksum".

The controller never knows how PostgreSQL dumps data. It only calls the
plugin's methods, so adding a database means no controller changes.

### Plugin Engine

Every plugin implements `BackupPlugin` and is looked up through a
registry:

- **Now**: plugins (postgres, mariadb, filesystem, logs, informix) are
  compiled into the `bop` binary and registered at startup.
- **Later**: the registry could load plugins as separate processes from
  `plugins.dir`, for isolation and third-party plugins. The design is in
  [docs/07-out-of-process-plugins.md](07-out-of-process-plugins.md) but
  isn't built.

Plugin code wouldn't change for that move, only how the engine finds
plugins. Plugins get credentials and settings from the inventory and
return artifacts and metadata.

### Storage Provider

The storage provider wraps the backup repository. The only
implementation wraps restic. The interface (`Store`, `Retrieve`,
`Verify`, `Delete`, `Snapshots`, `ApplyRetention`) is all the controller
sees, so switching backends wouldn't touch plugins or the controller.

### Metadata Service

The metadata service stores information *about* backups, not the data.
It records:

- Job runs (start, end, status)
- Snapshot IDs, sizes and checksums
- Verification results
- Events

It runs on SQLite or PostgreSQL (`metadata.driver`). PostgreSQL is what
multiple controllers would eventually share.

**Crash recovery**: on startup, any job still marked `in_progress` from
the previous run is marked `failed` and not resumed. Safely resuming a
job that died mid-upload or mid-verify is a lot of complexity, and
letting the next scheduled run retry has been good enough so far.

### API

The original plan was gRPC with a REST gateway, covering:

- Listing inventory and status
- Triggering ad‑hoc backups
- Starting restores
- Snapshot history
- Events and metrics

**What's built**: REST only. I left gRPC out until something needs it.
Auth is a static bearer token (`api.tokens_file` or `api.token_env`,
delivered the same way as BOP's other secrets). There's no anonymous
access and no OIDC/mTLS yet. Events are available at `GET /v1/events`
with optional `?job_id=` and `?host=` filters and a `?limit=` capped at
1000.

`POST /v1/backups` triggers an ad-hoc backup. It needs a **separate
write token** (`api.write_tokens_file` or `api.write_token_env`). If no
write token is configured, there's no write access at all. I split it
this way because read tokens were already handed out before this
endpoint existed, and an upgrade quietly giving them the power to start
jobs would be a privilege escalation. A write token can also read.

`PUT /v1/hosts/{host}/plugins/{plugin}/config` (per-host plugin
settings) is the other write endpoint. Restores are still CLI-only
(`bop restore`). They're higher-risk than triggering a backup, so they
get their own design pass later.

Request and response formats are in
[docs/05-operations.md](05-operations.md#http-api-and-web-ui). The
`api.*` settings are in the
[Configuration Reference](03-getting-started/configuration.md).

The web UI (`web/`) is just another client of this API. It has no
server-side state or auth of its own, and `internal/api` only knows about
it to the extent of serving its static files at `/`. The UI can't do
anything the API doesn't already allow.

### Event System

Every meaningful step emits a structured event. Example flow for one
backup job:

![](resources/event-system-flow.png)

Events go to the log and to any other subscribers (notifications,
metrics, audit). Plugins don't need to do anything for this, since the
controller emits events itself.

All subscribers hang off one `events.Multi` fan-out, so adding one never
touches the controller or plugins:

- `events.LogPublisher` writes structured logs.
- `metrics.Publisher` turns events into Prometheus metrics:
  `bop_jobs_total{host,plugin,status}`,
  `bop_job_duration_seconds{host,plugin}`,
  `bop_artifacts_created_total{host,plugin}`,
  `bop_retention_applied_total{host}` and
  `bop_restore_verifications_completed_total{host,plugin}`. They're
  served on `metrics.port`/`metrics.path` (default `:9090/metrics`) while
  `bop controller` runs. One-shot commands like `bop backup` record them
  too, but exit before anything could scrape them.
- `metadata.EventPublisher` saves every event to the `events` table.
  Jobs and snapshots are one row each and never pruned, but there are
  many events per job, so events are pruned by age:
  `metadata.event_retention` (default 30 days). `runEventPruner` in
  `internal/cli` runs hourly, and once at startup so a controller that
  was down catches up straight away. Events can be read with
  `metadata.Store.ListEventsPage` or `GET /v1/events`, which applies its
  own default and maximum limit.

## Backup Job Lifecycle

Every backup goes through the same pipeline, enforced by the controller:

![](resources/backup-job-lifecycle.png)

No plugin can skip steps, so every data source behaves the same way.

## Scalability Model

The architecture is meant to grow in stages:

![](resources/scalability-model.png)

The core pipeline stays the same at every stage.

Running multiple controllers (today one controller host is a single
point of failure, see the Known Operational Behavior section of
`docs/05-operations.md`) is designed but not built:
[docs/06-high-availability.md](06-high-availability.md).

## Kubernetes Migration Path

- Today: plugins produce artifacts from local Docker volumes or over SSH.
- Later: plugins could use CSI snapshots for persistent volumes, where
  the artifact is a snapshot ID. The controller, scheduler and storage
  interface wouldn't change.

## Engineering Standards

- **Hexagonal architecture**: ports (interfaces) and adapters
  (implementations).
- **Dependency injection**: components get their dependencies passed in.
- **Small, focused interfaces.**
- **Structured logging**: JSON logs via `log/slog`.
- **Idempotent operations**: restore, verify and retention are safe to
  re-run.
- **Testing**: unit tests, plus integration runs against real hosts,
  containers and a real PostgreSQL in CI.

## Technology Stack

| Layer             | Technology                          |
|-------------------|-------------------------------------|
| Language          | Go 1.25+                            |
| CLI               | Cobra                               |
| Configuration     | Viper + YAML                        |
| API               | REST (net/http)                     |
| Metadata          | SQLite (modernc) or PostgreSQL (pgx)|
| Logging           | `log/slog`                          |
| Metrics           | Prometheus                          |
| Scheduler         | `robfig/cron` + job queue           |
| Storage           | restic, behind an interface         |
| SSH               | `golang.org/x/crypto/ssh`           |
| Informix agent    | gRPC                                |
| Web UI            | React, TypeScript, Vite             |
| Testing           | Go test, Vitest                     |
| CI / releases     | GitHub Actions                      |
| Containers        | Docker                              |
