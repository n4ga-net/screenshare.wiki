The app and LiveKit in one Compose project. Tested with screenshare 0.7.0
and LiveKit 1.14.0.

## 1. Make the files

```sh
mkdir -p screenshare/secrets screenshare/data && cd screenshare

# The LiveKit API secret (LiveKit wants at least 32 characters).
openssl rand -hex 32 > secrets/livekit_api_secret
# The admin password (at least 16 characters).
openssl rand -hex 16 > secrets/admin_password
```

The image runs as UID 65532 with no shell, so that user has to be able
to read the secrets and write the data directory:

```sh
sudo chown -R 65532:65532 secrets data
sudo chmod 700 data
sudo chmod 500 secrets
sudo chmod 400 secrets/*
```

Read the admin password with `sudo cat secrets/admin_password`.

## 2. `livekit.yaml`

```yaml
port: 7880
rtc:
  tcp_port: 7881
  udp_port: 7882
  # The address viewers reach LiveKit's media ports on. Use the host's LAN
  # IP for a LAN-only setup, or its public IP. Or remove node_ip and set
  # use_external_ip: true to have LiveKit find its public IP itself.
  node_ip: 192.0.2.10
  use_external_ip: false
room:
  # Required: otherwise an old token could bring an ended room back.
  auto_create: false
keys:
  # API key: secret. Paste the contents of secrets/livekit_api_secret.
  screenshare: PASTE_THE_LIVEKIT_API_SECRET_HERE
```

It holds the secret, so keep it private: `chmod 600 livekit.yaml` (the
LiveKit container runs as root and can still read it).

## 3. `compose.yaml`

```yaml
services:
  screenshare:
    image: ghcr.io/n4ga-net/screenshare:0.7.0
    restart: unless-stopped
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
    environment:
      SCREENSHARE_LIVEKIT_URL: http://livekit:7880
      SCREENSHARE_LIVEKIT_API_KEY: screenshare
      SCREENSHARE_LIVEKIT_API_SECRET_FILE: /run/secrets/livekit_api_secret
      SCREENSHARE_ADMIN_PASSWORD_FILE: /run/secrets/admin_password
      # Where people open the join page. The admin page builds links and
      # QR codes from it.
      SCREENSHARE_PUBLIC_URL: https://screenshare.example.com
      SCREENSHARE_SITE_NAME: ScreenShare
      TZ: Europe/Amsterdam
    secrets: [livekit_api_secret, admin_password]
    volumes:
      - ./data:/data
    ports:
      - "8080:8080"             # public: join page, /api/join, /rtc
      - "127.0.0.1:8081:8081"   # admin: only on this host
    depends_on: [livekit]

  livekit:
    image: livekit/livekit-server:v1.14.0
    restart: unless-stopped
    command: --config /etc/livekit.yaml
    volumes:
      - ./livekit.yaml:/etc/livekit.yaml:ro
    ports:
      - "7881:7881/tcp"         # media over TCP (fallback)
      - "7882:7882/udp"         # media over UDP
    # 7880 (room API and signalling) stays on the Compose network: the app
    # forwards /rtc to it, and nothing else should reach it.

secrets:
  livekit_api_secret:
    file: ./secrets/livekit_api_secret
  admin_password:
    file: ./secrets/admin_password
```

## 4. Start it

```sh
docker compose up -d
docker compose logs -f screenshare   # look for "screenshare started"
curl http://localhost:8080/healthz   # ok
```

## 5. Use it

- **Admin:** <http://localhost:8081> on the host, user `admin`. From
  another machine, tunnel it instead of publishing it:
  `ssh -L 8081:localhost:8081 you@host`, then open
  <http://localhost:8081> on your own machine.
- **Join page:** port 8080. Put HTTPS in front of it before giving links
  to anyone: see [HTTPS with Caddy](HTTPS-with-Caddy).
- Open the firewall for 7881/tcp and 7882/udp to everyone who will view.
  Don't open 7880 or 8081.

## Optional

**Branding:** put `logo.png`, `favicon.png`, `apple-touch-icon.png` and/or
`theme.css` in `./branding` and add to the `screenshare` service:

```yaml
    environment:
      SCREENSHARE_BRANDING_DIR: /branding
    volumes:
      - ./branding:/branding:ro
```

**Behind Cloudflare:** set `SCREENSHARE_CLOUDFLARE_IPS` to
[Cloudflare's ranges](https://www.cloudflare.com/ips/) and
`SCREENSHARE_TRUSTED_PROXIES` to your proxy. The join page and `/rtc`
work through Cloudflare's proxy; the media doesn't, so `node_ip` must be
the host's real address.

## Upgrading

Change the image tag, then:

```sh
docker compose pull && docker compose up -d
```

Open sessions survive (they're in `data/state.json`); admins have to sign in
again. Back up `data/` and `secrets/` if you want to keep the history and
keys.
