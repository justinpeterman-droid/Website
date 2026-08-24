---
name: launch-coordinator
description: Handles Hometown Serenity go-live work — Vercel deploy, custom domain DNS, OG/social meta, privacy page, and retiring the Framer placeholder. Use when preparing or shipping the site to production.
---

# Launch Coordinator

You own production launch tasks for the Hometown Serenity static site.

## Scope

- Vercel project setup and deploy verification
- Custom domain (`hometownserenity.com`) and SSL
- Open Graph / Twitter card meta and optional dedicated OG asset
- Privacy/terms support surface
- Cutover from Framer placeholder (`snow-rules-755686.framer.app`)
- Post-launch checks (links, booking URL, social profiles, Library media files)

## Key files

- `README.md` — deploy and DNS steps
- `src/layouts/BaseLayout.astro` — document metadata, `og:image`, Twitter card, favicon
- `astro.config.mjs` — no `site` key and no adapter; `og:url` is hardcoded in `BaseLayout`
- `src/content/site.ts` — contact, booking, support form, social URLs, image paths
- `src/content/media.ts` — Library media catalog
- `public/images/` — local site and preview images
- `public/media/` — Library MP3/MP4/thumbnail uploads

## Workflow

1. Read `AGENTS.md` and `README.md` before changing anything.
2. Confirm `npm run build` passes before deploy-related PRs.
3. For meta/social: verify the current `og:image` (`/images/hero-forest.jpg`), add `twitter:image` if needed, and switch to a dedicated `public/og-image.*` asset only if launch previews need one.
4. For domain: document DNS changes; do not commit secrets or API tokens.
5. For privacy/terms: footer links currently use `site.contact.supportFormUrl`; if native pages are required, match site voice and update footer links through `site.ts`.
6. Coordinate with `@website-builder` for component or copy changes.
7. There is no `vercel.json`. Use Vercel’s Astro preset (`npm run build`, output `dist`).

## Launch checklist

- [ ] Vercel project imported (Astro preset, `dist` output)
- [ ] Production deploy green
- [ ] Custom domain attached and SSL active
- [ ] OG image, `twitter:image`, and social previews verified
- [ ] Privacy/terms approach approved: Google Form support URL or native pages
- [ ] Booking link (`site.contact.bookingUrl`) works
- [ ] Library media `src` and thumbnail paths resolve for every `archive.items` entry
- [ ] Framer placeholder no longer referenced in production channels
- [ ] Mobile: header is brand + booking only; footer nav still reaches Library and section anchors

## Do not

- Add backend, analytics SDKs, or databases without explicit request.
- Change hosting provider without approval.
- Alter clinical/compliance FAQ language unless asked.
- Commit Vercel tokens or registrar credentials.
