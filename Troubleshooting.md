## The app exits at start

It names what's wrong in its log (`docker compose logs screenshare`):

- **`reading the admin password: open /run/secrets/admin_password:
  permission denied`** (or the same for the LiveKit secret): the files aren't readable by UID 65532. See the `chown` step in
  [Docker Compose](Docker-Compose#1-make-the-files).
- **`must be at least 16 characters`** / **`32 characters`**: the admin
  password or LiveKit secret is too short.
- **`SCREENSHARE_PUBLIC_URL must be like https://...`**: give just the
  scheme and host, with no path.
- A write error on `/data`: the data directory isn't writable by 65532.

## The admin sign-in keeps returning to the form

The cookie is `Secure`, so the browser only keeps it over HTTPS or on
`localhost`. Open the admin port as `http://localhost:8081` (through an SSH
tunnel from elsewhere), not as `http://<ip>:8081`.

## "Share screen" is missing or does nothing

Browsers only allow screen sharing on secure pages: use HTTPS (or
`http://localhost` for a local test). Phones generally can't share a
screen, but can watch.

## People join but see a black screen or keep reconnecting

The browser reached the app, but not LiveKit's media ports:

- `node_ip` in `livekit.yaml` must be an address the viewers can reach
  (the public IP for people outside your network).
- 7881/tcp and 7882/udp must be open to them, including in any cloud
  firewall.
- Cloudflare's proxy doesn't carry the media: the media goes straight to
  `node_ip`.

`docker compose logs livekit` shows each participant's connection.

## "That code or link doesn't work"

The session has ended, or the link was cut short. Encrypted sessions need
the whole link, including the part after the `.`; the code alone is
refused.

## Joining fails, and LiveKit's log shows 401 errors

`SCREENSHARE_LIVEKIT_API_KEY` and the secret file don't match the `keys:`
entry in `livekit.yaml`.
