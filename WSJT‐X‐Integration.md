# WSJT-X Integration

Live FT8, FT4, JT65, JT9, and WSPR decodes from WSJT-X, JTDX, or any compatible software. Decoded stations appear on the map in real time.

## Local Setup (Same Machine)

1. Ensure `WSJTX_ENABLED=true` in `.env` (this is the default)
2. In WSJT-X: **Settings → Reporting → UDP Server**
3. Set **Address** to `127.0.0.1` and **Port** to `2237`
4. Check "Enable"
5. Start decoding — spots appear in OpenHamClock within seconds

## LAN Setup (Different Machine)

1. Set `HOST=0.0.0.0` in OpenHamClock's `.env`
2. In WSJT-X: set UDP Server address to your OpenHamClock machine's IP (e.g. `192.168.1.100`) and port `2237`
3. Make sure UDP port 2237 is not blocked by a firewall

## Cloud Setup (Relay Agent)

WSJT-X sends data over UDP, which only works on a local network. For cloud deployments (Railway, openhamclock.com), the WSJT-X Relay Agent bridges the gap.

### How It Works

```
WSJT-X  ──UDP──▶  Relay Agent  ──HTTPS──▶  OpenHamClock Server
(your PC)          (your PC)                (cloud)
```

### Setup

1. On your server, set `WSJTX_RELAY_KEY` to a strong random string:
   ```
   WSJTX_RELAY_KEY=my-super-secret-relay-key-2024
   ```

2. On your local machine, start the relay:
   ```bash
   cd wsjtx-relay
   node relay.js --url https://openhamclock.com --key my-super-secret-relay-key-2024
   ```

3. In WSJT-X: Settings → Reporting → UDP Server → `127.0.0.1:2237`

### One-Click Download

The dashboard provides downloadable relay scripts for each platform:
- **Windows:** `.bat` file that auto-downloads portable Node.js
- **macOS:** `.command` file (double-click to run)
- **Linux:** `.sh` file

These are pre-configured with your server URL and relay key.

### Relay Agent Details

The relay agent has zero npm dependencies (uses only Node.js built-ins), batches messages every 2 seconds for efficiency, and auto-reconnects on connection drops. Each browser session gets its own relay data stream, so multiple operators can share the same server.

## What Gets Displayed

- Decoded callsigns, frequencies, and signal reports (SNR)
- Grid squares plotted on the map
- CQ calls highlighted
- Band change detection (clears stale decodes)
- QSO logging events
- WSPR decode display

## Location Resolution

For each decoded callsign, OpenHamClock resolves coordinates in this order:
1. Grid square from the decoded message (most accurate)
2. Grid cache from prior CQ/exchange messages
3. HamQTH/QRZ callsign lookup cache
4. Callsign prefix estimation

## Compatible Software

Any software using the WSJT-X UDP protocol works:
- **WSJT-X**
- **JTDX** (same UDP settings)
- **JS8Call**
- **GridTracker** (can relay to OHC)
