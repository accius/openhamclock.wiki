# Deployment Guide

## Local / Desktop

Works on Linux, macOS, and Windows. Requires Node.js 18+ and Git.

### One-Line Install (Linux / macOS)

```bash
curl -fsSL https://raw.githubusercontent.com/accius/openhamclock/main/scripts/setup-linux.sh | bash
```

This clones the repo, installs dependencies, builds the frontend, creates `.env`, and generates a `run.sh` launcher. After install, edit `~/openhamclock/.env` to set your `CALLSIGN` and `LOCATOR`, then start with `~/openhamclock/run.sh`.

### Auto-Start on Boot (systemd)

```bash
curl -fsSL https://raw.githubusercontent.com/accius/openhamclock/main/scripts/setup-linux.sh | bash -s -- --service
```

Creates a systemd service that starts OpenHamClock on boot. Manage it with:

```bash
sudo systemctl restart openhamclock    # Restart (after .env changes)
sudo systemctl status openhamclock     # Check status
sudo journalctl -u openhamclock -f     # View logs
```

> **macOS note:** macOS does not use systemd. Use `~/openhamclock/run.sh` to start manually, or `npm run electron` for a native desktop window.

### Manual Install (all platforms)

```bash
git clone https://github.com/accius/openhamclock.git
cd openhamclock
npm ci
npm start
```

---

## Raspberry Pi

One-line install for Raspberry Pi 3B, 3B+, 4, and 5.

### Supported OS

| OS | Debian | Status | Display |
|---|---|---|---|
| Raspberry Pi OS Bookworm | 12 | ✅ Recommended | X11 (openbox / LXDE) |
| Raspberry Pi OS Trixie | 13 | ✅ Supported | Wayland (labwc) |
| Raspberry Pi OS Bullseye | 11 | ⚠️ Legacy | X11 |

### Kiosk Mode (dedicated display)

```bash
curl -fsSL https://raw.githubusercontent.com/accius/openhamclock/main/scripts/setup-pi.sh | bash -s -- --kiosk
```

The Pi boots directly into fullscreen Chromium showing OpenHamClock. Automatically detects Wayland (Trixie) or X11 (Bookworm).

### Server-Only (headless)

```bash
curl -fsSL https://raw.githubusercontent.com/accius/openhamclock/main/scripts/setup-pi.sh | bash -s -- --server
```

Runs as a web server only. Access from any browser on your LAN.

### Standard Install

```bash
curl -fsSL https://raw.githubusercontent.com/accius/openhamclock/main/scripts/setup-pi.sh | bash
```

### After Installation

```bash
nano ~/openhamclock/.env              # Set CALLSIGN and LOCATOR
sudo systemctl restart openhamclock   # Apply changes
```

The setup script installs Node.js 22 LTS, builds the frontend, creates a systemd service, enables `SETTINGS_SYNC=true` (so `.env` values appear in the UI immediately), and installs `fonts-noto-color-emoji` for proper emoji rendering.

---

## Docker

### Docker Compose (recommended)

```bash
docker-compose up -d
```

### Manual Build

```bash
docker build -t openhamclock .
docker run -d -p 3000:3000 -p 2237:2237/udp --name openhamclock openhamclock
```

The UDP port mapping is only needed for WSJT-X integration.

### Environment Variables

```bash
docker run -d \
  -p 3000:3000 \
  -e CALLSIGN=K0CJH \
  -e LOCATOR=EN10 \
  -e HOST=0.0.0.0 \
  openhamclock
```

### Docker with N1MM+

The `docker-compose.yml` already maps the N1MM UDP port:

```yaml
ports:
  - '12060:12060/udp'
```

Set `N1MM_UDP_ENABLED=true` in your `.env` and restart. See [[N1MM Integration]] for full setup.

---

## Railway (Cloud)

Railway deployment files (`railway.toml`, `railway.json`) are included.

### Deploy from CLI

```bash
railway up
```

### Deploy from GitHub

Connect your GitHub repo to Railway for automatic deploys on every push.

### Required Environment Variables

| Variable | Value | Notes |
|---|---|---|
| `CALLSIGN` | Your callsign | Required |
| `LOCATOR` | Your grid | Required |
| `HOST` | `0.0.0.0` | Required for Railway |
| `LOG_LEVEL` | `warn` | Recommended |
| `WSJTX_RELAY_KEY` | Random string | Only for WSJT-X relay |

### Railway Limitations

- No UDP — WSJT-X requires the [[WSJT-X Integration|relay agent]]
- No outbound telnet — custom DX cluster connections may be blocked (use Proxy or HamQTH source)
- NASA SDO solar images use Helioviewer fallback automatically

---

## Updating

### Git installations

```bash
cd ~/openhamclock
./scripts/update.sh
sudo systemctl restart openhamclock
```

### Auto-update

Set in `.env`:

```env
AUTO_UPDATE_ENABLED=true
AUTO_UPDATE_INTERVAL_MINUTES=60
AUTO_UPDATE_ON_START=false
AUTO_UPDATE_EXIT_AFTER=true
```

You can also click the **UPDATE** button in the header bar.

### Docker

```bash
docker-compose pull && docker-compose up -d
```

### Railway

Push to your connected GitHub repo, or run `railway up`.
