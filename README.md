<h1 align="center">Vaultline</h1>

<p align="center">Self-hosted iPhone and iPad backups to your own Linux host or NAS, over USB or Wi-Fi.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/thaibao9915-beep/vaultline?style=social" alt="GitHub stars"> ·
  <img src="https://img.shields.io/github/last-commit/thaibao9915-beep/vaultline" alt="Last commit"> ·
  <img src="https://img.shields.io/github/issues/thaibao9915-beep/vaultline" alt="Open issues"> ·
  <img src="https://img.shields.io/badge/language-Go-00ADD8" alt="Primary language: Go">
</p>

Vaultline lets you back up an iPhone or iPad to your own Linux host or NAS through a browser. It is designed for a single administrator and runs libimobiledevice, usbmuxd, and netmuxd inside a privileged container. It supports USB device discovery, Wi-Fi backups, scheduled backups, read-only backup inspection, backup encryption, and optional notifications.

This project is a mirror of [razeencheng/iosbackup](#provenance-and-credits). The Chinese documentation is available in [README.zh-CN.md](README.zh-CN.md).

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Upgrade and rollback](#upgrade-and-rollback)
- [Troubleshooting](#troubleshooting)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [Documentation](#documentation)
- [Provenance and credits](#provenance-and-credits)
- [License](#license)

## What it does

Vaultline runs as a web service on a machine you control. You connect an iPhone or iPad to that machine over USB, or pair it over Wi-Fi, and the service drives a device backup and stores the result in a directory on the host. Backups are kept under `data/backups`, and the service can read them back for inspection without modifying them.

The local Web UI has no telemetry and loads no remote frontend assets. Outbound requests are made only for notification channels that an administrator has explicitly configured.

## Features

| Area | Capability | Status |
| --- | --- | --- |
| Discovery | USB device discovery and pairing | Core |
| Connectivity | Remote USB connector for devices attached to another computer on your network | Core |
| Backups | Manual backups from the Web UI | Core |
| Backups | Scheduled automatic backups | Core |
| Backups | Wi-Fi backups | Core |
| Security | Backup encryption enable, disable, and change-password workflows | Core |
| Inspection | Read-only backup browsing | Core |
| Notifications | Telegram, SMTP, WeCom, Bark, and webhook notifications | Optional, admin-configured |
| Restore | Whole-device restore | Experimental, disabled by default |
| Restore | Local unpack of backups | Experimental, disabled by default |
| Restore | Local backup deletion | Experimental, disabled by default |

See [docs/FEATURE_STATUS.md](docs/FEATURE_STATUS.md) before enabling any experimental operation.

## Quick start

### Requirements

- A Linux host or NAS with Docker Engine and Docker Compose.
- An iPhone or iPad whose passcode you know, and a USB data cable.
- Enough free disk space for a complete device backup.
- Images are built for `linux/amd64` and `linux/arm64`. Native device operation on Windows or macOS is not promised.

For Synology DSM, follow the [Synology guide](docs/manual/synology.md).

### 1. Get the project and start the service

```bash
git clone https://github.com/thaibao9915-beep/vaultline.git
cd vaultline
docker compose up -d
docker compose logs iosbackup
```

The Compose service is named `iosbackup` and listens on port `9000`. Settings are defined in [compose.yaml](compose.yaml).

### 2. Sign in

Open `http://<Linux-host>:9000/` in a browser and sign in with the administrator password shown in the first-start log. The administrator password and the encryption master key are generated automatically and stored in `data/configs`. Restarts and upgrades reuse them. Do not share the first-start log.

### 3. Complete your first backup

1. Connect the iPhone or iPad to the Linux host over USB.
2. Unlock the device and tap **Trust** when prompted.
3. Follow the setup wizard and confirm the device shows **USB**.
4. Click **Back up now**.

After a successful USB backup, follow the [Wi-Fi guide](docs/manual/wifi.md) to enable wireless backups, then set up [scheduling](docs/manual/scheduling.md).

If the host has no free USB port, use the [remote USB connector](docs/manual/connector.md) to bridge a device attached to another computer on your network.

For a step-by-step walkthrough with screenshots, see [docs/QUICKSTART.md](docs/QUICKSTART.md). For advanced setup, see [docs/manual/installation.md](docs/manual/installation.md).

## Usage

Common operations with the Compose service:

```bash
# Follow logs for the running service
docker compose logs -f iosbackup

# Show the last 200 log lines
docker compose logs --tail=200 iosbackup

# Check the health endpoint from the host
curl -fsS http://127.0.0.1:9000/healthz

# Stop the service
docker compose down
```

The container needs the following host access, which is declared in [compose.yaml](compose.yaml):

```text
--privileged
--network host
/dev/bus/usb:/dev/bus/usb
/run/udev:/run/udev:ro
```

> **Security warning:** privileged mode grants host-level access. Run Vaultline only on a trusted host and a trusted network. Do not expose the Web UI directly to the public Internet. Even with authentication enabled, place it behind a firewall, a VPN, or an authenticated HTTPS reverse proxy.

Persistent data lives in three directories:

| Path | Contents |
| --- | --- |
| `data/backups` | Device backups |
| `data/configs` | Settings, administrator password, default `secret_key`, and encrypted secrets |
| `data/lockdown` | Pairing records (mounted at `/var/lib/lockdown` in the container) |

Back up all three before any upgrade.

## Configuration

Configuration is documented in [docs/manual/configuration.md](docs/manual/configuration.md). Notification channels are described in [docs/manual/notifications.md](docs/manual/notifications.md), and an example notification configuration is provided at [configs/notification_config_example.json](configs/notification_config_example.json). Webhook triggers are described in [docs/WEBHOOK_GUIDE.en.md](docs/WEBHOOK_GUIDE.en.md).

Keep the master key used for stored secrets unchanged. Changing it makes previously encrypted secrets unreadable.

## Upgrade and rollback

Before upgrading, back up `data/backups`, `data/configs`, `data/lockdown`, your Compose configuration, and any external credentials in use.

```bash
docker compose pull
docker compose up -d
```

After upgrading, verify the `/healthz` and `/api/version` endpoints, the logs, device pairing, and a complete USB backup on a non-critical device.

Before rolling back, follow the [rollback steps](docs/manual/upgrade.md#rollback-steps) to confirm the target version can read your current data and configuration. Do not roll back persisted data blindly. Restore a volume snapshot only when the release notes say the on-disk format is incompatible. A rollback should use a recorded version tag or digest, because a mutable `latest` tag cannot identify an old version.

See [docs/OPERATIONS.md](docs/OPERATIONS.md) for the full upgrade, rollback, volume-backup, and log procedures.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No device appears | Reconnect USB, answer any passcode prompt or unlock the device and tap **Trust**, verify the USB and udev mounts, then refresh. |
| `mobilebackup2 (-4)` or Wi-Fi disconnects | Reconnect the device, retry over USB, check for authorization prompts on the device, and verify the network connection. |
| Locked-device or passcode error | Unlock the device and enter the passcode if prompted. The screen does not need to stay on. |
| No space, read-only, or permission denied | Check free space and host permissions for `data/backups`, `data/configs`, and `data/lockdown`. |
| Container runs but the UI is unavailable | Run `docker compose logs --tail=200 iosbackup` and check `http://127.0.0.1:9000/healthz`. |

See [docs/manual/troubleshooting.md](docs/manual/troubleshooting.md) and [docs/OPERATIONS.md](docs/OPERATIONS.md) for detailed diagnostics.

## Project structure

<details>
<summary>Top-level layout and main directories</summary>

```text
.
├── cmd/
│   ├── iosbackup/        # Main service entry point
│   └── iosbk-connector/  # Remote USB connector
├── internal/app/         # Application logic, HTTP routes, backup pipeline, and static UI assets
├── docs/                 # Operations, development, feature status, and user manuals
├── configs/              # Example configuration files
├── .github/              # Issue templates, pull request template, and CI workflows
├── compose.yaml          # Docker Compose service definition
├── Dockerfile            # Container image build
├── Makefile              # Project build helpers
├── go.mod / go.sum       # Go module definition
├── CHANGELOG.md
├── SECURITY.md
└── SUPPORT.md
```

</details>

## Development

The Go module is defined in [go.mod](go.mod). Run the standard Go tooling from the repository root:

```bash
# Download module dependencies
go mod download

# Build the main service and the connector
go build ./cmd/iosbackup
go build ./cmd/iosbk-connector

# Run the test suite
go test ./...
```

The [Makefile](Makefile) contains additional build helpers. The full developer workflow, including testing guidance, is in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). Test documentation is in [docs/TESTING_GUIDE.en.md](docs/TESTING_GUIDE.en.md).

## Contributing

Contributions are welcome. To propose a change:

```bash
# 1. Fork the repository on GitHub, then clone your fork
git clone https://github.com/<your-username>/vaultline.git
cd vaultline

# 2. Create a topic branch
git checkout -b my-change

# 3

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/thaibao9915-beep/vaultline"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="thaibao9915-beep/vaultline star, fork and clone history" src="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/thaibao9915-beep/vaultline"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="thaibao9915-beep/vaultline sponsor" src="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/thaibao9915-beep/vaultline/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
