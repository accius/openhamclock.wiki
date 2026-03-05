# Getting Started

## Quick Start

```bash
git clone https://github.com/accius/openhamclock.git
cd openhamclock
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser. On first run, the server creates a `.env` file from `.env.example` and builds the React frontend automatically. A setup wizard walks you through entering your callsign and grid locator.

## Minimum Requirements

- **Node.js 18+** (22 LTS recommended)
- **Git** (for cloning and updates)
- **Any modern browser** (Chrome, Firefox, Edge, Safari)
- **~150 MB RAM** for the server process

## Configuration

The only two things you need to set are your callsign and grid locator. You can do this through the browser Settings panel (gear icon) or by editing `.env` directly:

```bash
# .env — the only two lines you need to change
CALLSIGN=K0CJH
LOCATOR=EN10
```

Restart with `npm start` after editing `.env`.

> **Tip:** Files starting with `.` are hidden by default on Linux, Mac, and Raspberry Pi. Use `ls -la` in a terminal to see `.env`, or `Ctrl+H` in a Linux file manager.

## Development Mode

For development with hot reload, run two terminals:

```bash
# Terminal 1 — Backend API (http://localhost:3001)
node server.js

# Terminal 2 — Frontend with hot reload (http://localhost:3000)
npm run dev
```

The Vite dev server on port 3000 proxies all `/api` requests to the backend on port 3001.

## Accessing from Other Devices

To access OpenHamClock from your phone, tablet, or another computer on your LAN:

1. Edit `.env` and set `HOST=0.0.0.0`
2. Restart with `npm start`
3. Open `http://<your-computer-ip>:3000` from the other device

To find your local IP: run `ipconfig` (Windows) or `ip addr` (Linux/Mac).

## What's Next

- [[Configuration Reference]] — Full list of all settings
- [[Deployment Guide]] — Raspberry Pi kiosk, Docker, Railway cloud
- [[Features Overview]] — Tour of all dashboard panels
