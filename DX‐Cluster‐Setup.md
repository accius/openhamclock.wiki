# DX Cluster Setup

OpenHamClock supports multiple DX cluster sources. Choose the one that works best for your deployment.

## Sources

| Source | How It Works | Best For |
|---|---|---|
| **DX Spider Proxy** | Our dedicated proxy service | Cloud/Railway, reliable default |
| **HamQTH** | HTTP CSV feed | Works everywhere, no telnet needed |
| **DX Spider Direct** | Telnet to public DX Spider nodes | Local/Pi with direct internet |
| **Custom Telnet** | Your own cluster server | Specific cluster preference |
| **Auto** | Tries Proxy → HamQTH → Direct | Automatic fallback |

## Changing the Source

**In the browser:** Settings → Station tab → DX Cluster Source dropdown.

**In `.env`:** Set `DX_CLUSTER_SOURCE` (but the UI setting takes priority over `.env` when set to custom).

## Custom Telnet Server

For connecting to a specific cluster like W3LPL, NC7J, or your club's node:

1. In Settings → Station, set **DX Cluster Source** to **Custom Telnet Server**
2. Enter the **Host** and **Port** for your cluster
3. Make sure your **Callsign** is set in Settings → Station (clusters require a login)

### Important: DX Spider vs AR-Cluster

Not all clusters run the same software. The two most common are:

| Software | Command Style | Initial Spots | Live Stream |
|---|---|---|---|
| **DX Spider** | `sh/dx 25` | Yes (batch) | Yes (after `set/dx`) |
| **AR-Cluster** | Different syntax | No batch command | Auto-pushes on login |

OpenHamClock sends `sh/dx 25` after login to get an initial batch of spots. This works on DX Spider nodes but is silently ignored by AR-Cluster nodes. **This is fine** — AR-Cluster automatically pushes all spots to connected clients after login, so you'll see live spots flowing within seconds even though the initial batch command was ignored.

### Common Custom Servers

| Server | Host | Port | Software |
|---|---|---|---|
| W3LPL | `dxc.w3lpl.net` | 7373 or 7000 | AR-Cluster |
| NC7J | `dxc.nc7j.com` | 7373 | DX Spider |
| AI9T | `dxc.ai9t.com` | 7373 | DX Spider |
| W6CUA | `dxc.w6cua.org` | 7300 | DX Spider |
| G6NHU | `dxspider.co.uk` | 7300 | DX Spider |

### Verifying Your Connection

Check the server logs to confirm the custom connection:

```bash
# If running as a systemd service
journalctl -u openhamclock --no-pager -n 50 | grep "DX Cluster"

# If running in a terminal
# Look for: [DX Cluster] DX Spider: connected to dxc.w3lpl.net:7373 as YOURCALL
```

If you see it connecting to `dxspider.co.uk:7300` instead of your custom server, the Source dropdown isn't set to "Custom Telnet Server."

## Callsign Login

OpenHamClock logs into clusters using your callsign with SSID `-56`. The login callsign is determined in this order:

1. `DX_CLUSTER_CALLSIGN` from `.env` (if set)
2. `CALLSIGN` from `.env` + `-56` suffix
3. `GUEST` (some clusters reject this)

> **Tip:** Don't include the `-56` suffix in `DX_CLUSTER_CALLSIGN` — just your bare callsign. OpenHamClock adds the SSID automatically when needed.

## DX Spider Proxy

The DX Spider Proxy is a separate microservice that maintains a persistent telnet connection and serves spots over HTTP. It's the default source and works from anywhere including Railway.

The proxy handles connection sharing (one telnet session serves all users), persistence (spots available immediately), and protocol translation (telnet → HTTP/JSON).

## Firewall Notes

Custom telnet connections require outbound TCP on the cluster's port (typically 7300 or 7373). This works from home networks and Raspberry Pi but may be blocked on:

- Railway / cloud platforms (use Proxy or HamQTH instead)
- Corporate networks with restrictive firewalls
- Some VPNs that only allow HTTP/HTTPS
