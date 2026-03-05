# PSKReporter

Real-time digital mode reception reports via the PSKReporter MQTT feed. Shows who's hearing your signal and who you're hearing on a live map.

## How It Works

The OpenHamClock server maintains a single MQTT connection to `mqtt.pskreporter.info` and relays spots to browser clients via Server-Sent Events (SSE). This means:

- One MQTT connection shared across all users (not one per browser tab)
- Spots are buffered and pushed every 15 seconds
- New clients receive recent spots (up to 1 hour) on connect
- Connection auto-recovers with exponential backoff

## Subscription Modes

### Callsign Mode (default)
Subscribe by your callsign to see:
- **TX spots** — stations hearing your signal
- **RX spots** — stations you're hearing

### Grid Mode
Subscribe by 4-character grid square to see all activity in your area, regardless of callsign. Useful for band assessment before transmitting.

The mode is selectable in the PSK Reporter panel header.

## Setup

No special configuration needed — PSKReporter works automatically when your callsign is set. The MQTT broker at `mqtt.pskreporter.info:1886` uses WebSocket Secure (wss).

## Spot Data

Each spot includes: sender callsign, sender grid, receiver callsign, receiver grid, frequency, mode, SNR, band, and timestamp. Spots with valid grids are plotted as great-circle arcs on the map.

## Connection Status

The PSK Reporter panel footer shows the current connection method:
- **MQTT Connected** — real-time streaming active
- **Disconnected** — will auto-reconnect with backoff

## Rate Limiting

PSKReporter rate-limits aggressively. The server uses the `UpstreamManager` with exponential backoff (up to 30 minutes) to avoid getting blocked.
