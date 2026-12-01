# Running BOP in Production

This page covers running `bop controller` long-term. It assumes you've
been through the [Quickstart](03-getting-started/quickstart.md) and have
a working `config.yaml` and `inventory.yaml`.

## A Hardened systemd Unit

[Installation](03-getting-started/installation.md) has a minimal unit.
For production I'd use something like this, which adds secrets delivery
(see [Configuration Reference](03-getting-started/configuration.md#secrets-management))
and basic sandboxing:

```systemd
# /etc/systemd/system/bop-controller.service
[Unit]
Description=Backup Orchestration Platform - controller
After=network-online.target
Wants=network-online.target

[Service]
User=bop
Group=bop

# *_env secrets (postgres's password_env, restic's password_env if you use
# it instead of password_file) resolve against whatever's in this file.
EnvironmentFile=/etc/bop/secrets.env

# *_file secrets (e.g. storage.restic.password_file) can use a systemd
# credential instead. Set the config value to
# ${CREDENTIALS_DIRECTORY}/restic-password if you do.
LoadCredential=restic-password:/etc/bop/restic-password.txt

ExecStart=/usr/local/bin/bop controller --config /etc/bop/config.yaml
Restart=on-failure
RestartSec=5s

# Sandboxing: BOP only needs to read its own config/inventory/known_hosts,
# write its SQLite metadata db and temp_dir, and reach the network (SSH to
# targets, the restic binary, its own metrics port).
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/lib/bop /tmp/bop
ReadOnlyPaths=/etc/bop

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bop-controller
sudo systemctl status bop-controller
journalctl -u bop-controller -f
```

`ProtectSystem=strict` makes the filesystem read-only for the process
except for `ReadWritePaths`. Those have to match your
`controller.temp_dir` and the directory of `metadata.dsn`. If you change
either in `config.yaml` and forget to update `ReadWritePaths`, every job
fails on its first write.

## Secrets, Concretely

The `*_file`/`*_env` options are covered in the
[Configuration Reference](03-getting-started/configuration.md#secrets-management).
The main point: **BOP never loads a secrets file itself**.
`EnvironmentFile=` and `LoadCredential=` in the unit above are what get
secrets into the process.

## Monitoring

`bop controller` exposes Prometheus metrics on `metrics.port`/`metrics.path`
(default `:9090/metrics`): `bop_jobs_total{host,plugin,status}`,
`bop_job_duration_seconds{host,plugin}`, `bop_artifacts_created_total`,
`bop_retention_applied_total`, `bop_restore_verifications_completed_total`.
There's no built-in alerting, so hook these into Prometheus and
Alertmanager. A good first alert: `bop_jobs_total{status="succeeded"}`
hasn't increased for a host within its backup interval plus some margin.

Logs are JSON by default (`logging.format`) and go to stdout, so
`journalctl -u bop-controller` picks them up with the unit above.

## HTTP API and web UI

`bop controller` can serve an HTTP API next to the metrics endpoint. It's
off by default. Turn it on with `api.enabled: true` and one of
`api.tokens_file`/`api.token_env` (delivered like any other secret, see
[Configuration Reference](03-getting-started/configuration.md#secrets-management)).
Every request needs `Authorization: Bearer <token>`. There's no anonymous
access.

The web console (`web/`, see its README) is served on the same address
and port. Open `api.addr` in a browser (e.g. `http://127.0.0.1:9091/`)
and paste a token. It's a React/TypeScript app embedded in the `bop`
binary (`internal/webui`), so there's nothing extra to deploy. The token
is kept in that tab's `sessionStorage`, only sent to the `/v1/*`
endpoints below, and gone when the tab closes. The UI follows the same
token scopes as the API: a write token can trigger backups, a read token
can only view.

```yaml
api:
  enabled: true
  addr: "127.0.0.1:9091"
  tokens_file: /etc/bop/api-tokens.txt
  # Optional, see "Read vs write tokens" below. Leave out for a
  # read-only API.
  write_tokens_file: /etc/bop/api-write-tokens.txt
```

Endpoints:

| Method | Path                    | Scope | Notes                                                    |
|--------|--------------------------|-------|-----------------------------------------------------------|
| GET    | `/v1/hosts`              | read  | Inventory hosts and their plugins                          |
| GET    | `/v1/jobs`               | read  | All jobs, optional `?status=` filter                        |
| GET    | `/v1/jobs/{id}`          | read  | A single job, 404 if unknown                               |
| GET    | `/v1/snapshots?host=...` | read  | Snapshot history for a host (required)                     |
| GET    | `/v1/events`             | read  | Recent events, optional `?job_id=`/`?host=`, `?limit=` (default 100, max 1000) |
| POST   | `/v1/backups`            | write | `{"host": "...", "plugin": "..."}` - triggers an ad-hoc backup |
| GET    | `/v1/hosts/{host}/plugins/{plugin}/config` | read | Stored web config for this host/plugin, 404 if nothing has been saved yet |
| PUT    | `/v1/hosts/{host}/plugins/{plugin}/config` | write | Saves plugin config to the database - see [Web-configurable plugin settings](#web-configurable-plugin-settings) below |

Restores ([Quickstart](03-getting-started/quickstart.md#9-test-a-restore))
are CLI-only for now. `POST /v1/backups` and the plugin config `PUT` are
the only write endpoints.

### Web-configurable plugin settings

Plugins are normally configured in `inventory.yaml` before the
controller starts. `informix`, `postgres` and `filesystem` can also be
configured or changed through the API or web UI while the controller is
running, without a restart:

```
curl -X PUT http://127.0.0.1:9091/v1/hosts/prod-informix/plugins/informix/config \
  -H "Authorization: Bearer $WRITE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "host": "10.0.0.5",
    "port": 9088,
    "username": "informix",
    "passwordEnv": "IFX_BACKUP_PASSWORD",
    "serverName": "informix",
    "database": "appdb",
    "tables": ["customers", "orders"],
    "agentPath": "/usr/local/bin/ifx-agent"
  }'

curl -X PUT http://127.0.0.1:9091/v1/hosts/prod-db/plugins/postgres/config \
  -H "Authorization: Bearer $WRITE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "backup_user",
    "passwordEnv": "PG_BACKUP_PASSWORD",
    "databases": ["appdb", "reporting"],
    "container": "my-postgres"
  }'

curl -X PUT http://127.0.0.1:9091/v1/hosts/prod-fs/plugins/filesystem/config \
  -H "Authorization: Bearer $WRITE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "paths": ["/var/lib/app", "/etc/app"],
    "excludes": ["*.tmp"]
  }'
```

In the web UI each plugin has a form at
`/hosts/{host}/plugins/{plugin}/config`, linked from the Hosts page.

Saved settings go into the metadata database (`plugin_settings` table,
keyed by host and plugin) and apply from the next backup. The controller
looks up a plugin's config on every job: database first, then the
`config:` block in `inventory.yaml`. So a host can list a plugin with no
config at all (`plugins: { informix: null }`) and start backing it up
once settings are saved through the API.

Stored settings contain a `password_env` variable name, never a
password (see
[Secrets Management](03-getting-started/configuration.md#secrets-management)).
One catch with "no restart": `password_env` only *names* a variable.
informix and postgres check that the variable is set in the controller's
environment when you save, so a variable that isn't set yet fails with
"environment variable ... is not set" until you restart the controller
with it. filesystem has no secrets, so this doesn't affect it.

A `PUT` for any other plugin name returns `400 Bad Request`.

### Read vs write tokens

Tokens from `api.tokens_file`/`api.token_env` are **read-only**: every
`GET`, nothing else. The optional `api.write_tokens_file`/
`api.write_token_env` grant write access, which includes read. If neither
write option is set, the API is read-only. That way read tokens handed
out before the write endpoints existed didn't gain new powers on
upgrade.

`POST /v1/backups` puts the job on the controller's queue, the same path
a scheduled job takes (unlike `bop backup`, which runs inline). It
returns `202 Accepted` with the `queued` job straight away. Poll
`GET /v1/jobs/{id}` for the result.

**BOP doesn't do TLS on this port.** It's plain HTTP, so the token stops
unauthorized use but not eavesdropping. Bind `api.addr` to loopback (as
above) and put a reverse proxy in front if it needs to be reachable from
elsewhere, same as you would for `metrics.port`. A leaked write token can
start real jobs, so this matters.

API token files go through the same `EnvironmentFile=`/`LoadCredential=`
setup in the systemd unit as the other secrets.

## Known Operational Behavior (Read Before You're Paged)

- **Crashed jobs fail, they don't resume.** A job still `in_progress`
  when the controller starts is marked `failed` and runs again at its
  next scheduled time. A job that was `queued` but never picked up (the
  process died between saving it and dequeuing it) *is* re-queued on
  startup. To re-run a failed job sooner, use `bop backup` (see the
  [Quickstart](03-getting-started/quickstart.md)).
- **One job runs at a time, whatever `controller.concurrency` says.** The
  setting is parsed but not enforced. The controller uses a single
  consumer because `restic forget --prune` locks the repository
  exclusively and parallel jobs would collide. Changing `concurrency`
  does nothing yet.
- **A killed restic process leaves a stale lock, but it doesn't block
  the next run.** This happens if `controller.job_timeout` fires
  mid-backup. I checked against a real repository: restic 0.19.1 sees
  that the lock's PID is dead on the same machine and carries on, so no
  `restic unlock` is needed. With several controllers sharing a
  repository that check can't work across machines, so this would need
  revisiting.
- **Restore tests can trip over leftovers.** Postgres creates a scratch
  `<database>-bop-verify` database and drops it afterwards. If that name
  already exists, the test fails instead of touching a database it
  didn't create (see
  [Writing a Plugin](04-writing-plugins.md#restore-test-support)). If it
  keeps failing for the same database, a crashed run left the scratch
  database behind. Drop it by hand.
- **No high availability.** One controller process and one in-memory
  queue. If the controller host goes down, scheduling stops until it's
  back. Backups already in restic aren't affected. The design for fixing
  this is in [docs/06-high-availability.md](06-high-availability.md).
- **Events are stored, then pruned by age.** The `events` table (discovery
  started, artifact created, upload completed, ...) keeps entries for
  `metadata.event_retention` (default 30 days). The pruner runs at
  startup and then hourly, and logs `INFO pruned old events count=N`,
  which is normal. Read events with `GET /v1/events` (see
  [HTTP API](#http-api-and-web-ui) above). There's no `bop events list`
  command yet.

## Restoring in an Emergency

`bop restore` (see the [Quickstart](03-getting-started/quickstart.md))
pulls the raw artifact straight from storage. It doesn't use the plugin's
`Restore` and doesn't need the controller running. That's on purpose: the
thing you reach for in an emergency shouldn't depend on the process that
might be the one that's broken.
