# AGENTS.md

Instructions for Cursor Cloud Agents working in this repository.

## Overview

This repo hosts the **Hometown Serenity** marketing site for Ashley Romero, CMH, CAHA. It is a static **Astro 5** site with a homepage and free Library route, styled with **Tailwind CSS 3** and the Framer Brandora design language (Inter font, card shadows, scroll-reveal).

**Deploy target:** Vercel (not Netlify). See `README.md` for domain setup.

## Quick start

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # output → dist/
npm run preview
```

Requires **Node >= 22.12.0**.

## Key commands

| Action | Command |
|--------|---------|
| Install deps | `npm install` |
| Dev server | `npm run dev` |
| Production build | `npm run build` |
| Preview build | `npm run preview` |

Build verified: `npm run build` completes successfully.

## Project layout

```
src/
  content/site.ts       # Homepage copy, links, images, contact, footer cards
  content/media.ts      # Free Library catalog
  layouts/BaseLayout.astro # Document shell, meta, favicon, fonts
  layouts/SiteLayout.astro # Nav, footer, background, reveal/motion wrappers
  components/           # Nav, Hero, Credentials, Services, Mission, Reflection,
                        # About, CTABand, FAQ, Footer, Archive, shared UI
  pages/index.astro     # Homepage route
  pages/library.astro   # Free Library route
  styles/global.css     # Framer design tokens + scroll-reveal utilities
public/
  images/               # Local site images referenced by site.ts/BaseLayout
  media/                # Library audio/video/thumbnail uploads
  favicon.ico, favicon.png, favicon.svg
.cursor/agents/         # Project-scoped custom agents
```

## Content changes

1. Edit **`src/content/site.ts`** for homepage copy, nav links, CTA text, contact info, footer cards, credentials, and site image paths.
2. Edit **`src/content/media.ts`** for Library page copy and `archive.items`; matching binaries belong under `public/media/`.
3. Do not hardcode booking/social/support URLs in components — import them from `site.ts`.
4. Keep durable user-facing copy in content files when practical. Short structural labels may remain in components (for example FAQ section heading).
5. Run `npm run build` after substantive changes.

### Content model notes

- Navigation includes both homepage anchors (`/#services`, `/#approach`, `/#about`, `/#contact`) and the `/library` route.
- `site.contact.bookingUrl` is the Google Calendar booking CTA until Calendly is provided.
- `site.contact.supportFormUrl` powers the current Privacy Policy and Terms & Support footer links.
- `site.footer.linkCards` render preview cards in `Footer.astro`; their `preview.image` paths must exist under `public/images/`.
- `site.brand.credentials`, `site.footer.education`, and `site.footer.domains` appear in the footer.

## Section map

| Section | Component | Anchor |
|---------|-----------|--------|
| Nav | `Nav.astro` | — |
| Hero | `Hero.astro` | — |
| Credentials | `Credentials.astro` | — |
| Services | `Services.astro` | `#services` |
| Approach | `Mission.astro` | `#approach` |
| Reflection | `Reflection.astro` | — |
| About | `About.astro` | `#about` |
| Booking CTA | `CTABand.astro` | — |
| FAQ | `FAQ.astro` | `#faq` |
| Contact/Footer | `Footer.astro` | `#contact` |
| Free Library | `Archive.astro` via `src/pages/library.astro` | `/library` |

`Showcase.astro` is currently an optional/orphaned image section and is not wired into `src/pages/index.astro`.

## Target branch

**All PRs MUST target `main`.**

## Conventions

- Static Astro output only — no backend or database.
- Tailwind 3 via `@astrojs/tailwind` — extend tokens in `tailwind.config.mjs` and `global.css`.
- Pages should use `SiteLayout.astro`; use `transparentNav` only when the nav overlays the hero at the top of a page.
- Mobile nav intentionally shows the brand and booking CTA only; full nav links appear at `md` and above.
- Public image paths are root-relative (`/images/...`, `/media/...`) and must map to files in `public/`.
- Media catalog entries can be drafted before final files arrive, but broken `src` paths will break stream/download behavior.
- Preserve the calm, premium wellness voice; do not add clinical/medical claims beyond existing copy.
- Booking uses Google Calendar (`site.contact.bookingUrl`) until Calendly is provided.
- The only configured verification script is `npm run build`; there is no lint/typecheck script in `package.json`.
- Do not commit secrets.

## Handoff — remaining work

Another agent built the initial site (PR #1). Useful next tasks:

1. **Deploy to Vercel** and attach `hometownserenity.com` (DNS steps in README).
2. **Finalize OG/social previews** — `BaseLayout.astro` reuses `/images/hero-forest.jpg` for `og:image`; consider a dedicated `public/og-image.*`, add `twitter:image`, and decide whether per-page canonical URLs are needed.
3. **Review optional imagery/components** — local images are tracked in `public/images/`; either re-enable `Showcase.astro` on the homepage or remove it if it stays unused.
4. **Retire Framer placeholder** — stop linking `snow-rules-755686.framer.app` once Vercel is live.
5. **Legal/support surface** — footer Privacy Policy and Terms & Support currently point to `site.contact.supportFormUrl`; add native `src/pages/privacy.astro` or terms pages only if required before launch.
6. **Library media files** — `src/content/media.ts` lists sample Library items; upload matching MP3/MP4/thumbnail files under `public/media/` before promoting the page.

## Custom agents

Project-scoped agents live in `.cursor/agents/`. Invoke with `@` mentions in Cursor:

| Agent | Use for |
|-------|---------|
| `@website-builder` | Sections, copy in `site.ts`, styling, build fixes, imagery |
| `@launch-coordinator` | Vercel deploy, domain DNS, OG meta, privacy page, go-live |

Split work by concern: site changes → `@website-builder`; production launch → `@launch-coordinator`.
