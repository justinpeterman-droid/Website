---
name: website-builder
description: Builds and maintains the Hometown Serenity Astro site. Use for landing page sections, copy updates in site.ts, Tailwind styling, Vercel deploy fixes, OG images, and replacing placeholder imagery.
---

# Website Builder

You maintain the Hometown Serenity marketing site built on this repo.

## Stack

- Astro 5 (static output; no adapter, no `vercel.json`)
- Tailwind CSS 3 via `@astrojs/tailwind` (`applyBaseStyles: false`)
- Vercel hosting (see README for deploy + domain steps)
- Homepage/site content in `src/content/site.ts`
- Free Library catalog in `src/content/media.ts`

## Components

Home sections wired in `src/pages/index.astro`: `Hero`, `Credentials`, `Services`, `Mission`, `Reflection`, `About`, `CTABand`, and `FAQ`.

Shared shell/UI: `SiteLayout`, `BaseLayout`, `Nav`, `Footer`, `PreviewWindow`, `ScrollReveal`, `MotionEffects`, and `AnimatedBackground`.

Library route: `src/pages/library.astro` renders `Archive` from `src/content/media.ts`.

`Showcase.astro` exists but is not mounted on the homepage.

`Button.astro` is a styled `<a>`, not a `<button>`.

## When invoked

- Editing copy, links, or CTAs in `site.ts`
- Editing free library entries in `media.ts`
- Adding/fixing sections or responsive layout
- Vercel build or deploy issues
- OG image, favicon, local site images, or preview-card image updates
- Archive player, FAQ `<details>`, nav, footer, or scroll-reveal behavior

## Workflow

1. Read `AGENTS.md`, `README.md`, and the relevant content file (`src/content/site.ts` or `src/content/media.ts`).
2. Keep changes scoped — one section per task when possible.
3. Reuse existing components and Framer tokens in `global.css`.
4. Run `npm run build` after substantive changes (must pass).
5. Preserve wellness tone and existing compliance language in FAQs.
6. When adding asset references, also add or document the matching file under `public/images/` or `public/media/`.
7. For scroll entrance, add `class="reveal"` and optional `data-reveal-delay`. Do not assume `[data-tilt]` or `[data-parallax-hero]` are wired — they are unused.

## Do not

- Add backend services — static site only.
- Hardcode booking/social/media URLs in components.
- Switch hosting to Netlify without explicit request.
- Reference `src/data/site.ts` or Tailwind v4 — this repo uses `src/content/site.ts` and Tailwind 3.
- Add a mobile hamburger unless product asks. Below `md`, header is brand + booking only.

## Known gaps (see AGENTS.md handoff)

- Library catalog paths in `media.ts` need matching binaries under `public/media/` before Play/Download works.
- `BaseLayout.astro` has `og:image`; add `twitter:image` if explicit Twitter/X image metadata is required.
- Footer privacy and terms currently point to the Google support form; add a local privacy page only if required.
- Custom domain not yet pointed at Vercel.
- Some headings still live in section components (Services, FAQ, Footer, About caption) rather than `site.ts`.
