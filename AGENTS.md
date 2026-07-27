# AGENTS.md

Instructions for Cursor Cloud Agents working in this repository.

## Overview

This repo hosts the **Hometown Serenity** marketing site for Ashley Romero, CMH, CAHA. It is a static **Astro 5** site with a homepage (`/`) and free library route (`/library`), styled with **Tailwind CSS 3** and the Framer Brandora design language (Inter font, card shadows, scroll-reveal, soft motion).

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

Verification gate: `npm run build` (no lint/typecheck scripts in `package.json`).

## Project layout

```
src/
  content/site.ts          # Core copy, links, contact, CTAs, site image paths
  content/media.ts         # Free library catalog and /media/* paths
  layouts/BaseLayout.astro # Document shell, fonts, favicon, social meta
  layouts/SiteLayout.astro # Nav, footer, ambient bg, scroll-reveal, motion
  components/              # Page sections + shared UI (Archive, PreviewWindow, etc.)
  pages/index.astro        # Homepage
  pages/library.astro      # Free library
  styles/global.css        # Tokens, ambient background, reveal utilities
public/
  images/                  # Site images referenced as /images/*
  media/                   # Library audio/video/thumbnails (binaries not yet uploaded)
  favicon.ico, favicon.png, favicon.svg
.github/workflows/
  summary.yml              # AI summary comment on newly opened issues
.cursor/agents/            # Project-scoped custom agents
```

## Content changes

1. Edit **`src/content/site.ts`** for homepage copy, nav, contact, CTAs, FAQ, footer cards, and `/images/*` paths.
2. Edit **`src/content/media.ts`** for the `/library` catalog; put matching files under `public/media/`.
3. Put marketing images under **`public/images/`** and reference them as `/images/<file>`.
4. Do not hardcode booking, social, image, or media URLs in components — import from `site.ts` / `media.ts`.
5. When changing `site.contact.bookingUrl`, also update the booking card `href` inside `site.footer.linkCards` (it is currently a duplicated literal).
6. Run `npm run build` after substantive changes.

### Layout conventions

- Prefer `SiteLayout.astro` for pages. Pass `transparentNav` when the nav should overlay a full-bleed hero (homepage only today).
- Hero uses `hero.image.src` as a CSS background image (full-bleed), not an inset media card.
- Mobile nav shows brand + booking CTA only; full links appear at `md` and above.
- Motion helpers: `ScrollReveal` (`.reveal`), `MotionEffects` (`[data-tilt]`, reduced-motion aware), `AnimatedBackground` (global ambient layers).

## Section map

| Section | Component | Anchor / route |
|---------|-----------|----------------|
| Nav | `Nav.astro` | `#top` |
| Hero | `Hero.astro` | — |
| Credentials | `Credentials.astro` | — |
| Services | `Services.astro` | `#services` |
| Approach | `Mission.astro` | `#approach` |
| Reflection | `Reflection.astro` | — |
| About | `About.astro` | `#about` |
| Booking CTA | `CTABand.astro` | — |
| FAQ | `FAQ.astro` | `#faq` |
| Contact / Footer | `Footer.astro` | `#contact` |
| Free Library | `Archive.astro` via `library.astro` | `/library` |

`Showcase.astro` is not imported by either page. Re-enable it on the homepage or delete it if unused permanently.

## Target branch

**All PRs MUST target `main`.**

## Conventions

- Static Astro output only — no backend or database.
- Tailwind 3 via `@astrojs/tailwind` — extend tokens in `tailwind.config.mjs` and `global.css`.
- Preserve the calm, premium wellness voice; do not add clinical/medical claims beyond existing copy.
- Booking uses Google Calendar (`site.contact.bookingUrl`) until Calendly is provided.
- Privacy/Terms footer links use `site.contact.supportFormUrl` until a local privacy page exists.
- Public asset paths are root-relative and case-sensitive in production.
- Do not commit secrets.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Broken images on home/footer | Missing file under `public/images/` or path typo in `site.ts` | Match filename exactly; rebuild |
| Library Play/Download 404 | Catalog entry in `media.ts` without matching binary | Add file under `public/media/...` or remove the entry |
| Social preview wrong/blank | `og:image` absolute URL or missing `hero-forest.jpg` | Align `BaseLayout.astro` with a real `public/images/` file; domain must resolve |
| Nav looks wrong over hero | Missing `transparentNav` on `SiteLayout` | Homepage should pass `transparentNav` |
| Booking CTA works in nav but not footer card | Duplicated booking URL in `footer.linkCards` | Update both `contact.bookingUrl` and the card `href` |

## Handoff — remaining work

1. **Deploy to Vercel** and attach `hometownserenity.com` (DNS steps in README).
2. **Upload library media** — `media.ts` lists four starter items; `public/media/{audio,videos,thumbnails}/` currently only has `.gitkeep` files.
3. **Social meta polish** — `og:image` already points at `/images/hero-forest.jpg`; add `twitter:image` if Twitter/X needs an explicit image; consider a dedicated OG crop.
4. **Showcase decision** — re-enable `Showcase.astro` or remove the unused component + `showcase-meditation.jpg`.
5. **Retire Framer placeholder** outside the repo (bios/collateral still may reference `snow-rules-755686.framer.app`).
6. **Privacy strategy** — keep Google Form links, or add `src/pages/privacy.astro` and point footer links there before launch if required.

## Custom agents

Project-scoped agents live in `.cursor/agents/`. Invoke with `@` mentions in Cursor:

| Agent | Use for |
|-------|---------|
| `@website-builder` | Sections, copy in `site.ts` / `media.ts`, styling, build fixes, imagery |
| `@launch-coordinator` | Vercel deploy, domain DNS, OG meta, privacy page, go-live |

Split work by concern: site changes → `@website-builder`; production launch → `@launch-coordinator`.
