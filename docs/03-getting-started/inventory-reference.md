# Inventory Reference

`inventory.yaml` lists your hosts, which plugins run on them, retention
and schedules. `config.yaml` is a separate file, covered in the
[Configuration Reference](configuration.md). This page is the full
schema. The [Quickstart](quickstart.md) has a complete example.

## Top-Level Structure

```yaml
servers:
  <server-name>:
    host: ...
    ssh_user: ...
    ssh_key: ...
    plugins:
      ...
    retention:
      ...
    schedule: "..."
    verification:
      ...
```

`<server-name>` is any name you like (e.g. `prod-db`, `web-01`). It's
what you pass to `--host` on `bop backup` and `bop snapshot list`, and
it's the `host` label on events, snapshots and metrics. It doesn't have
to match the real hostname.

## Server Fields

| Field          | Type   | Required                          | Description |
|----------------|--------|------------------------------------|--------------|
| `host`         | string | yes                                | Hostname or IP address the SSH-based plugins connect to. Always port 22 for now. |
| `ssh_user`     | string | yes, if any plugin needs SSH       | SSH username. |
| `ssh_key`      | string | yes, if any plugin needs SSH       | Path to a private key file (any format `golang.org/x/crypto/ssh.ParsePrivateKey` accepts - ed25519, RSA, ECDSA). No passphrase-protected keys yet. |
| `plugins`      | map    | yes, at least one                  | See [Plugins](#plugins) below. |
| `retention`    | object | yes                                | Daily/weekly/monthly/yearly counts - see [Retention](#retention). |
| `schedule`     | string | no                                 | A standard 5-field cron expression (e.g. `"0 3 * * *"`). Leave it out for manual-only backups (`bop backup`). Checked at `bop controller` startup, so an invalid expression stops the controller instead of silently never running. |
| `verification` | object | no                                 | Per-host override of `config.yaml`'s global `verification` block - see [Verification Override](#verification-override). |
| `storage`      | string | no                                 | Name of a `config.yaml` `storage.repositories` entry to keep this server's backups in, instead of the default `storage.restic` repository (e.g. host logs on a different machine than database backups). Checked at startup: an undefined name fails `bop controller`/`bop backup` immediately. `bop restore` finds the right repository from the snapshot's server (or `--host`). |

The host's SSH key has to be in `config.yaml`'s `ssh.known_hosts_file`
([Configuration Reference](configuration.md)). Add it with
`ssh-keyscan` before the first connection.

## Plugins

`plugins` is a **map, not a list**. A plugin with no settings has a null
value, and a plugin with settings puts them under `config`. Viper (used
for `config.yaml`) silently drops null YAML keys, which is why
`inventory.yaml` is parsed with `yaml.v3` directly (see
`internal/inventory`'s package doc).

```yaml
plugins:
  postgres:
    config:
      username: backup_user
      password_env: PG_BACKUP_PASSWORD
      databases:
        - myapp
  filesystem:
    config:
      paths:
        - /var/www
```

A server with several plugins gets one job per plugin on each scheduled
run (and one snapshot per resource), not one combined job.

### `postgres`

Connects over SSH and runs `pg_dump`/`psql` on the target host, or
inside a Docker container with `docker exec` when `container` is set.

| Key            | Type          | Required | Description |
|----------------|---------------|----------|--------------|
| `username`     | string        | yes      | Postgres role to connect as. |
| `password_env` | string        | yes      | Name of an environment variable in the `bop` process's environment that holds the password (e.g. set with systemd `EnvironmentFile=`, see [Running BOP in Production](../05-operations.md)). Don't put the password in inventory.yaml. |
| `databases`    | list of string| yes, at least one | Database names to back up. Each becomes one resource (one job step, one snapshot). |
| `container`    | string        | no       | Docker container name. When set, `pg_dump`/`psql` run via `docker exec [-i] <container> ...` instead of directly on the host. |

Databases are dumped in `pg_dump`'s plain SQL format, so restoring only
needs `psql`, not `pg_restore`.

Restore tests (`verification.enabled`) create a scratch
`<database>-bop-verify` database, restore into it and drop it. See
[Writing a Plugin](../04-writing-plugins.md#restore-test-support) for how
it avoids touching databases it didn't create.

### `mariadb`

The MariaDB counterpart of `postgres`: connects over SSH and runs
`mariadb-dump`/`mariadb` on the host, or inside a container via
`docker exec` when `container` is set. Needs the `mariadb-*` client
binaries (MariaDB 10.4.6+; the official images ship them).

| Key                      | Type          | Required | Description |
|--------------------------|---------------|----------|--------------|
| `username`               | string        | yes      | MariaDB user to connect as. |
| `password_env`           | string        | one of these two | Name of an environment variable in the `bop` process's environment holding the password - same convention as `postgres`. |
| `password_container_env` | string        | one of these two | Name of an environment variable *inside* `container` holding the password, e.g. the official image's `MARIADB_ROOT_PASSWORD` (or legacy `MYSQL_ROOT_PASSWORD`). The password is expanded inside the container straight into `MYSQL_PWD`, so it never reaches the controller or any command line. Requires `container`. |
| `databases`              | list of string| yes, at least one | Database names to back up, one resource each. |
| `container`              | string        | no       | Docker container name. |

Dumps use `--single-transaction` (a consistent, non-locking snapshot for
InnoDB tables) plus `--routines --triggers --events`. The database is not
named via `--databases`, so the dump carries no `USE` statement and can
be restored into any database name. The structural `Verify` also checks
for `mariadb-dump`'s closing `-- Dump completed` line, catching a
truncated dump.

The plugin config is per server, so two MariaDB containers on one host
are two inventory servers sharing the same `host` (e.g. `prod-app` and
`prod-billing`). Retention is scoped by server name, so they don't prune
each other. Restore-test works as for `postgres` (scratch
`<database>-bop-verify` database, created and dropped on the target
server).

### `logs`

Backs up host logs over SSH: the systemd journal (where rsyslog's
`/var/log/syslog` comes from) and Docker container logs, as plain text.

| Key                  | Type           | Required | Description |
|----------------------|----------------|----------|--------------|
| `journal`            | bool           | one of these two | Back up the journal (`journalctl -o short-iso-precise`). The SSH user needs `systemd-journal` (or `adm`) group membership. |
| `containers`         | list of string | one of these two | Container name patterns (`path.Match` syntax, `"*"` = all, running or stopped). Matched against `docker ps -a` on every run, so new containers are picked up automatically. The SSH user needs docker access. |
| `exclude_containers` | list of string | no       | Patterns removed from `containers`' matches. |
| `window`             | duration       | no, default `72h` | How far back each run reaches. |

Resources are `journal` and `container-<name>`, one snapshot each per run.
Each run captures a rolling window rather than tracking a cursor:
stateless, and gap-free as long as fewer consecutive runs are missed than
the window spans. Consecutive snapshots overlap, which restic
deduplicates, so a wider window costs dump time, not repository space.

Logs can't be restored in place (`Restore` always fails), so don't set
`verification:` on a server that uses this plugin. Read a backed-up log with
`bop restore --snapshot <id> --target <file>`.

Retention caveat: `forget --keep-daily N` keeps the last N days *that
have snapshots*, per resource. A removed or renamed container's snapshots
stop being replaced and are kept indefinitely; `forget` them by hand
(`restic forget --tag resource:container-<name> ...`) when no longer
wanted.

### `filesystem`

Connects over SSH and streams a gzip-compressed tar archive of each
configured path.

| Key         | Type           | Required | Description |
|-------------|----------------|----------|--------------|
| `paths`     | list of string | yes, at least one | Absolute paths on the target host. Each becomes one resource. Must be directories (see below). |
| `excludes`  | list of string | no       | `tar --exclude` patterns, applied to every path. |

Paths must be directories. The plugin tars the directory
(`-C <parent> <basename>`) and restores with `--strip-components=1` into
the target, so a single file path won't restore correctly.

Restore tests extract into a temporary directory under `/tmp` (ignoring
`verification.target_dir`) and clean up afterwards.

### `informix`

Backs up IBM Informix tables through `ifx-agent`, a gRPC helper process
from my [informix-odbc](https://github.com/simichanga/informix-odbc)
project. `bop` starts it locally and talks to it instead of using SSH. The
server-level `host`/`ssh_user`/`ssh_key` fields aren't used. The Informix
address goes in the plugin's own `host`/`port` keys.

| Key            | Type           | Required | Description |
|----------------|----------------|----------|--------------|
| `host`         | string         | yes      | Informix server hostname or IP. |
| `port`         | number         | yes      | Informix server port (e.g. `9088`). |
| `username`     | string         | yes      | Informix user to connect as. |
| `password_env` | string         | yes      | Name of an environment variable holding the password, same as `postgres`. |
| `server_name`  | string         | yes      | The `INFORMIXSERVER` value (Informix's own server identifier, not the hostname). |
| `database`     | string         | yes      | Database name. |
| `tables`       | list of string | yes, at least one | Table names to back up. Each becomes one resource (one job step, one snapshot). |
| `agent_path`   | string         | yes      | Path to the `ifx-agent` binary on whatever host runs `bop controller`. |

```yaml
plugins:
  informix:
    config:
      host: 10.0.0.5
      port: 9088
      username: informix
      password_env: IFX_BACKUP_PASSWORD
      server_name: informix
      database: appdb
      tables:
        - customers
        - orders
      agent_path: /usr/local/bin/ifx-agent
```

You can also set or change this from the API or web UI without editing
`inventory.yaml`. See
[Web-configurable plugin settings](../05-operations.md#web-configurable-plugin-settings).

Restore re-inserts rows into the table named in the backup. It doesn't
recreate a dropped table yet. The restore test runs the same inserts
against the real table inside a transaction that's always rolled back.
There's no scratch table because this Informix setup doesn't support
`CREATE TABLE ... (LIKE ...)`.

### `docker`

Used as an example of a no-config plugin in the
[Introduction](../01-introduction.md), but **not implemented**. The real
plugins are `postgres`, `mariadb`, `filesystem`, `logs` and `informix`.
An inventory entry using `docker` fails at run time with "no plugin
registered for docker".

## Retention

```yaml
retention:
  daily: 7
  weekly: 4
  monthly: 12
  yearly: 0
```

All four fields are non-negative integers. Retention runs once per job,
not per resource. With restic it becomes
`restic forget --keep-daily/--keep-weekly/--keep-monthly/--keep-yearly`,
limited to the job's host with `--host` and `--group-by host,tags`, so it
never touches other hosts or resources. A policy with every field at `0`
is rejected, since it would otherwise run `forget` against the whole
repository.

## Verification Override

```yaml
servers:
  prod-db:
    ...
    verification:
      enabled: true
      target_dir: /tmp/bop-restore-test
```

A per-host `verification` block **replaces** the global default for
that host instead of being merged field by field. With a partial merge
you can't tell a missing field from an explicit `false`, so it's all or
nothing. Leave the block out to use the global default.

[Writing a Plugin](../04-writing-plugins.md#restore-test-support) lists
which plugins support restore tests. `target_dir` isn't used by any
plugin yet.

## Full Example

```yaml
servers:
  prod-db:
    host: 192.168.1.10
    ssh_user: bop
    ssh_key: /home/bop/.ssh/id_ed25519
    plugins:
      postgres:
        config:
          username: backup_user
          password_env: PG_BACKUP_PASSWORD
          databases:
            - myapp
            - analytics
      filesystem:
        config:
          paths:
            - /var/www
          excludes:
            - "*.log"
    retention:
      daily: 7
      weekly: 4
      monthly: 12
    schedule: "0 3 * * *"
    verification:
      enabled: true

  web-01:
    host: 192.168.1.20
    ssh_user: bop
    ssh_key: /home/bop/.ssh/id_ed25519
    plugins:
      filesystem:
        config:
          paths:
            - /var/www/html
    retention:
      daily: 7
    # No schedule: manual-only, triggered with "bop backup --host web-01 --plugin filesystem".
```
