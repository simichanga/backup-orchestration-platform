# Documentation

## Use BOP

1. [Introduction](01-introduction.md): what BOP is and the ideas behind it.
2. [Installation](03-getting-started/installation.md)
3. [Quickstart](03-getting-started/quickstart.md): first backup, snapshot list and restore.
4. [Configuration reference](03-getting-started/configuration.md): `config.yaml`, secrets.
5. [Inventory reference](03-getting-started/inventory-reference.md): hosts, plugins, retention, schedules.
6. [Operations](05-operations.md): systemd unit, HTTP API, web console, monitoring, known caveats.
7. [Deployment](../deploy/README.md): releases and the pull-based updater.
8. [Trying it out](../TESTING.md): the `make demo` walkthrough.

## Understand and extend BOP

- [Architecture](02-architecture.md): components, the job pipeline, events.
- [Writing a plugin](04-writing-plugins.md): the `BackupPlugin` contract and testing expectations.
- [Web console](../web/README.md): the React app and its design.

## Plans

- [High availability](06-high-availability.md): active-passive controllers (step 1 done).
- [External plugins](07-out-of-process-plugins.md): subprocess + gRPC (not built).
- [Roadmap](08-roadmap.md)
