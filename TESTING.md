# Trying out BOP

This page is about getting BOP running on your own machine so you can
click around. For the technical details, see [README.md](README.md) and
[docs/](docs).

## What is this thing?

BOP backs up databases and files on other machines. You list your hosts
and what to back up in `inventory.yaml`. BOP connects over SSH, runs the
backup and stores it with [restic](https://restic.net/). It can run on a
schedule, keep backups for as long as your retention policy says, and
check that the stored backup can actually be restored.

It also has a web dashboard where you can see your hosts, the jobs that
have run, and trigger a backup with a button.

## The fastest way to see it work (~2 minutes)

First check that you have everything installed:

```
make setup
```

It tells you exactly which tool is missing, if any. Then:

```
make demo
```

This works on Windows and Linux. `make` runs `scripts\try-it-out.ps1` or
`scripts/try-it-out.sh` depending on the OS. Without `make`, run the
script directly (`.\scripts\try-it-out.ps1` on Windows,
`./scripts/try-it-out.sh` on Linux). See
[Building and running](README.md#building-and-running) for more on the
make targets.

The script:

1. Builds BOP.
2. Starts a small Docker container to act as the server being backed up.
   It's just a folder with one text file in it.
3. Starts a real `bop controller` pointed at that container.
4. Opens the dashboard in your browser.

The terminal prints two tokens. Paste one into the "API token" box:

- `demo-read-token` can view everything but can't trigger anything.
- `demo-write-token` can also trigger backups.

Use `demo-write-token`, click **Connect**, then **Trigger backup** and
pick the only host/plugin listed. Within a few seconds the job goes from
queued to succeeded, a snapshot appears, and the job page shows the event
timeline. The ring-shaped "seal" icon on that page fills in according to
which verification steps actually passed, not just whether the job
finished.

When you're done, close the tab, press **Ctrl+C** in the terminal, and
run:

```
make demo-clean
```

That removes the Docker container and the temp folder the script used.
Nothing else on your machine is changed.

## If something goes wrong

Run `make setup` if you haven't. It checks for Go, Node, Docker, restic
and the SSH key tools, and tells you how to install whatever is missing.

The other common problem is **port 22 already in use**. BOP always
connects on port 22, so if you already run an SSH server locally, stop it
first. The script checks for this and exits with a message instead of
failing halfway.

The terminal running `make demo` shows the controller's normal JSON logs,
the same ones you'd see in production.

## Looking at it without the demo data

To see the empty app (connect screen, layout, no data) you don't need
Docker or restic. `make setup` already created `config.yaml` and
`inventory.yaml` with a placeholder host that won't connect anywhere:

```
make run
```

Open `http://127.0.0.1:9091/` and paste the token from
`data/api-tokens.txt` (`type data\api-tokens.txt` on Windows,
`cat data/api-tokens.txt` on Linux). Everything shows zero until a job
runs. When you want to back up something real, add a host to
`inventory.yaml` (see
[docs/03-getting-started/inventory-reference.md](docs/03-getting-started/inventory-reference.md)).

## What to look at

- **Dashboard**: fleet-wide stats, recent jobs, recent events.
- **Hosts**: what's in the inventory (one demo host here).
- **Jobs**: every backup run, filterable by status. Click one for its
  event timeline and verification seal.
- **Snapshots**: what's stored, per host.
- **Events**: the raw event feed.
- **Trigger backup** (top right): runs a backup now, outside the
  schedule.

Try reconnecting with `demo-read-token` and clicking "Trigger backup". It
fails with a clear permission error and keeps you logged in, which is
what should happen with a read-only token.
