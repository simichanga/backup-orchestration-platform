# Out-of-Process Plugin Loading (Proposal)

**Status: proposal, not implemented.** The config already has
`plugins.dir` and `plugins.allow_unsigned`, but nothing uses them. This
is the design that would.

## The problem

All plugins are compiled into the `bop` binary (see the Plugin Engine
section of `docs/02-architecture.md`). Adding a data source means
changing BOP's code and shipping a new binary. That's fine for a small
set of built-in plugins, but not if someone wants a plugin that isn't in
the main repo, or wants to update one plugin without redeploying the
controller.

## Recommendation: subprocess + gRPC (the go-plugin approach)

The options I looked at:

- **Go's `plugin` package (`.so` files).** Rejected. No Windows support
  (and I develop on Windows), and the plugin has to be built with exactly
  the same Go version as `bop` or it fails to load with an unhelpful
  error. Too fragile for plugins built separately from BOP.
- **A custom stdin/stdout protocol.** Rejected. I'd be rebuilding
  framing, versioning and error handling that existing tools already get
  right.
- **Subprocess + gRPC over a local socket**, as implemented by
  `github.com/hashicorp/go-plugin` (used by Terraform, Vault, Packer and
  Nomad). **Recommended.** BOP starts the plugin binary, which serves a
  gRPC API over a local socket negotiated in a handshake. go-plugin
  handles process lifecycle, version negotiation and shutdown. It would
  also allow plugins in other languages later.

## Wire protocol

A protobuf gRPC service that mirrors `plugin.BackupPlugin`: `Discover`,
`Backup`, `Restore`, `Verify`, `Health` and `Metadata` become RPCs.

The important part: **the controller pipeline
(`internal/controller/controller.go`) doesn't change.** It only depends
on the `plugin.BackupPlugin` interface, built by a `PluginFactory`
(`func(srv, cfg, tempDir) (plugin.BackupPlugin, error)`, see
`Controller.RegisterPlugin`). An external plugin just needs a factory
that starts the subprocess through go-plugin and returns a small wrapper
whose six methods make gRPC calls. `RunJob`, verification, retention,
events and metrics stay as they are.

The informix plugin already works in a similar way: it talks to a
separate `ifx-agent` process over gRPC behind an interface.

Versioning: go-plugin's handshake includes a protocol version. BOP pins
one and refuses to load a plugin with a different version, with an error
that names both.

## Lifecycle: one process per job

The controller runs one job at a time (see `docs/05-operations.md`), and
plugin factories are already called fresh for each job. So the simplest
approach is to start the plugin process when the factory is called, use
it for that job, and kill it (`Client.Kill()`) when the job ends. No
pooling. That matches how in-process plugins work now (a new SSH executor
per job). If startup cost turns out to matter, that can change later.

## Security: signing, not sandboxing

This gives `plugins.allow_unsigned` a real meaning:

- Plugin binaries must be signed. Proposed tool: `minisign`, a single
  static binary with no PKI to set up.
- Before running anything from `plugins.dir`, BOP checks its signature
  against a trusted public key (`plugins.trusted_keys_file`, a new
  setting). Unsigned or badly signed binaries are refused with a clear
  error, not skipped quietly.
- `plugins.allow_unsigned: true` turns the check off for local
  development. BOP should log a warning on every startup when it's set,
  so it doesn't get left on in production by accident. That's the same
  "secure by default" approach as SSH host key checking and API tokens.

**Not in v1:** sandboxing beyond normal process isolation (no seccomp,
gVisor or containers). A plugin runs as the same OS user as
`bop controller`. Signing proves who published the binary, not that it's
safe to run. Real sandboxing could come later.

## Discovery

On startup, `bop controller` scans `plugins.dir` for executables named
`bop-plugin-<name>` (e.g. `bop-plugin-mysql`), checks each signature, and
registers it as `<name>` through the same `Controller.RegisterPlugin`
used by built-in plugins. To the controller, built-in and external
plugins look the same. A name that clashes with a built-in plugin is a
startup error.

## Out of scope

- **Hot reload.** New or updated plugins are picked up on controller
  restart only.
- **A plugin registry or marketplace.** Operators put binaries in
  `plugins.dir` with whatever deployment tooling they already use.
- **Non-Go plugins.** gRPC makes it possible later, but the plugin SDK
  stays Go-only for now.

## Open questions

1. `minisign`, or something more standard like `cosign`/Sigstore or GPG?
   `cosign` is heavier but common in container tooling, if plugin
   distribution ever goes that way.
2. Should a bad signature stop `bop controller` from starting, or just
   skip that plugin with a loud error? A bad cron expression already
   blocks startup (see the scheduler section of
   `docs/02-architecture.md`), so failing hard would be consistent.

HA comes first (see `docs/06-high-availability.md`).
