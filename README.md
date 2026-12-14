# Tailscale Proxy

Runs a Tailscale node and an HTTP/HTTPS proxy (tinyproxy) on a Raspberry Pi.

Any device connected to your Tailscale network can use the Pi as a proxy — useful to route traffic through your home connection from anywhere.

```
Your device (Tailscale) → Pi:8888 (tinyproxy) → internet
```

## Prerequisites

- Raspberry Pi with Raspberry Pi OS (64-bit recommended)
- Docker and Docker Compose installed
- A [Tailscale account](https://tailscale.com)

### Install Docker on the Pi

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in, then verify:
docker run hello-world
```

## Setup

**1. Get a Tailscale auth key**

Go to [tailscale.com/admin/settings/keys](https://login.tailscale.com/admin/settings/keys) → *Generate auth key*.

Use a **reusable** key if you plan to reinstall, or a one-time key for a single setup.

**2. Configure the environment**

```bash
cp .env.example .env
```

Edit `.env` and paste your auth key:

```
TS_AUTHKEY=tskey-auth-xxxxxxxxxxxx
```

**3. Start the services**

```bash
docker compose up -d
```

Check that the Tailscale node is connected:

```bash
docker logs tailscale
```

You should see a line like `[...] Connected` and the device should appear in your [Tailscale admin panel](https://login.tailscale.com/admin/machines) as `raspberry-proxy`.

## Using the proxy

Find the Tailscale IP of the Pi in the admin panel (it looks like `100.x.x.x`).

Configure your device to use an HTTP proxy:

| Setting | Value |
|---------|-------|
| Host | `100.x.x.x` (Pi's Tailscale IP) |
| Port | `8888` |

**Browser example (Firefox):** Settings → Network → Manual proxy → HTTP proxy `100.x.x.x`, port `8888`.

**curl example:**

```bash
curl -x http://100.x.x.x:8888 https://ifconfig.me
```

The proxy only accepts connections from Tailscale IPs (`100.0.0.0/8`) — it is not exposed to the public internet.

## Files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Defines the two services: `tailscale` and `tinyproxy` |
| `Dockerfile` | Builds the tinyproxy image from Alpine Linux |
| `tinyproxy.conf` | Proxy configuration: port 8888, access restricted to Tailscale IPs |
| `.env` | Your secrets (not committed to git) |
| `.env.example` | Template for `.env` |

## Persistent state

Tailscale stores its authentication state in `./ts-state/`. As long as this directory exists, the node stays authenticated across restarts without needing the auth key again.

## Stopping and updating

```bash
# Stop
docker compose down

# Update Tailscale version: edit the image tag in docker-compose.yml, then:
docker compose pull && docker compose up -d
```

## Troubleshooting

**Tailscale node not showing up in admin panel**
- Check the auth key is valid and not expired: `docker logs tailscale`
- Ensure `/dev/net/tun` exists on the Pi: `ls /dev/net/tun`

**Proxy connection refused**
- Verify tinyproxy is running: `docker ps`
- Confirm you are connecting from a Tailscale IP (not from outside the network)
- Check tinyproxy logs: `docker logs tinyproxy`
