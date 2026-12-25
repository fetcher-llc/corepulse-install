# CorePulse: self-hosted network monitor for Docker

CorePulse watches your devices, services, traffic and logs from one small server of your own. It runs as a
set of Docker containers, managed with Docker Compose.

[Website](https://corepulse.fetcher.org/) ·
[Install guide](https://corepulse.fetcher.org/docs/install.html) ·
[Releases](https://github.com/fetcher-llc/corepulse-install/releases) ·
[Docker images](https://github.com/orgs/fetcher-llc/packages)

This repository holds what installs and upgrades use: the installer, the release list and the release notes.

## Install with Docker

### What you need

- A Linux server or VM, x86-64 or ARM64, with a fixed address
- 2 cores, 3 GB of memory and 20 GB of free disk (4 cores and 8 GB for 100+ devices)
- [Docker Engine](https://docs.docker.com/engine/install/) 24 or newer with the compose plugin, `curl` and `openssl`
- Ports 80 and 443 free

### Quick start

```bash
curl -fsSL https://raw.githubusercontent.com/fetcher-llc/corepulse-install/main/install.sh | bash
```

Read [install.sh](install.sh) first if you like. It:

1. downloads the newest release and checks its SHA-256 and signature;
2. unpacks it, `compose.yaml` included, into `/opt/corepulse`;
3. runs `./corepulsectl install`, which asks which names and addresses the site answers on, writes `.env` with
   fresh secrets, downloads the images and starts the containers.

At the end it prints the address to open and a one-time setup code for creating the first admin account.

### Install by hand

Without the install script. Set `VERSION` to the newest one under
[Releases](https://github.com/fetcher-llc/corepulse-install/releases). This checks the download's SHA-256 only; to
check its signature too, see [Signatures](https://corepulse.fetcher.org/docs/install.html#signatures).

```bash
VERSION=0.18.0
curl -fsSLO "https://github.com/fetcher-llc/corepulse-install/releases/download/v$VERSION/corepulse-$VERSION.tar.gz"
curl -fsSLO "https://github.com/fetcher-llc/corepulse-install/releases/download/v$VERSION/corepulse-$VERSION.tar.gz.sha256"
sha256sum -c "corepulse-$VERSION.tar.gz.sha256"
sudo mkdir -p /opt/corepulse && sudo chown "$USER" /opt/corepulse
tar -xzf "corepulse-$VERSION.tar.gz" -C /opt/corepulse --strip-components=1
cd /opt/corepulse
./corepulsectl install
```

Use `./corepulsectl install` for the first start, not `docker compose up`: `compose.yaml` needs the secrets and
the Docker network that `corepulsectl` creates.

### Docker images

| Image | What it is |
|---|---|
| `ghcr.io/fetcher-llc/corepulse` | CorePulse itself: web interface, poller, receivers and scanner |
| `ghcr.io/fetcher-llc/corepulse-proxy` | HTTPS front end (Caddy) |
| `ghcr.io/fetcher-llc/corepulse-radius` | RADIUS server for access control; optional, off by default |

`compose.yaml` also uses PostgreSQL and a read-only Docker socket proxy, both pinned by digest. CorePulse's own
images are signed, and `./corepulsectl` checks the signatures. They are parts of one Compose setup and are not
meant to be started one by one with `docker run`.

### Ports

| Port | For |
|---|---|
| TCP 80, 443 | Web interface |
| UDP 514 | Syslog |
| UDP 162 | SNMP traps |
| UDP 2055 | NetFlow and IPFIX |
| UDP 6343 | sFlow |
| UDP 1812, 1813 | RADIUS, only after `./corepulsectl access-control on` |

### Day to day

Run these in `/opt/corepulse`:

| Command | What it does |
|---|---|
| `./corepulsectl status` | Show the containers |
| `./corepulsectl logs [service]` | Follow the logs |
| `./corepulsectl setup-code` | Show the one-time setup code again |
| `./corepulsectl doctor` | Check the usual causes of trouble |
| `./corepulsectl upgrade` | Back up, then move to the newest release |
| `./corepulsectl stop` / `start` | Stop or start all containers |

Certificates, servers without internet access and removing CorePulse are covered in the
[install guide](https://corepulse.fetcher.org/docs/install.html). Each release also includes the full guides
(`docs/INSTALL.md`, `docs/UPGRADE.md`, `docs/SECURITY.md`).

## In this repository

- `install.sh`: the installer above.
- `releases.txt`: one line per release (`version|date|channel|bundle URL|bundle SHA-256|notes URL`), read by
  the installer, by `./corepulsectl upgrade` and by CorePulse's update notices.
- `notes/`: each release's notes.

Each release has the bundle (`corepulse-VERSION.tar.gz`), an offline bundle with every image for servers
without internet access (`corepulse-VERSION-offline-amd64.tar`), and a `.sha256` file for each.

## Security problems

Please report them privately: Security → Report a vulnerability, in this repository.

## License

CorePulse is © Fetcher LLC, licensed under the Functional Source License 1.1 (ALv2 future license);
the license ships with each release.
