The same setup as [Docker Compose](Docker-Compose), with plain
`docker run`. Make `secrets/`, `data/` and `livekit.yaml` as in steps 1
and 2 there, then, from that directory:

```sh
docker network create screenshare

docker run -d --name livekit --network screenshare --restart unless-stopped \
  -v "$PWD/livekit.yaml:/etc/livekit.yaml:ro" \
  -p 7881:7881/tcp -p 7882:7882/udp \
  livekit/livekit-server:v1.14.0 --config /etc/livekit.yaml

docker run -d --name screenshare --network screenshare --restart unless-stopped \
  --read-only --cap-drop ALL --security-opt no-new-privileges:true \
  -e SCREENSHARE_LIVEKIT_URL=http://livekit:7880 \
  -e SCREENSHARE_LIVEKIT_API_KEY=screenshare \
  -e SCREENSHARE_LIVEKIT_API_SECRET_FILE=/run/secrets/livekit_api_secret \
  -e SCREENSHARE_ADMIN_PASSWORD_FILE=/run/secrets/admin_password \
  -e SCREENSHARE_PUBLIC_URL=https://screenshare.example.com \
  -v "$PWD/secrets:/run/secrets:ro" \
  -v "$PWD/data:/data" \
  -p 8080:8080 -p 127.0.0.1:8081:8081 \
  ghcr.io/n4ga-net/screenshare:0.9.0
```

Check it:

```sh
docker logs screenshare              # "screenshare started"
curl http://localhost:8080/healthz   # ok
```

The admin page is on <http://localhost:8081> (or through
`ssh -L 8081:localhost:8081 you@host`).

## Upgrading

```sh
docker pull ghcr.io/n4ga-net/screenshare:NEW_VERSION
docker rm -f screenshare
# then the same docker run as above, with the new tag
```

## Removing it

```sh
docker rm -f screenshare livekit && docker network rm screenshare
```
