# AGENTS.md

Instructions for Cursor Cloud Agents working in this repository.

## Overview

This repo hosts the **Hometown Serenity** marketing site for Ashley Romero, CMH, CAHA. It is a static **Astro 5** site with a home page (`/`) and free library route (`/library`), styled with **Tailwind CSS 3** and the Framer Brandora design language (Inter font, card shadows, scroll-reveal).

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
  content/site.ts       # Core copy, links, contact, CTAs, and site images
  content/media.ts      # Free library catalog and media paths
  layouts/BaseLayout.astro
  layouts/SiteLayout.astro
  components/           # Nav, Hero, Credentials, Services, Archive, Mission,
                        # Reflection, About, CTABand, FAQ, Footer, motion helpers
  pages/index.astro     # Home page sections
  pages/library.astro   # Free video/audio library route
  styles/global.css     # Framer design tokens + scroll-reveal utilities
public/
  images/               # Site images referenced as /images/*
  media/                # Library video/audio files and thumbnails
  favicon.ico, favicon.png, favicon.svg
.cursor/agents/         # Project-scoped custom agents
```

## Content changes

1. Edit **`src/content/site.ts`** for core visible copy, links, contact details, CTAs, FAQ entries, navigation, footer cards, and site image paths.
2. Edit **`src/content/media.ts`** for the `/library` catalog. Put referenced files under `public/media/`.
3. Put site images under **`public/images/`** and reference them as `/images/<file-name>`.
4. Do not hardcode booking, social, image, or media URLs in components. Import from `site.ts` or `media.ts`.
5. Run `npm run build` after substantive changes.

## Section map

| Section | Component | Anchor |
|---------|-----------|--------|
| Nav | `Nav.astro` | — |
| Hero | `Hero.astro` | — |
| Credentials | `Credentials.astro` | — |
| Services | `Services.astro` | `#services` |
| Library | `Archive.astro` | `/library` |
| Approach | `Mission.astro` | `#approach` |
| Reflection | `Reflection.astro` | — |
| About | `About.astro` | `#about` |
| Booking CTA | `CTABand.astro` | — |
| FAQ | `FAQ.astro` | `#faq` |
| Footer / Contact | `Footer.astro` | `#contact` |

## Target branch

**All PRs MUST target `main`.**

## Conventions

- Static Astro output only — no backend or database.
- Tailwind 3 via `@astrojs/tailwind` — extend tokens in `tailwind.config.mjs` and `global.css`.
- Preserve the calm, premium wellness voice; do not add clinical/medical claims beyond existing copy.
- Booking uses Google Calendar (`site.contact.bookingUrl`) until Calendly is provided.
- Do not commit secrets.

## Handoff — remaining work

Useful next tasks:

1. **Deploy to Vercel** and attach `hometownserenity.com` (DNS steps in README).
2. **Ingest launch assets** — add every `/images/*` file referenced by `src/content/site.ts` and every `/media/*` file referenced by `src/content/media.ts`; see `public/images/README.md` and `public/media/README.md`.
3. **Verify social previews** — `BaseLayout.astro` includes `og:image` for `/images/hero-forest.jpg`; add `twitter:image` if Twitter/X card previews need the same explicit image.
4. **Retire Framer placeholder references outside the repo** — source code no longer links to `snow-rules-755686.framer.app`, but social bios or older collateral may still need updating after Vercel cutover.
5. **Privacy strategy** — footer privacy and terms links currently point to `site.contact.supportFormUrl` (Google Form). Add `src/pages/privacy.astro` only if a hosted privacy page is required before launch.

## Custom agents

Project-scoped agents live in `.cursor/agents/`. Invoke with `@` mentions in Cursor:

| Agent | Use for |
|-------|---------|
| `@website-builder` | Sections, copy in `site.ts`, styling, build fixes, imagery |
| `@launch-coordinator` | Vercel deploy, domain DNS, OG meta, privacy page, go-live |

Split work by concern: site changes → `@website-builder`; production launch → `@launch-coordinator`.
