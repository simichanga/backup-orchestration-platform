# Configuration Reference

BOP uses a YAML configuration file (default: `/etc/bop/config.yaml`). All
settings can also be overridden by environment variables (prefixed `BOP_`) or
CLI flags.

Precedence, lowest to highest: config file < environment variables < CLI flags.

## Main Configuration

```yaml
# Path to the inventory file
inventory: /etc/bop/inventory.yaml

# Storage provider configuration
storage:
  provider: restic          # Currently only "restic"
  restic:
    repository: /mnt/backups/prod
    # Exactly one of password_file / password_env is required - see
    # "Secrets Management" below for which to pick.
    password_file: /etc/bop/restic-password.txt
    # password_env: RESTIC_REPO_PASSWORD
    extra_args: []           # Additional restic arguments (e.g., --verbose)
    concurrency: 2
  # Optional additional named repositories (same keys as restic: above).
  # An inventory server selects one with `storage: <name>`; servers
  # without it use the default restic: repository. Names: lowercase
  # letters, digits, - and _.
  # repositories:
  #   logs:
  #     repository: sftp:bop-logs:/srv/bop/prod
  #     password_file: /etc/bop/restic-password-logs.txt

# Controller behaviour
controller:
  concurrency: 4             # Max simultaneous backups
  job_timeout: 2h            # Max duration per backup job
  temp_dir: /tmp/bop

# Scheduler configuration
scheduler:
  cron_location: "Local"     # Timezone for cron expressions

# SSH host key checking for the SSH-based plugins. Every connection is
# checked against known_hosts_file and there's no option to skip it.
# Fill it in the same way you would for ssh, e.g.:
#   ssh-keyscan -H your-host >> /etc/bop/known_hosts
ssh:
  known_hosts_file: /etc/bop/known_hosts

# Metadata database
metadata:
  # "sqlite" (default): a local file, no setup, one controller only.
  # "postgres": needed if you ever run multiple controllers (see
  # docs/06-high-availability.md), but works fine for a single one too.
  driver: sqlite
  # sqlite: a filesystem path, or ":memory:" for tests.
  # postgres: a standard connection string, e.g.
  #   postgres://user:password@host:5432/dbname
  dsn: /var/lib/bop/metadata.db
  # How long stored events are kept before the background pruner deletes
  # them (see docs/02-architecture.md#event-system). There are many events
  # per job, so they're pruned by age. Jobs and snapshots are kept.
  event_retention: 720h      # 30 days

# Optional REST API, off by default (see docs/02-architecture.md#api).
# Every request needs a bearer token. When enabled, set exactly one of
# tokens_file/token_env (read access). write_tokens_file/write_token_env
# are optional and allow triggering backups and editing plugin settings.
# Leave them unset for a read-only API. See docs/05-operations.md#http-api-and-web-ui.
api:
  enabled: false
  addr: ":9091"
  tokens_file: /etc/bop/api-tokens.txt
  # token_env: BOP_API_TOKEN
  # write_tokens_file: /etc/bop/api-write-tokens.txt
  # write_token_env: BOP_API_WRITE_TOKEN

# Observability
metrics:
  port: 9090
  path: /metrics
logging:
  level: info                # debug, info, warn, error
  format: json               # json or text

# Verification defaults (global default; can be overridden per host in inventory.yaml)
verification:
  enabled: false
  # target_dir is not used yet: each plugin picks its own scratch location.
  # See docs/04-writing-plugins.md#restore-test-support.
  target_dir: /tmp/bop-verify

# Plugin registry. Not used yet: all plugins are compiled into the binary.
# Reserved for loading external plugins later.
plugins:
  dir: /usr/local/lib/bop/plugins   # Directory with plugin binaries
  allow_unsigned: false             # Require signed plugins

# Secrets management (future: age/SOPS integration)
secrets:
  env_file: /etc/bop/secrets.env
```

## Environment Variable Overrides

Any config key can be set as an environment variable using the BOP_ prefix
and underscores for nesting. For example:

```bash
BOP_STORAGE_RESTIC_REPOSITORY=/mnt/backups/other
BOP_CONTROLLER_CONCURRENCY=6
```

## CLI Flags

Flags override both the config file and environment variables. There's
currently one, available on every subcommand:

```bash
bop controller --config /etc/bop/config.yaml
```

There's no `--log-level` flag yet. Set `logging.level` in `config.yaml`
or use `BOP_LOGGING_LEVEL`. `bop controller --help` lists the flags.

## Inventory File Structure

See the [Inventory Reference](inventory-reference.md) for the full
`inventory.yaml` schema.

Per-host verification overrides the global `verification` block above:

```yaml
servers:
  prod-db:
    ...
    verification:
      enabled: true
      target_dir: /tmp/bop-restore-test
```

## Secrets Management

Don't put plaintext secrets in `inventory.yaml` or `config.yaml`. Every
secret BOP uses (database passwords, the restic repository password, API
tokens) can be supplied in one of two ways, chosen per secret:

- **`*_file`**: a path to a file that contains only the secret
  (`storage.restic.password_file`, `api.tokens_file`,
  `api.write_tokens_file`). BOP reads it when it needs it. The `api.*`
  token files are the exception: they take one token per line (blank
  lines and `#` comments are ignored), since you may want several valid
  callers.
- **`*_env`**: the *name* of an environment variable that holds the
  secret (`storage.restic.password_env`, the database plugins'
  `config.password_env`, `api.token_env`, `api.write_token_env`). BOP
  reads it when loading config and inventory (API tokens at controller
  startup), so **something has to set it before BOP starts**. BOP doesn't
  read `.env` files or secret stores itself. An env var holds exactly one
  token.

```yaml
postgres:
  config:
    password_env: PG_BACKUP_PASSWORD
```

```yaml
storage:
  restic:
    password_env: RESTIC_REPO_PASSWORD
    # or: password_file: /etc/bop/restic-password.txt
```

```yaml
api:
  enabled: true
  tokens_file: /etc/bop/api-tokens.txt
  # or: token_env: BOP_API_TOKEN (exactly one token, not a list)
  # optional - grants POST /v1/backups too; omit to stay read-only:
  write_tokens_file: /etc/bop/api-write-tokens.txt
```

### Delivering the value: systemd (recommended)

BOP doesn't load secrets itself, so let the process supervisor do it.
With systemd, two directives cover both options:

- **`EnvironmentFile=`** for `*_env` secrets. systemd reads a
  `KEY=value` file and puts it in BOP's environment:
  ```ini
  # /etc/systemd/system/bop-controller.service
  [Service]
  EnvironmentFile=/etc/bop/secrets.env
  ExecStart=/usr/local/bin/bop controller
  ```
  ```bash
  # /etc/bop/secrets.env
  PG_BACKUP_PASSWORD=...
  RESTIC_REPO_PASSWORD=...
  ```
  Lock this file down like `restic-password.txt` below (`chmod 600`,
  owned by the service user).

- **`LoadCredential=`** for `*_file` secrets. systemd exposes the file in
  a tmpfs directory that only the service can read and that doesn't
  survive a reboot, which is better than a plaintext file on disk:
  ```ini
  LoadCredential=restic-password:/etc/bop/restic-password.txt
  ```
  and point `storage.restic.password_file` at
  `${CREDENTIALS_DIRECTORY}/restic-password` (systemd expands this into
  BOP's environment as `$CREDENTIALS_DIRECTORY`).

Without a supervisor, use a `*_file` pointing at a plaintext file with
tight permissions, the same way you'd treat an SSH private key:

```bash
echo "my_restic_repo_pass" > /etc/bop/restic-password.txt
chmod 600 /etc/bop/restic-password.txt
```

**`secrets.env_file`** only documents where that file is expected to
live. BOP doesn't read it (there's no built-in `.env` loader), so use
`EnvironmentFile=` or your supervisor's equivalent.

**(Future)** SOPS/age could encrypt secrets inside a committed
`inventory.yaml`/`config.yaml`. That would matter for a fleet with its
inventory in git. For a single controller with local files it would just
add a key-distribution problem, so I haven't built it.

## Next

Continue to the [Quickstart](quickstart.md) to set up your first
backup.

