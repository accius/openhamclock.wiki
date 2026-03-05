# APRS Integration

Real-time position tracking from the APRS-IS network. Read-only connection (no transmit capability).

## Setup

Add to `.env`:

```env
APRS_ENABLED=true
APRS_FILTER=r/40.12/-74.82/500
```

The filter is strongly recommended to limit data volume. Without it, you'll receive all APRS traffic worldwide.

## Filter Syntax

| Filter | Example | Description |
|---|---|---|
| Range | `r/40/-75/500` | Stations within 500km of lat/lon |
| Callsign | `b/W1ABC/K2DEF` | Only specific callsigns |
| Prefix | `p/W/K/N` | US prefix filter |

Multiple filters can be combined: `r/40/-75/500 b/W1ABC`

## Configuration

| Variable | Default | Description |
|---|---|---|
| `APRS_ENABLED` | `false` | Enable APRS-IS connection |
| `APRS_HOST` | `rotate.aprs2.net` | APRS-IS server (auto-rotates) |
| `APRS_PORT` | `14580` | Standard APRS-IS port |
| `APRS_FILTER` | _(empty)_ | Server-side filter |
| `APRS_MAX_AGE_MINUTES` | `60` | How long stations stay in cache |

## Data

The server parses APRS position packets and caches up to 500 stations. Each station includes: callsign, latitude/longitude, symbol, speed, course, altitude, and comment field. Stations are pruned after the configured max age.

## API

`GET /api/aprs/stations` returns all cached stations with their positions and metadata.
