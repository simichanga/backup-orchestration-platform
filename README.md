# BOP: Backup Orchestration Platform

[![CI](https://github.com/simichanga/backup-orchestration-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/simichanga/backup-orchestration-platform/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/simichanga/backup-orchestration-platform?include_prereleases)](https://github.com/simichanga/backup-orchestration-platform/releases)
[![Go](https://img.shields.io/badge/go-1.25-00ADD8?logo=go&logoColor=white)](go.mod)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

BOP schedules, runs, verifies and prunes backups across a fleet of servers.
It handles the orchestration (inventory, scheduling, verification,
retention) and leaves storage to [restic](https://restic.net/). One Go
binary, with a React web console built in.

**Site:** <https://simichanga.github.io/backup-orchestration-platform/>

## Why

A backup that has never been restored is a guess. BOP checks every backup
at three levels, cheapest first, so a failure shows up the same night
instead of during an outage:

1. **Structure**: the plugin checks the artifact is well-formed (is the
   dump parseable, is the archive complete).
2. **Storage**: after upload, restic confirms the snapshot is intact.
3. **Restore**: optionally, BOP restores into a scratch target and checks
   it works, without ever touching the live resource.

## Features

- **Plugins:** PostgreSQL, MariaDB, filesystem paths, systemd journal and
  Docker logs, IBM Informix. SSH-based, with `docker exec` support for the
  database plugins.
- **Scheduling and retention:** cron per host and plugin, with daily,
  weekly, monthly and yearly policies, all declared in `inventory.yaml`.
- **Metadata:** SQLite by default, PostgreSQL optional. Jobs, snapshots
  and an age-pruned event history.
- **API and console:** REST API with separate read and write tokens, plus
  a web UI served from the same port.
- **Observability:** Prometheus metrics and structured JSON logs.
- **Delivery:** tagged releases for Linux and Windows, and a pull-based
  updater with automatic rollback.

## How a job runs

```mermaid
flowchart LR
    S[Scheduler<br/>cron] --> Q[(Queue)]
    Q --> C[Controller]
    C --> B[Plugin<br/>Backup]
    B --> V1{{1. Verify<br/>structure}}
    V1 --> R[restic<br/>Store]
    R --> V2{{2. Verify<br/>storage}}
    V2 --> V3{{3. Restore<br/>test}}
    V3 --> P[Apply<br/>retention]
```

Jobs are saved to the metadata database before they're queued, so a
restart doesn't lose pending work. The controller runs one job at a time
because `restic forget --prune` locks the repository.

## Quick start

```bash
make setup    # checks tools, creates config.yaml and inventory.yaml
make demo     # throwaway Docker target, real controller, opens the web UI
```

Needs Go, Node.js, Docker and restic. `make demo` works on Windows and
Linux. To back up your own hosts, follow the
[Quickstart](docs/03-getting-started/quickstart.md).

```yaml
# inventory.yaml
servers:
  prod-db:
    host: 192.168.1.100
    ssh_user: bop
    ssh_key: /home/bop/.ssh/id_ed25519
    plugins:
      postgres:
        config:
          username: backup_user
          password_env: PG_BACKUP_PASSWORD
          databases: [myapp]
    retention: { daily: 7, weekly: 4, monthly: 3 }
    schedule: "0 3 * * *"
    verification: { enabled: true }
```

## Architecture

Ports and adapters, with three interfaces: `BackupPlugin` (where data
comes from), `StorageProvider` (where it goes) and `Queue` (how the
scheduler hands jobs over). The controller has no source-specific code, so
a new plugin never touches it.

## Documentation

| | |
|---|---|
| [Quickstart](docs/03-getting-started/quickstart.md) | First backup and restore |
| [Configuration](docs/03-getting-started/configuration.md) · [Inventory](docs/03-getting-started/inventory-reference.md) | Every setting |
| [Architecture](docs/02-architecture.md) | Pipeline, events, components |
| [Operations](docs/05-operations.md) | systemd, API, monitoring, caveats |
| [Writing plugins](docs/04-writing-plugins.md) | The plugin contract |
| [Design proposals](docs/06-high-availability.md) | [HA](docs/06-high-availability.md) and [external plugins](docs/07-out-of-process-plugins.md) |
| [Roadmap](docs/08-roadmap.md) | What's done and what's next |

The full index is in [docs/README.md](docs/README.md).

## Status

Working end to end. The postgres (direct and `docker exec`) and
filesystem plugins were run against real hosts and containers, not just
unit tests. Not built yet: high availability (one controller at a time),
API restores (CLI only), and loading plugins at runtime. The HA and
external plugin designs are written up in the docs.

## Development

```bash
make test        # go test ./...
make test-web    # Vitest
make build       # builds the web UI, then bop
```

`internal/webui/dist` is committed, so `go build -o bin/bop ./cmd/bop`
works without Node.js. After changing `web/`, run `make build-web` and
commit the output, because CI checks it's current. Run `make help` for
every target.

## License

[MIT](LICENSE)
