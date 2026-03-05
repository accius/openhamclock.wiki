# Rotator Control

Control your antenna rotator from OpenHamClock. Currently supports PstRotatorAz via UDP.

## Setup

Set in `.env`:

```env
ROTATOR_PROVIDER=pstrotator_udp
PSTROTATOR_HOST=192.168.1.43
PSTROTATOR_UDP_PORT=12000
```

The server polls PstRotatorAz every second and caches the azimuth reading. The REST API provides zero-latency reads.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `ROTATOR_PROVIDER` | `none` | Set to `pstrotator_udp` to enable |
| `PSTROTATOR_HOST` | `192.168.1.43` | IP of machine running PstRotatorAz |
| `PSTROTATOR_UDP_PORT` | `12000` | PstRotatorAz UDP command port |
| `ROTATOR_STALE_MS` | `5000` | Reading staleness timeout |
| `ROTATOR_POLL_MS` | `1000` | Background poll interval |

## Usage

When configured, the dashboard shows a rotator bearing indicator. Clicking a DX spot or the map can automatically send a turn command to point your antenna at the target.

## API

| Endpoint | Method | Description |
|---|---|---|
| `/api/rotator/status` | GET | Current azimuth, live status, last error |
| `/api/rotator/turn` | POST | Turn to target azimuth (`{ "azimuth": 180 }`) |
| `/api/rotator/stop` | POST | Stop rotation |

## Notes

- The provider defaults to `none` so cloud/hosted instances don't try to reach a LAN rotator
- PstRotatorAz replies to UDP port+1 at the sender's IP
- The server polls in the background rather than on each HTTP request
