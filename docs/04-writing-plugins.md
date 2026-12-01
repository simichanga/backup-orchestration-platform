# Writing a Plugin

A plugin implements `BackupPlugin` (`internal/plugin/plugin.go`). Every
backup source goes through this interface, and the controller has no
source-specific code, it just calls these six methods. This page uses
`internal/plugin/postgres` and `internal/plugin/filesystem` as examples.

`internal/plugin/informix` is worth a look once those make sense, because
it works differently: no SSH. It starts a local gRPC process (`ifx-agent`,
from the [informix-odbc](https://github.com/simichanga/informix-odbc)
project) that connects to the Informix server. It sits behind a small
`agentClient` interface so tests can use a fake, the same way
`sshexec.Executor` works for the SSH plugins.

## Phase 1: Compiled In, Not Loaded

Plugins are compiled into the `bop` binary and registered in
`internal/cli/wiring.go`'s `buildApp`:

```go
ctl.RegisterPlugin("postgres", postgres.NewFactory(cfg.SSH.KnownHostsFile))
ctl.RegisterPlugin("filesystem", filesystem.NewFactory(cfg.SSH.KnownHostsFile))
```

There's no runtime plugin loading or plugin SDK versioning yet. The
`plugins.dir` and `plugins.allow_unsigned` config keys are placeholders.
To add a plugin today you add a package under `internal/plugin/<name>`
and a `RegisterPlugin` call in `wiring.go`, then rebuild.

## The Interface

```go
type BackupPlugin interface {
    Discover(ctx context.Context) ([]core.Resource, error)
    Backup(ctx context.Context, resource core.Resource) (core.Artifact, error)
    Restore(ctx context.Context, artifact core.Artifact) error
    Verify(ctx context.Context, artifact core.Artifact) error
    Health(ctx context.Context) error
    Metadata() core.PluginMetadata
}
```

Everything except `Metadata` takes a `context.Context`, because these
methods do I/O (SSH, subprocesses, database queries) that has to be
cancellable, for example by `controller.job_timeout`.

### `Discover`

Lists what the plugin can back up on its host. It's called once per job,
before any `Backup`. Each `core.Resource{ID, Name, Labels}` is processed
independently, so one failing resource doesn't stop the rest (see the
controller's `runPipeline`).

- `postgres.Discover` returns one resource per configured database.
- `filesystem.Discover` returns one resource per configured path.

Both just return what's in their config. A plugin for something like
"every database on the server" would query the host here instead.

### `Backup`

Turns one resource into a `core.Artifact`, usually a local temp file that
the controller then checksums, uploads and deletes. Both built-in plugins
do the same thing:

1. `os.CreateTemp(tempDir, ...)` for a local file.
2. Run the backup command over SSH and stream its output into the file.
3. **On error, close the file before removing it.** Don't rely on
   `defer`. Linux lets you delete an open file, Windows doesn't. I hit
   this with both plugins when tests started failing on Windows. Always
   call `f.Close()` before `os.Remove()`.
4. Return `core.Artifact{ResourceID, Path, Size, CreatedAt}`. Leave
   `Host`, `Plugin` and `Checksum` empty: the controller fills them in,
   since the plugin doesn't know about inventory concepts.

### `Verify`

A cheap **structural** check on the artifact `Backup` just produced. Not
a full parse and not a restore. It runs right after `Backup`, before the
checksum and upload. It's the first of three checks (see the
[Introduction](01-introduction.md)):

1. `plugin.Verify`: structure (this method).
2. `StorageProvider.Verify`: storage integrity, after upload.
3. Restore test: can it actually be restored (optional, see below).

Both built-in plugins check that the file isn't empty and look for a
format marker: `postgres.Verify` looks for pg_dump's header comment and
`filesystem.Verify` checks the gzip magic bytes. The full check is the
restore test's job.

### `Restore`

This is the tricky one. `artifact.Path` is the dump or archive to restore
**from**. `artifact.ResourceID` is what to restore **into** (a database
name, a directory, whatever a resource means for your plugin).

There are two ways `Restore` could be reached:

- **`bop restore`** doesn't call it. It uses `StorageProvider.Retrieve`
  to download the raw artifact. No CLI command restores into a live
  resource through the plugin yet.
- **The controller's restore test**, when `verification.enabled` is on.

#### Restore-test support

For a restore test, the controller builds the target like this
(`internal/controller/controller.go`, `backupResource`):

```go
restoreTarget := artifact
restoreTarget.ResourceID = res.ID + plugin.RestoreTestSuffix // "-bop-verify"
```

`plugin.RestoreTestSuffix` is exported so a plugin can tell a restore
test from a real restore. **Only a restore test may redirect or delete
its target**, because only then is the target guaranteed to be scratch.

This came from a real bug. The filesystem plugin originally used
`artifact.ResourceID` as-is, so a restore test for `/data/www` tried to
create `/data/www-bop-verify` next to the source. On a real host the
backup user only had read access to `/data`, so it failed. The fix
(`internal/plugin/filesystem/filesystem.go`):

```go
const restoreTestBase = "/tmp/bop-restore-test"

func (p *Plugin) Restore(ctx context.Context, a core.Artifact) error {
    ...
    target := a.ResourceID
    isRestoreTest := strings.HasSuffix(a.ResourceID, plugin.RestoreTestSuffix)
    if isRestoreTest {
        target = path.Join(restoreTestBase, a.ResourceID)
    }
    // ... extract into target ...
    if isRestoreTest {
        // best-effort cleanup; a failed teardown must not fail an
        // otherwise-successful restore-test
    }
    return nil
}
```

Rules for a new plugin. The third comes from postgres, where a database
can't just go in a temp path and has to be created first:

1. **Restore into somewhere your SSH user can write**, regardless of its
   permissions on the source. `/tmp` is a reasonable default on Linux.
   Don't assume you can write next to the resource.
2. **Clean up afterwards, best effort.** A failed cleanup shouldn't fail
   the verification. Log it and move on, like
   `controller.cleanupArtifact` does. Otherwise nightly restore tests
   leave scratch data piling up on every host.
3. **If you have to create something first, never assume you own what
   you didn't create.** `postgres.Restore`
   (`internal/plugin/postgres/postgres.go`) treats "already exists" from
   `CREATE DATABASE` as a sign this run didn't create it. Maybe a real
   database has that name, or an earlier test crashed before cleaning up.
   Either way it refuses to restore into it or drop it. I tested this
   with a real pre-existing database, which was left untouched, and the
   check matches Postgres's actual error text.

If your resource type can't support a restore test safely, **fail with a
clear error instead of reporting success**. A restore test that didn't
run but counts as passed gives exactly the false confidence the feature
is supposed to prevent.

### `Health`

Checks that the plugin can reach its target. It should be quick, not a
dry-run backup. Both built-in plugins run `echo ok` over the SSH
connection they'd use for a backup. It's exposed as
`bop health --host <host> --plugin <plugin>` (`internal/cli/health.go`,
`Controller.BuildPlugin`), so implement it properly in new plugins.

### `Metadata`

Returns the plugin name and version. No I/O, no context.

```go
func (p *Plugin) Metadata() core.PluginMetadata {
    return core.PluginMetadata{Name: "filesystem", Version: "0.1.0"}
}
```

## Registration

A `PluginFactory` builds a plugin instance for a given host:

```go
type PluginFactory func(srv inventory.Server, cfg *inventory.PluginConfig, tempDir string) (plugin.BackupPlugin, error)
```

This is where out-of-process plugins would plug in later (a factory that
talks to a subprocess instead of building a struct), without changing
the interface plugins implement. Each built-in plugin has a
`NewFactory(...)` that captures what it needs, currently just
`ssh.known_hosts_file`:

```go
func NewFactory(knownHostsFile string) func(srv inventory.Server, cfg *inventory.PluginConfig, tempDir string) (plugin.BackupPlugin, error) {
    return func(srv inventory.Server, cfg *inventory.PluginConfig, tempDir string) (plugin.BackupPlugin, error) {
        pgCfg, err := parseConfig(cfg)
        if err != nil {
            return nil, err
        }
        // ... validate srv.Host / srv.SSHUser / srv.SSHKey ...
        return &Plugin{...}, nil
    }
}
```

Register it in `internal/cli/wiring.go`:

```go
ctl.RegisterPlugin("myplugin", myplugin.NewFactory(cfg.SSH.KnownHostsFile))
```

The registered name is the key used in `inventory.yaml`'s `plugins` map
(see the [Inventory Reference](03-getting-started/inventory-reference.md)).

## Config Parsing

A plugin's `config` block arrives as a generic `map[string]interface{}`
(`inventory.PluginConfig.Config`), and each plugin parses its own schema
from it with a `parseConfig(cfg *inventory.PluginConfig) (yourConfig, error)`.

- Return a clear error for missing required keys. Don't silently default
  them.
- Never accept a plaintext password. Use a `*_env` key that names an
  environment variable (like `postgres`'s `password_env`) and read it with
  `os.Getenv` while parsing.
- For list fields, copy the small `toStringSlice(v interface{})` helper
  from `postgres/config.go` or `filesystem/config.go` instead of writing
  type assertions by hand. It's duplicated on purpose, since it's too
  small to be worth a shared package.

## SSH-Based Plugins

If your plugin uses SSH, reuse what's already there:

- `internal/sshexec.Executor` / `SSHExecutor` opens a connection per
  call and checks it against `ssh.known_hosts_file`, with no insecure
  fallback (see the
  [Configuration Reference](03-getting-started/configuration.md)).
- `internal/plugin/shellcmd.Build([]string{...})` quotes a list of
  arguments into one shell command. Build commands as a slice, not a
  format string. Wrapping a command in something like `docker exec` is
  exactly where nested quoting goes wrong.

Plugins depend on a small `Executor` interface, and tests use a
`fakeExecutor` that records the command and fakes stdin/stdout/errors, so
command building can be tested without an SSH server.
`internal/sshexec/sshexec_test.go` runs a real in-process SSH server for
protocol-level things like host key checking.

## Testing Expectations

postgres and filesystem were tested at three levels before I called them
done, and new plugins should be too:

1. **Unit tests** with a fake `Executor` (or similar): command building,
   config parsing, error handling, cleanup on failure.
2. **A local round trip** for any non-trivial external tool where
   possible. For example, the filesystem plugin's tar/untar pair was
   tested against a real local `tar` before any SSH was involved.
3. **Real infrastructure**, even a throwaway container. Both postgres
   and filesystem were run against a real Docker container with SSH and
   PostgreSQL, covering both `Backup` and `Restore`.

Step 3 found two problems unit tests missed. One was the restore-test
permission bug above, since the unit tests never used a less-privileged
remote user. The other was that `postgres.Restore` had only been checked
against the command string a fake executor recorded. That shows the
command is well-formed, not that piping the dump into a real `psql`
restores the data. Running it for real (dump a table, restore it into a
separate database, query the result) showed it worked, and the only gap
was creating the scratch database automatically, which I added after.
The `docker exec` path (used when `container` is set) was tested the
same way against PostgreSQL running inside a container and needed no
changes.

When you finish a plugin, be clear about whether it has only passed
unit tests or has also been run against real infrastructure.
