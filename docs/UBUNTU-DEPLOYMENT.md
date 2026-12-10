# Ubuntu deployment

The migrated project lives at `/home/ubuntu/anistream` on `ubuntu@100.109.92.86`
(Ubuntu 24.04). The API and web build run as the `ubuntu` user through the system
service `anistream.service`.

## Runtime

- Node.js 24.22.1 and npm 11.19.1, installed under `/opt/node-v24.22.1-linux-x64`
  with `node`, `npm` and `npx` linked into `/usr/local/bin`.
- The Node archive was verified against the official release SHA-256 checksum.
- System packages: `ca-certificates`, `curl`, `xz-utils`, `ffmpeg`, `rsync`, `git`.
- Both root and mobile dependencies are installed from their lockfiles.
- `.env.local` contains the existing API credentials, has mode `600`, and belongs
  to `ubuntu`. Never commit this file. Cached artwork, thumbnails and APKs are
  preserved under `server/.cache`.

## Service

The unit source is [deploy/anistream.service](../deploy/anistream.service).
It binds the application to `127.0.0.1:5178`, restarts failed processes, and is
enabled at boot. Its writable application directory is `server/.cache`; logs go
to the system journal.

```bash
cd /home/ubuntu/anistream
mkdir -p server/.cache
sudo install -m 644 deploy/anistream.service /etc/systemd/system/anistream.service
sudo systemctl daemon-reload
sudo systemctl enable --now anistream
sudo systemctl status anistream
journalctl -u anistream -n 100 --no-pager
```

Use `sudo systemctl restart anistream` after deploying changes. Do not use
`start.sh` alongside the service.

For subsequent deployments, fetch the merged branch, run `npm ci` and
`npm run build`, then restart the service. Run `npm ci` in `mobile/` when working
on the mobile client. Android SDK and EAS build credentials are separate from
the server runtime; production APK builds still use GitHub Actions.

## Access

The direct Ubuntu HTTPS entry is:

`https://vm-28-102-ubuntu.tail1ec650.ts.net:10000`

It is currently restricted to the Tailscale network. The persisted mapping was
created with:

```bash
sudo tailscale serve --bg --https=10000 http://127.0.0.1:5178
```

Port 8443 on the destination already serves another application and is unchanged.

### Legacy public endpoint

The user approved keeping `https://waf-server.tail1ec650.ts.net:8443` and public
API access for existing APKs. API processing and caches remain on Ubuntu:

```text
Public HTTPS :8443 (Funnel on waf-server)
  → 127.0.0.1:5178 (anistream-gateway.socket)
  → 100.109.92.86:5178 over Tailscale
  → anistream-tailnet.socket on Ubuntu
  → 127.0.0.1:5178 (anistream.service)
```

The TCP relays preserve headers, origins, queries and Range requests. Funnel's
request marker reaches the API, which enforces the existing key and rate limit.
Keys remain in `.env.local`; the relay units contain no credentials. Public
access serves API routes only. No APK update is required for this routing change.

On Ubuntu:

```bash
sudo install -m 644 deploy/anistream-tailnet.socket deploy/anistream-tailnet.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now anistream-tailnet.socket
```

On waf-server:

```bash
sudo install -m 644 deploy/anistream-gateway.socket deploy/anistream-gateway.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now anistream-gateway.socket
sudo tailscale funnel --bg --yes --https=8443 http://127.0.0.1:5178
```

Both sockets and `tailscaled` are enabled at boot. The existing private `:5175`
entry on waf-server also uses the localhost relay automatically. Other mappings
are unchanged. Both machines must stay online for the legacy address to work.
The original source copy is retained for rollback; do not start its API on port
5178 while the gateway socket is active.

To stop public exposure, run `sudo tailscale funnel --https=8443 off` on waf-server.
Its previous Serve config is saved for reference at
`/var/backups/anistream/serve-before-legacy-gateway.json`. Do not reset all Serve
mappings: other applications share the host.

## Verification

The destination passed the web build, all 55 server tests, mobile typecheck and
lint. The HTTPS home endpoint returned 200 with 16 latest entries, 14 ongoing
entries and three movie rows. The service recovered from a deliberately killed
main process and returned HTTP 200 again. Both AniStream and Tailscale are
enabled at boot. A host reboot was not performed because it also runs other
applications. Live playback from the new host needs a separate check; signed
stream URLs may depend on the resolving server's IP.

The legacy endpoint was verified through public DNS: missing, incorrect and mixed
keys returned 401; `/` returned 404; keyed home and cover requests returned 200.
Cover URLs retained the old HTTPS origin and caller's key. An APK Range request
returned 206 and exactly 1024 bytes. Both relay services and sockets were active,
with the socket units enabled at boot. No host reboot was performed.
