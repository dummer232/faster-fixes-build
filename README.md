# Faster Fixes build

Builds the official `manucoffin/faster-fixes` repository at the commit pinned in
`.github/workflows/build.yml`. This repository contains only the workflow and this
README; no upstream application source is copied here.

Run **Actions → Build Faster Fixes → Run workflow**. The Ubuntu runner builds the
official Dockerfile for `linux/amd64`, with provenance disabled and these build args:

- `BASE_URL=https://feedback.novavpnconnect.com`
- `NEXT_PUBLIC_FF_API_ORIGIN=https://feedback.novavpnconnect.com`

It publishes `ghcr.io/dummer232/faster-fixes:latest` and a tag containing the checked
out **upstream** SHA, not this repository's workflow commit SHA.
The image is built only in GitHub Actions, never on the Mac or VDS.

After the first successful push, the owner must set the GHCR package visibility to
**Public**. A public repository does not automatically make its package public.
Once the package is public, the VDS needs no GHCR login or PAT.

## Update

1. Change checkout `ref` in `.github/workflows/build.yml` to the reviewed upstream commit.
2. Commit, then **Run workflow** and wait for success.
3. Back up the database and `data/storage` together using the server deployment README.
4. On the VDS:

   ```bash
   cd /opt/faster-fixes
   docker compose pull
   docker compose up -d --no-build
   curl -sSI http://127.0.0.1:3300
   ```

Prisma migrations run automatically before Next.js starts. An older image may not
work after new migrations; rollback can require restoring the matching database
and storage backup.

Only the app joins the Caddy network. Keep localhost port bindings, memory limits,
and database/storage bind mounts in the server compose. Do not modify or restart
VPN services. Caddy changes require separate owner approval, a timestamped backup,
validation, and reload.
