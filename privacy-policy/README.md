# FullHex — Privacy Policy site

A tiny self-hosted Next.js app that serves the privacy policy for the **FullHex** Chrome
extension. It exists because the Chrome Web Store requires a publicly reachable Privacy Policy
URL before the extension can be published.

It is a single static page (one route at `/`). No database, no API routes, no analytics, no
client-side JS beyond what Next.js ships by default.

Public URL: **https://fullhex.jussaw.com** — this is the string to paste into the Chrome Web
Store Developer Dashboard's "Privacy Policy URL" field.

## Project structure

```
privacy-policy/
└── web/      # the Next.js application
```

## Run locally

```bash
cd web
pnpm install
pnpm dev          # http://localhost:3000
```

Other scripts: `pnpm build` / `pnpm start` (production), `pnpm lint`, `pnpm format`.

## Deploy

Every push to `main` that touches `privacy-policy/` publishes a multi-arch
(`linux/amd64` + `linux/arm64`) image to
[`ghcr.io/jussaw/fullhex-privacy`](https://github.com/jussaw/fullhex/pkgs/container/fullhex-privacy)
— see `.github/workflows/privacy.yml`. It is a public package, so no login is needed to pull it:

```bash
docker run -p 3000:3000 ghcr.io/jussaw/fullhex-privacy:latest
```

The live site runs that image on a Raspberry Pi as part of the `sites` stack
(`portainer-compose/pi4/sites`), deployed by
[jussaw-server](https://github.com/jussaw/jussaw-server) — it is not built on the server, and
this folder holds no deploy script. The container binds host port **23414**; the reverse proxy
for `fullhex.jussaw.com` points at `127.0.0.1:23414`. The `web/docker-compose.yml` here is for
**local** builds only.
