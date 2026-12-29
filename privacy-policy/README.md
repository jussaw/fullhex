# FullHex — Privacy Policy site

A tiny Next.js app that serves the privacy policy for the **FullHex** Chrome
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

The live site runs that image. The `web/docker-compose.yml` here is for **local** builds only.
