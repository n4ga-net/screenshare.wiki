[Caddy](https://caddyserver.com) gets a certificate for you and forwards
WebSockets (which `/rtc` needs) without extra settings. This adds it to the
[Docker Compose](Docker-Compose) example. You need a DNS name pointing at
the host, with ports 80 and 443 open.

## `Caddyfile`

```
screenshare.example.com {
	reverse_proxy screenshare:8080
}
```

## `compose.caddy.yaml`

An override next to `compose.yaml`. It stops publishing port 8080, so the
join page is only reachable through Caddy, and gives Caddy a fixed address
so the app can trust its `X-Forwarded-For` and only its.

```yaml
services:
  screenshare:
    environment:
      SCREENSHARE_TRUSTED_PROXIES: 172.30.0.10
    ports: !override
      - "127.0.0.1:8081:8081"

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
    networks:
      default:
        ipv4_address: 172.30.0.10

networks:
  default:
    ipam:
      config: [{subnet: 172.30.0.0/24}]

volumes:
  caddy_data:
```

`!override` needs Docker Compose 2.24 or later. Pick another subnet if 172.30.0.0/24 is used on your network.

```sh
docker compose -f compose.yaml -f compose.caddy.yaml up -d
curl https://screenshare.example.com/healthz   # ok
```

Set `SCREENSHARE_PUBLIC_URL` to the same name, so the links and QR codes
point at it.

## Why trust only Caddy's address

The app uses the client's address to limit wrong codes per client. It
believes `X-Forwarded-For` only from `SCREENSHARE_TRUSTED_PROXIES`.
Trusting a whole Docker subnet would include the network's gateway, which
other traffic can arrive from, and anyone able to reach the app that way
could pick their own address and get around the limit.

## Another proxy

Any reverse proxy works if it:

- forwards `GET /rtc` and `/rtc/...` as WebSocket upgrades;
- sets `X-Forwarded-For`, and is the only address listed in
  `SCREENSHARE_TRUSTED_PROXIES`;
- doesn't cache `/api/join`.

Keep the admin port (8081) off it.
