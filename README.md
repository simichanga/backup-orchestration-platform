# BOP - Backup Orchestration Platform

[![CI](https://github.com/simichanga/backup-orchestration-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/simichanga/backup-orchestration-platform/actions/workflows/ci.yml)

BOP schedules, runs, verifies and prunes backups across a fleet of
servers. It handles the orchestration side (inventory, scheduling,
verification, retention) and leaves storage to
[restic](https://restic.net/), which it calls out to.

It ships as a single Go binary (`bop`) with a React web console built in.

## What it does

- **Plugins for each data source**: PostgreSQL, MariaDB, filesystem
  paths, systemd journal and Docker container logs, and IBM Informix.
  Most plugins reach hosts over SSH. PostgreSQL and MariaDB can also run
  their dump tool inside a container with `docker exec`.
- **Three levels of verification**: a structural check on the backup
  itself, a restic integrity check after upload, and an optional restore
  test into a scratch target so you know the backup actually restores.
- **Cron scheduling and retention policies** per host and plugin, defined
  in `inventory.yaml`.
- **Metadata in SQLite or PostgreSQL**, covering jobs, snapshots and a
  full event history (age-pruned).
- **Prometheus metrics** and structured logs.
- **Optional REST API** with separate read and write token scopes, plus
  a web console served from the same port. No separate deployment or
  Node.js runtime needed.
- **Plugin settings editable from the web UI** for informix, postgres and
  filesystem, applied without restarting the controller.
- **Release pipeline and pull-based deployment**: tagged builds for
  Windows and Linux, and a systemd timer on each host that picks up new
  releases and rolls back if the new version doesn't start.

## Status

The core works end to end: a single controller with SSH plugins, restic
storage, SQLite/Postgres metadata and an in-process scheduler. The
postgres (direct and `docker exec`) and filesystem plugins were run
against real hosts and containers, not just unit tests. [docs/04-writing-plugins.md](docs/04-writing-plugins.md#testing-expectations)
lists what was covered.

Plugin details:

- `informix` talks to a separate
  [ifx-agent](https://github.com/simichanga/informix-odbc) gRPC process
  instead of SSH. See
  [the inventory reference](docs/03-getting-started/inventory-reference.md#informix).
- `mariadb` works like `postgres` (direct or `docker exec`, using
  `mariadb-dump --single-transaction`) and can take the password from
  the database container's own environment. It's configured in
  `inventory.yaml` only for now. See
  [the inventory reference](docs/03-getting-started/inventory-reference.md#mariadb).
- `logs` backs up a rolling window of the systemd journal and of Docker
  containers matched by name pattern. See
  [the inventory reference](docs/03-getting-started/inventory-reference.md#logs).
- `informix`, `postgres` and `filesystem` can be configured from the API
  or web UI instead of `inventory.yaml`. See
  [operations](docs/05-operations.md#web-configurable-plugin-settings).

The HTTP API (`api.enabled`, off by default) is described in
[docs/05-operations.md](docs/05-operations.md#http-api-and-web-ui). Events
are stored in the metadata database and pruned by age. See
[docs/02-architecture.md](docs/02-architecture.md#event-system).

Not there yet:

- Only one controller runs at a time, so there's no high availability.
- Restores are CLI-only (`bop restore`).
- Plugins are compiled into the binary and can't be loaded at runtime.

I've written designs for the first and last of these
([HA](docs/06-high-availability.md),
[out-of-process plugins](docs/07-out-of-process-plugins.md)) but haven't
built them yet. The operational caveats are listed in
[docs/05-operations.md](docs/05-operations.md#known-operational-behavior-read-before-youre-paged),
and [docs/08-roadmap.md](docs/08-roadmap.md) covers what's next.

## Getting Started

On a new machine, run `make setup`. It checks that the required tools are
installed and tells you which one is missing. It also creates
`config.yaml`, `inventory.yaml` and `data/` from the `*.example.yaml`
templates.

To just see it working, run `make demo`. It starts a throwaway Docker
target, runs a real controller against it and opens the web UI. Details
are in [TESTING.md](TESTING.md).

1. [Installation](docs/03-getting-started/installation.md)
2. [Quickstart](docs/03-getting-started/quickstart.md): configure a host,
   run a backup, list snapshots, test a restore.
3. [Configuration Reference](docs/03-getting-started/configuration.md)
4. [Inventory Reference](docs/03-getting-started/inventory-reference.md)
5. [Running BOP in Production](docs/05-operations.md): systemd unit,
   secrets, monitoring, known caveats.

To add a new data source, start with
[docs/04-writing-plugins.md](docs/04-writing-plugins.md).

## Building and running

`make` (or `make help`) lists the targets:

```
make setup         Check required tools are installed and working, scaffold config.yaml/inventory.yaml/data/
make build         Build bop (rebuilds the web UI first)
make build-web     Rebuild only the embedded web UI
make run           Build, then run the bundled binary against CONFIG= (default config.yaml)
make dev           Run the backend and the frontend dev server together, hot-reloading (needs CONFIG=)
make demo          Zero-config real demo: throwaway Docker target + real controller + browser
make demo-clean    Remove the demo's Docker container and temp files
make test          go test ./...
make test-web      Run web/'s Vitest suite
make vet           go vet ./...
make fmt           List any files gofmt would reformat
make clean         Remove bin/
```

The targets work on both Windows (PowerShell, `scripts/*.ps1`) and Linux
(bash, `scripts/*.sh`). `make` picks the right script for the OS. I've run
them on Windows and on Ubuntu under WSL2.

`make run` and `make dev` need a `config.yaml` (use `CONFIG=path` to
point somewhere else). `make demo` generates its own.

You can also build without `make` or Node.js:
`go build -o bin/bop ./cmd/bop`. The built web UI in
`internal/webui/dist` is committed, so the binary already includes it. If
you change anything under `web/`, run `make build-web` and commit the
output. CI fails if `internal/webui/dist` is out of date.

[CI](.github/workflows/ci.yml) runs build, vet, gofmt, `go test -race`
and the Vitest suite on every push. It also runs the metadata tests a
second time against a real PostgreSQL container.

## Architecture

BOP uses a ports-and-adapters layout with three ports: `BackupPlugin`
(where data comes from), `StorageProvider` (where it goes) and `Queue`
(how the scheduler hands jobs to the controller). The metadata database,
not the in-memory queue, is the record of pending work, so jobs survive
a controller restart.

[docs/02-architecture.md](docs/02-architecture.md) walks through the full
backup pipeline and the verification model.
