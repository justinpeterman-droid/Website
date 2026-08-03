# AGENTS.md

Instructions for Cursor Cloud Agents working in this repository.

## Overview

This repo hosts the **Hometown Serenity** marketing site for Ashley Romero, CMH, CAHA. It is a static **Astro 5** site with a homepage (`/`) and free library route (`/library`), styled with **Tailwind CSS 3** and the Framer Brandora design language (Inter font, card shadows, scroll-reveal).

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

Verification: `npm run build` must succeed. There is no separate lint or typecheck script.

## Project layout

```
src/
  content/site.ts       # Homepage copy, links, contact, CTAs, image paths
  content/media.ts      # Free library catalog and /media/* paths
  layouts/BaseLayout.astro   # Document head, meta, OG tags
  layouts/SiteLayout.astro   # Nav, footer, motion shell around page content
  components/           # Nav, Hero, Credentials, Services, Archive, Mission,
                        # Reflection, About, CTABand, FAQ, Footer, motion helpers
  pages/index.astro     # Homepage sections
  pages/library.astro   # Free video/audio library route
  styles/global.css     # Framer design tokens + scroll-reveal utilities
public/
  images/               # Site images referenced as /images/*
  media/                # Library video/audio files and thumbnails
  favicon.ico, favicon.png, favicon.svg
.github/workflows/      # Issue summarization workflow
.cursor/agents/         # Project-scoped custom agents
```

## Content changes

1. Edit **`src/content/site.ts`** for homepage copy, links, contact details, CTAs, FAQ entries, navigation, footer cards, and site image paths.
2. Edit **`src/content/media.ts`** for the `/library` catalog. Put referenced files under `public/media/`.
3. Put site images under **`public/images/`** and reference them as `/images/<file-name>`.
4. Do not hardcode booking, social, image, or media URLs in components — import from `site.ts` or `media.ts`.
5. Run `npm run build` after substantive changes.

## Section map

| Section | Component | Anchor / route |
|---------|-----------|----------------|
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

`Showcase.astro` exists under `src/components/` but is not mounted on the homepage.

## Layout and motion

- `BaseLayout.astro` owns document metadata (`og:image` currently points at `https://hometownserenity.com/images/hero-forest.jpg`).
- `SiteLayout.astro` wraps every page with `AnimatedBackground`, `Nav`, `Footer`, `ScrollReveal`, and `MotionEffects`.
- Scroll-reveal targets `.reveal` / `.reveal-fade`; tilt targets `[data-tilt]`. Both respect `prefers-reduced-motion`.

## Operations — GitHub Actions

`.github/workflows/summary.yml` runs when an issue is opened:

1. Checks out the repo.
2. Calls `actions/ai-inference@v1` with a prompt that treats the issue title/body as untrusted text and asks for a one-paragraph summary.
3. Posts the model response as an issue comment via `gh issue comment`.

Permissions used: `issues: write`, `models: read`, `contents: read`. Requires GitHub Models access for `actions/ai-inference`.

## Target branch

**All PRs MUST target `main`.**

## Conventions

- Static Astro output only — no backend or database.
- Tailwind 3 via `@astrojs/tailwind` — extend tokens in `tailwind.config.mjs` and `global.css`.
- Preserve the calm, premium wellness voice; do not add clinical/medical claims beyond existing copy.
- Booking uses Google Calendar (`site.contact.bookingUrl`) until Calendly is provided.
- Do not commit secrets.

## Handoff — remaining work

1. **Deploy to Vercel** and attach `hometownserenity.com` (DNS steps in README).
2. **Ingest library media binaries** — catalog entries in `src/content/media.ts` reference files under `public/media/` that are not yet present (folders only have `.gitkeep`).
3. **Verify social previews** — `og:image` is set; add `twitter:image` if Twitter/X cards need an explicit image tag.
4. **Retire Framer placeholder outside the repo** — source no longer links to `snow-rules-755686.framer.app`; update social bios/collateral after cutover.
5. **Privacy strategy** — footer Privacy Policy and Terms & Support currently use `site.contact.supportFormUrl` (Google Form). Add `src/pages/privacy.astro` only if a hosted page is required.

## Custom agents

Project-scoped agents live in `.cursor/agents/`. Invoke with `@` mentions in Cursor:

| Agent | Use for |
|-------|---------|
| `@website-builder` | Sections, copy in `site.ts` / `media.ts`, styling, build fixes, imagery |
| `@launch-coordinator` | Vercel deploy, domain DNS, OG meta, privacy decision, go-live |

Split work by concern: site changes → `@website-builder`; production launch → `@launch-coordinator`.
