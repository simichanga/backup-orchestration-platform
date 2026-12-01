# Introduction

Backup Orchestration Platform (BOP) finds what needs backing up across
your infrastructure, runs the backups, checks they can be restored,
applies retention, exports metrics, and hands the data to a storage
backend.

BOP is **not** a backup engine. Storage goes to existing tools like
restic. BOP is the layer on top that decides what runs, when, and whether
it worked.

## The Five Core Questions

For any piece of infrastructure, BOP should be able to answer:

1. **What** should be backed up?
2. **When** should it be backed up?
3. **How** should it be backed up?
4. **Where** should it be stored?
5. **Can it actually be restored?**

## Data → Artifact → Repository

A lot of backup tooling mixes these three stages together. BOP keeps them
apart:

```
Data                Artifact                  Repository
(database,           (dump file, tar,          (Restic, Borg,
 filesystem)          snapshot stream)          S3 bucket)
```

- **Plugins** turn data into artifacts.
- **Storage providers** put artifacts into repositories.
- The **controller** runs the workflow from start to finish.

Each layer can change on its own. A new database plugin doesn't touch
storage, and a new storage backend doesn't touch backup logic. The
controller has no idea how PostgreSQL works. It just calls `Backup()`.

## Why Build BOP?

Most setups I've seen fall into one of two camps:

1. **Script → storage**: cron jobs and shell scripts. Fragile, hard to
   scale, and nobody knows what's actually covered.
2. **Agent → backup server**: a commercial product with agents on every
   host. Works, but it's vendor-locked, complex, and rarely gives one view
   across everything.

Neither works well once the environment gets mixed:

- Databases: PostgreSQL, MySQL, MariaDB, Informix, MongoDB, Redis
- Containers: Docker, Kubernetes
- Filesystems: Linux, Windows, NAS, object storage

At that point the hard part isn't taking a backup. It's the scheduling,
inventory, verification and policy around it. That's what BOP focuses on.

## Core Principles

### 1. Orchestration First

BOP owns the workflow, not the storage. Storage sits behind an interface.
Today that's restic. It could be Borg, MinIO or S3 later without
changing the architecture.

### 2. Everything is a Plugin

There's no hardcoded logic for any data source. Every source implements
the same contract:

```go
BackupPlugin interface {
    Discover() ([]Resource, error)
    Backup(Resource) (Artifact, error)
    Restore(Artifact) error
    Verify(Artifact) error
    Health() error
    Metadata() PluginMetadata
}
```

The controller treats every plugin the same way.

`Verify()` is a quick **structural check**. It's not an integrity check of
the stored data and it's not a restore test. It runs right after
`Backup()`, before checksumming, encryption or upload, and asks "does
this artifact look right?" (is the dump parseable, is the tar complete).
Together with the other two checks, that gives three levels, cheapest
first:

1. `plugin.Verify()`: is the artifact well-formed? (local, milliseconds)
2. `StorageProvider.Verify()`: did it arrive in storage intact?
   (checksums, repository integrity)
3. Restore test (`plugin.Restore()` into a temporary target): can it
   actually be restored? (expensive, run less often)

### 3. Storage is Abstract

Storage providers share a contract too:

```go
StorageProvider interface {
    Store(Artifact) (SnapshotID, error)
    Retrieve(SnapshotID, Artifact) error
    Verify(SnapshotID) error
    Delete(SnapshotID) error
    Snapshots() ([]Snapshot, error)
    ApplyRetention(Policy) error
}
```

The only implementation right now is `ResticProvider`.

### 4. Inventory Driven

Hosts aren't discovered by shell scripts. One `inventory.yaml` lists the
hosts, plugins, retention policies and credentials.

Example:

```yaml
servers:
  prod-db:
    host: 192.168.1.10
    plugins:
      postgres:
      filesystem:
        config:
          paths:
            - /var/www
    retention:
      daily: 7
      weekly: 4
      monthly: 12
  staging:
    host: 192.168.1.20
    plugins:
      docker:
```

`plugins` is a map, not a list. A plugin with no settings (like `docker`
above) has a null value. A plugin with settings puts them under `config`.
The [Quickstart](03-getting-started/quickstart.md) has a full example.

Adding a server is a YAML change, not a code change. The format could
later move to a database or Kubernetes CRDs without the controller
noticing.

## Non-Goals

- BOP doesn't implement its own storage engine.
- BOP doesn't replace restic, Borg or similar tools. It builds on them.
- BOP isn't an all-in-one backup appliance.
