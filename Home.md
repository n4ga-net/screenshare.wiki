Examples for running [screenshare](https://github.com/n4ga-net/screenshare)
with Docker. The [README](https://github.com/n4ga-net/screenshare#readme) is
the reference for every setting and for the security model; these pages
show how the pieces fit together.

screenshare is a hobby project, provided as is with no guarantee of
maintenance or support.

## What you need

- A host with Docker (and Docker Compose for the Compose example).
- A [LiveKit](https://livekit.io) server. The examples run one next to the
  app.
- HTTPS in front of the public port for anything beyond a test on your own
  machine: browsers only allow screen sharing on secure pages, and the
  admin sign-in cookie is `Secure`. `http://localhost` counts as secure,
  so a local test works without it.
- For viewers outside your network: LiveKit's media ports (7881/tcp and
  7882/udp in these examples) open to them.

## Pages

- [Docker Compose](Docker-Compose): the app and LiveKit in one file.
- [Docker run](Docker-run): the same with plain `docker run`.
- [HTTPS with Caddy](HTTPS-with-Caddy): adds a reverse proxy with automatic
  certificates to the Compose example.
- [Troubleshooting](Troubleshooting)

## How the parts connect

```
browser ──HTTPS──> reverse proxy ──> screenshare :8080  (join page, /api/join, /rtc)
                                          │
                                          └──> LiveKit :7880  (room API and signalling, internal only)
browser ──WebRTC media──────────────────────> LiveKit :7881/tcp, :7882/udp
admin   ──(SSH tunnel or LAN)─────────> screenshare :8081  (never public)
```

The screens themselves go straight between the browsers and LiveKit, not
through the app or the proxy.
