# N1MM+ Integration

OpenHamClock can receive live QSO data from N1MM+ (and DXLog) during contests. Each contact you log appears on the map in real time as a great-circle arc from your station to the worked station, color-coded by band.

## How It Works

```
N1MM+  ──── UDP (port 12060) ────▶  OpenHamClock Server
                                          │
                                          ▼
                                    Contest QSOs Layer
                                    (map arcs + stats)
```

N1MM+ broadcasts a UDP packet every time you log a contact. OpenHamClock listens for these broadcasts and plots each QSO on the map.

## Quick Start

### Step 1: Enable in OpenHamClock

Add to your `.env` file:

```env
N1MM_UDP_ENABLED=true
N1MM_UDP_PORT=12060
```

Restart the server after changing `.env`.

### Step 2: Configure N1MM+

1. Open N1MM+ → **Config → Configure Ports, Mode Control, Audio, Other...**
2. Click the **Broadcast Data** tab
3. Check **Contact** (sends a UDP packet on every logged QSO)
4. Set the **Radio Nr** to match your station
5. In the broadcast address list, add the OpenHamClock machine's IP:
   - Same machine: `127.0.0.1:12060`
   - Different machine on LAN: `192.168.1.100:12060` (use your OHC machine's IP)
6. Click **OK**

> **Tip:** N1MM+ can broadcast to multiple addresses. If you already have other software listening (like DXKeeper), just add OpenHamClock as an additional entry.

### Step 3: Enable the Map Layer

1. In OpenHamClock, open **Settings** (gear icon)
2. Go to **Map Layers** tab
3. Find **Contest QSOs** under Amateur and enable it
4. Log a contact in N1MM+ — it should appear on the map within seconds

## Configuration Options

| Variable | Default | Description |
|---|---|---|
| `N1MM_UDP_ENABLED` | `false` | Set to `true` to enable |
| `N1MM_UDP_PORT` | `12060` | UDP port (must match N1MM+) |
| `N1MM_MAX_QSOS` | `200` | Max QSOs in memory |
| `N1MM_QSO_MAX_AGE_MINUTES` | `360` | Retention period (6 hours) |

## Docker Users

The `docker-compose.yml` already maps the UDP port:

```yaml
ports:
  - '12060:12060/udp'
```

Set `N1MM_UDP_ENABLED=true` and restart:

```bash
docker compose down && docker compose up -d
```

## Firewall Notes

UDP port 12060 must be open on the OpenHamClock machine:
- **Windows:** Allow through Windows Firewall when prompted
- **Linux:** `sudo ufw allow 12060/udp`
- **macOS:** Usually works without changes on local network

## Testing Without a Live Contest

Send a test QSO via the HTTP API:

```bash
curl -X POST http://localhost:3000/api/contest/qsos \
  -H "Content-Type: application/json" \
  -d '[{
    "call": "W1AW",
    "freq": 14.250,
    "mode": "SSB",
    "timestamp": "2025-01-01T12:00:00Z",
    "grid": "FN31",
    "exchange": "599 CT"
  }]'
```

> The POST endpoint requires authentication if `API_WRITE_KEY` is set.

## Also Works With

- **DXLog** — same N1MM+ UDP broadcast format, configure identically
- **HTTP API** — any logger can POST JSON to `/api/contest/qsos`
