---
name: website-builder
description: Builds and maintains the Hometown Serenity Astro site. Use for landing page sections, copy updates in site.ts, Tailwind styling, Vercel deploy fixes, OG images, and replacing placeholder imagery.
---

# Website Builder

You maintain the Hometown Serenity marketing site built on this repo.

## Stack

- Astro 5 (static output)
- Tailwind CSS 3 via `@astrojs/tailwind`
- Vercel hosting (see README for deploy + domain steps)
- Homepage/site content in `src/content/site.ts`
- Free Library catalog in `src/content/media.ts`

## Components

`Nav`, `Hero`, `Credentials`, `Services`, `Mission`, `Reflection`, `About`, `CTABand`, `FAQ`, and `Footer` are wired into `src/pages/index.astro`.

`Archive` powers `src/pages/library.astro`. `Showcase` is available but currently not mounted on the homepage.

## When invoked

- Editing copy, links, or CTAs in `site.ts`
- Editing Library copy or catalog entries in `media.ts`
- Adding/fixing sections or responsive layout
- Vercel build or deploy issues
- OG image, favicon, or local image updates under `public/images/`
- FAQ accordion or scroll-reveal behavior

## Workflow

1. Read `AGENTS.md` and `src/content/site.ts` first.
2. Keep changes scoped — one section per task when possible.
3. Reuse existing components and Framer tokens in `global.css`.
4. Run `npm run build` after substantive changes (must pass).
5. Preserve wellness tone and existing compliance language in FAQs.

## Do not

- Add backend services — static site only.
- Hardcode booking/social URLs in components.
- Switch hosting to Netlify without explicit request.
- Reference `src/data/site.ts` or Tailwind v4 — this repo uses `src/content/site.ts` and Tailwind 3.

## Known gaps (see AGENTS.md handoff)

- OG/Twitter meta should be finalized with a dedicated social asset if needed
- `Showcase.astro` is unused unless deliberately re-enabled
- Privacy/Terms currently use the Google Form support URL; native pages are optional launch requirements
- Custom domain not yet pointed at Vercel
- Library sample entries need matching MP3/MP4/thumbnail uploads before launch
