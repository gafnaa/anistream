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

The new HTTPS entry is:

`https://vm-28-102-ubuntu.tail1ec650.ts.net:10000`

It is currently restricted to the Tailscale network. The persisted mapping was
created with:

```bash
sudo tailscale serve --bg --https=10000 http://127.0.0.1:5178
```

Port 8443 on the destination already serves another application and is unchanged.
The previous server copy remains available for rollback. Installed Android APKs
still use their compiled API URL; moving the backend does not change that URL.
Keeping the original endpoint requires a compatibility proxy; switching to the
new endpoint requires a new APK build. Public internet access requires a separate
decision before enabling Funnel.

## Verification

The destination passed the web build, all 55 server tests, mobile typecheck and
lint. The HTTPS home endpoint returned 200 with 16 latest entries, 14 ongoing
entries and three movie rows. The service recovered from a deliberately killed
main process and returned HTTP 200 again. Both AniStream and Tailscale are
enabled at boot. A host reboot was not performed because it also runs other
applications. Live playback from the new host needs a separate check; signed
stream URLs may depend on the resolving server's IP.
