# Multi-Controller / High Availability (Proposal)

**Status: designed, partly built.** Step 1 (`metadata.driver: postgres`)
is done. Step 2 (leader election and a shared queue) hasn't started.
Anything below about step 2 describes the plan, not current behavior.

## The problem

Today there's one controller process and one in-memory job queue (see
"Known Operational Behavior" in `docs/05-operations.md`). If the
controller host goes down:

- Nothing schedules or runs jobs. Jobs already saved as `queued` survive,
  but nobody picks them up.
- You can't trigger, monitor or read anything, because the CLI and API
  both go through that controller and its metadata database.

Backups already in restic are fine. This is about keeping the control
plane running when a host dies, not about protecting backup data, which
restic already handles on its own.

## Why active-passive, not active-active

The controller is built around one rule: **only one process may run
`restic forget --prune` on a repository at a time**, because prune takes
an exclusive lock. That's why a single controller already runs one job
at a time instead of using a worker pool.

Active-active (several controllers each running a share of the hosts)
would need distributed per-repository locking to keep that rule. That's
a lot of complexity for more throughput, which BOP doesn't need right
now.

**Plan: active-passive.** Several controllers run, one is the leader
(runs the scheduler and the queue consumer) and the others wait on
standby, taking over automatically if the leader dies. That fixes the
real problem, a dead host blocking everything, and keeps the
single-writer rule: still one process running jobs, just not always the
same one.

## What has to become shared

### Metadata store: SQLite → PostgreSQL (done)

Every controller has to see the same jobs, snapshots and events, which a
local SQLite file can't provide. `metadata.driver: postgres` is
implemented in `internal/metadata` (`OpenPostgres`, using pgx). A small
rebind layer converts `?` placeholders to `$N`, so the query code in
`jobs.go`, `snapshots.go` and `events.go` isn't duplicated per database.

I tested it against a real `postgres:16-alpine` container. The full
metadata test suite passes against it, and a real `bop controller`
against Postgres applied the schema, re-queued pending jobs on startup,
ran backups and served the API. CI now runs the metadata suite against a
Postgres service container on every push. SQLite stays the default.

### Queue: in-memory → shared

**Plan: a PostgreSQL queue table** read with
`SELECT ... FOR UPDATE SKIP LOCKED`, not NATS or Redis. HA already needs
Postgres for metadata and leader election, so a queue table adds no new
infrastructure. It also means saving a job as `queued` and enqueuing it
can be one transaction, instead of two steps that have to be kept in
sync (see the doc comment in `internal/queue`). Throughput doesn't
matter here, since only one job runs at a time anyway.

If BOP ever needs real broker features (fan-out, replay, active-active),
NATS or Redis can replace it. The `queue.Queue` interface was designed
for that kind of swap. I'd only do it when there's an actual need.

## Leader election

**Plan: PostgreSQL advisory locks** (`pg_try_advisory_lock`), not etcd or
Consul. Postgres is already required, so this adds nothing new to run.

How it works:

- Each controller tries `pg_try_advisory_lock(<fixed key>)` on startup,
  and retries every few seconds (default 5s) if it doesn't get it.
- Whoever holds the lock is the leader and is the only one running the
  scheduler and queue consumer.
- Advisory locks belong to the database session. If the leader's
  connection drops (crash, network split, dead host), Postgres releases
  the lock and a standby picks it up on its next try. No heartbeat or TTL
  to build, since the connection itself is the heartbeat.
- Every controller, leader or not, can still serve API `GET`s and
  `/metrics` from the shared database. Only scheduling and running jobs
  is leader-only, so reads get redundancy too.
- **`POST /v1/backups` on a standby returns 503** ("not the leader")
  instead of forwarding to the leader. Standbys don't need to track the
  leader's address through failovers, and clients can just retry against
  another instance, the same as with a database replica.

Failover time depends on the retry interval and on how quickly Postgres
notices a dead connection (TCP keepalive settings on the Postgres side).

## What does *not* need to change

Crash recovery already fits. A leader that dies mid-job leaves the job
`in_progress`. When a new leader takes over, its normal startup sweep
(`FailOrphanedJobs`) marks that job `failed`, exactly like a restart
today.

restic is fine being called from different hosts against the same
repository. The one thing that has to hold is that only the leader runs
`forget --prune`, which is already true if only the leader runs jobs.

## Out of scope

- **Active-active / sharding.** Only if one controller ever becomes a
  real throughput bottleneck.
- **Split-brain beyond what Postgres guarantees.** A leader that can
  still reach Postgres but not the target hosts will keep the lock while
  doing nothing useful. That's a known gap. A later version could
  release the lock when health checks fail.
- **Making Postgres itself highly available.** That's up to the operator
  (managed Postgres, Patroni, etc.).
- **Automatic migration from SQLite.** Multi-controller mode is opt-in,
  and single-controller SQLite setups keep working as they are.

## Decisions

1. **HA comes before out-of-process plugins**
   (`docs/07-out-of-process-plugins.md`).
2. **PostgreSQL is required for multi-controller mode.** SQLite stays
   fully supported for a single controller. No SQLite-based HA is planned.
3. **Two steps.** First `metadata.driver: postgres` on its own (done),
   then leader election and the shared queue (not started). Step 2 is the
   riskier one, since it's the first real multi-process concurrency in
   the codebase, so it gets its own testing against real infrastructure.
4. **Shared queue is a Postgres table**, not NATS/Redis, unless broker
   features are actually needed.
5. **Standbys reject `POST /v1/backups` with 503** instead of proxying.
