# Quickstart

This guide walks you through backing up a PostgreSQL database on a remote host
and verifying the backup can be restored.

## 1. Create an Inventory

Create `inventory.yaml`:

```yaml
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
          databases:
            - myapp
    retention:
      daily: 7
      weekly: 4
      monthly: 3
    schedule: "0 3 * * *"
```

## 2. Set Secrets

Do not put passwords in inventory. Use environment variables or a .env file:

```bash
echo "PG_BACKUP_PASSWORD=supersecret" > /etc/bop/secrets.env
```

Reference the password via password_env as shown above.

## 3. Initialize a Restic Repository

On the controller, choose a storage location (local path, S3 bucket, etc.).

Initialize it:
```bash
restic init --repo /mnt/backups/prod-db
```

Note the repository password; store it securely.

Store the password where BOP will look for it (referenced as
`password_file` below):

```bash
echo "<the repository password from restic init>" > /etc/bop/restic-password.txt
chmod 600 /etc/bop/restic-password.txt
```

## 4. Configure BOP

Create config.yaml:

```yaml
inventory: /etc/bop/inventory.yaml
storage:
  provider: restic
  restic:
    repository: /mnt/backups/prod-db
    password_file: /etc/bop/restic-password.txt
    extra_args: []
logging:
  level: info
metrics:
  port: 9090
```

## 5. Trust the Target Host's SSH Key

BOP checks every SSH connection against a known_hosts file, and there's
no option to skip that, so this step is required. Add the host's key the
same way you would for `ssh`:

```bash
ssh-keyscan -H 192.168.1.100 >> /etc/bop/known_hosts
```

Check the fingerprint through something you trust (console access, your
provisioning tool's output) before relying on it, just like you would on
a first `ssh` connection.

## 6. Check Connectivity

Make sure BOP can reach the host before waiting for a scheduled run:

```bash
bop health --host prod-db --plugin postgres
```

```
prod-db/postgres: ok
```

This runs the plugin's `Health` check, not a backup. It opens the same
SSH connection a backup would and makes sure it works. If it exits
non-zero with an error, fix the inventory, SSH or known_hosts setup
before going further.

## 7. Run the Controller

```bash
bop controller --config config.yaml
```

The controller loads inventory, registers plugins, and waits for scheduled
jobs. For an immediate backup, trigger it manually:

```bash
bop backup --host prod-db --plugin postgres
```

You’ll see logs like:
```
INFO  Backup job queued       host=prod-db plugin=postgres
INFO  Plugin discovery        databases=[myapp]
INFO  Artifact created        size=45MB checksum=sha256:ab12...
INFO  Uploading to restic     snapshot=abc123
INFO  Verification passed
INFO  Retention applied
INFO  Backup completed        duration=34s
```

## 8. Verify the Snapshot

List snapshots:

```bash
bop snapshot list --host prod-db
```

Output:

```bash
ID        Host      Plugin     Time                 Size
abc123    prod-db   postgres   2026-08-04 03:00:05  45MB
```

## 9. Test a Restore

BOP can restore each backup to a scratch target as part of the pipeline,
to prove it actually restores. Turn it on for `prod-db` in
inventory.yaml (the global default is in the
[Configuration Reference](configuration.md)):

```yaml
servers:
  prod-db:
    ...
    verification:
      enabled: true
```

The **postgres** plugin creates a scratch `<database>-bop-verify`
database for the test and drops it afterwards. If that name already
exists (a real database has it, or an earlier test crashed before
cleaning up), the test refuses to run instead of reusing it. That way a
restore test never writes to or drops a database it didn't create. The
**filesystem** plugin does the same with a temporary directory. The
plugin contract for this is in
[Writing a Plugin](../04-writing-plugins.md#restore-test-support).

You can also restore a snapshot by hand at any time:

```bash
bop restore --snapshot abc123 --target /tmp/restored-db
```

## 10. Next Steps

- Add more servers to inventory - see the [Inventory Reference](inventory-reference.md).
- Explore retention policies.
- Set up Prometheus metrics scraping.
- [Write a custom plugin](../04-writing-plugins.md).