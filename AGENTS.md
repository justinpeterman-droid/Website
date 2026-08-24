# AGENTS.md

Instructions for Cursor Cloud Agents working in this repository.

## Overview

This repo hosts the **Hometown Serenity** marketing site for Ashley Romero, CMH, CAHA. It is a static **Astro 5** site with a homepage (`/`) and free library route (`/library`), styled with **Tailwind CSS 3** and the Framer Brandora design language (Inter font, card shadows, scroll-reveal).

**Deploy target:** Vercel (not Netlify). See `README.md` for domain setup. There is no `vercel.json` and no Astro adapter — static `dist/` output.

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
5. Some section chrome is still in components (Services intro, FAQ heading, footer title, About caption). See README “Content ownership”.
6. Run `npm run build` after substantive changes.

## Section map

| Section | Component | Anchor / route |
|---------|-----------|----------------|
| Nav | `Nav.astro` | — (homepage uses `transparentNav`) |
| Hero | `Hero.astro` | — (CSS background from `site.hero.image.src`) |
| Credentials | `Credentials.astro` | — |
| Services | `Services.astro` | `#services` |
| Library | `Archive.astro` | `/library` |
| Approach | `Mission.astro` | `#approach` |
| Reflection | `Reflection.astro` | — |
| About | `About.astro` | `#about` |
| Booking CTA | `CTABand.astro` | — (no id; booking uses `site.contact.bookingUrl`) |
| FAQ | `FAQ.astro` | `#faq` (native `<details>`) |
| Footer / Contact | `Footer.astro` | `#contact` |

`Showcase.astro` exists under `src/components/` but is not mounted on the homepage. Nav “Contact” (`/#contact`) is the footer, not `CTABand`. Below `md`, the header has no section links — only brand + booking.

## Layout and motion

- `BaseLayout.astro` owns document metadata (`og:image` currently points at `https://hometownserenity.com/images/hero-forest.jpg`). `twitter:image` is unset. `og:url` is hardcoded; `astro.config.mjs` has no `site` key.
- `SiteLayout.astro` wraps every page with `AnimatedBackground`, `Nav`, `Footer`, `ScrollReveal`, and `MotionEffects`.
- Scroll-reveal: add `.reveal` plus optional `data-reveal-delay` (ms). `.reveal-fade` exists in CSS/JS but is unused.
- `MotionEffects` pointer-tilt (`[data-tilt]`, optional `data-tilt-max`) and hero parallax (`[data-parallax-hero]`) are implemented but **no current markup uses them**.
- All of the above respect `prefers-reduced-motion`.

## Library player (`Archive.astro`)

Client script (not a framework island):

- Row click, Play control, Enter, or Space opens a modal `<video>` / `<audio>` and attempts `play()` (browser autoplay rules may block it).
- Hover preview follows the cursor on viewports `≥768px` only; it uses `thumbnail` or a type label fallback.
- Save/Download uses a same-origin `download` link; the click is `stopPropagation` so it does not also open the modal.
- Escape or backdrop click closes the modal and pauses media.
- Missing files still render the player; playback/download fail until the binary exists.

## Operations — GitHub Actions

`.github/workflows/summary.yml` runs when an issue is opened. See `.github/workflows/README.md`.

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
6. **Optional UX** — mobile header has no section links; `data-tilt` / `data-parallax-hero` are dormant. Enable only if product asks.

## Custom agents

Project-scoped agents live in `.cursor/agents/`. Invoke with `@` mentions in Cursor:

| Agent | Use for |
|-------|---------|
| `@website-builder` | Sections, copy in `site.ts` / `media.ts`, styling, build fixes, imagery |
| `@launch-coordinator` | Vercel deploy, domain DNS, OG meta, privacy decision, go-live |

Split work by concern: site changes → `@website-builder`; production launch → `@launch-coordinator`.
