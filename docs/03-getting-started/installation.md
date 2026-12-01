# Installation

## Prerequisites

- **Go 1.25+** if you're building from source.
- **restic** 0.16.0 or newer on the controller host.
- **SSH key access** from the controller to each target host.
- Whatever you're backing up (PostgreSQL, MariaDB, Docker, etc.) on the
  target hosts.

## Download Binary

Each release on the
[Releases page](https://github.com/simichanga/backup-orchestration-platform/releases)
has a Linux amd64 tarball, a Windows amd64 zip and a `checksums.txt`.

```bash
VERSION=v0.3.0
curl -LO https://github.com/simichanga/backup-orchestration-platform/releases/download/$VERSION/bop-$VERSION-linux-amd64.tar.gz
curl -LO https://github.com/simichanga/backup-orchestration-platform/releases/download/$VERSION/checksums.txt
sha256sum --ignore-missing -c checksums.txt
tar xzf bop-$VERSION-linux-amd64.tar.gz
sudo mv bop /usr/local/bin/bop
```

For hosts that should keep themselves up to date, see
[deploy/README.md](../../deploy/README.md).

## Building from source

```bash
git clone https://github.com/simichanga/backup-orchestration-platform.git
cd backup-orchestration-platform
make build
sudo cp bin/bop /usr/local/bin/
```

`go build -o bin/bop ./cmd/bop` also works without Node.js, since the
built web UI is committed.

All plugins are compiled into the `bop` binary, so there's nothing extra
to install for the [Quickstart](quickstart.md). The `plugins.dir` config
key is reserved for loading external plugins later.

## Setting up a systemd service

```systemd
[Unit]
Description=Backup Orchestration Platform
After=network.target

[Service]
ExecStart=/usr/local/bin/bop controller --config /etc/bop/config.yaml
Restart=always
User=bop
Group=bop

[Install]
WantedBy=multi-user.target
```

Save it as `/etc/systemd/system/bop.service`, then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bop
```

## Verify installation

```bash
bop version
bop controller --help
```
