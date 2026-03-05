# N3FJP Integration

Map QSO arcs from N3FJP Amateur Contact Log and compatible logging software.

## Setup

N3FJP integration uses a UDP bridge that forwards logged QSOs to OpenHamClock's HTTP API.

### Configuration

| Variable | Default | Description |
|---|---|---|
| `N3FJP_QSO_RETENTION_MINUTES` | `1440` | How long QSOs stay in memory (24 hours) |

### API

| Endpoint | Method | Description |
|---|---|---|
| `/api/n3fjp/qso` | POST | Ingest a single QSO |
| `/api/n3fjp/qsos` | GET | Retrieve recent QSOs |

### Map Layer

Enable the **N3FJP Logged QSOs** layer in Settings → Map Layers to see QSO arcs on the map. Each QSO is resolved to coordinates via grid square or callsign prefix estimation.

### POST Format

```json
{
  "dx_call": "W1AW",
  "freq": 14.250,
  "mode": "SSB",
  "grid": "FN31"
}
```

> The POST endpoint requires authentication if `API_WRITE_KEY` is set.
