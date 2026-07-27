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
- Core site content in `src/content/site.ts`
- Free library catalog in `src/content/media.ts`

## Components

Homepage sections in `src/pages/index.astro`: `Hero`, `Credentials`, `Services`, `Mission`, `Reflection`, `About`, `CTABand`, `FAQ`.

Shared shell: `SiteLayout`, `BaseLayout`, `Nav`, `Footer`, `PreviewWindow`, `ScrollReveal`, `MotionEffects`, `AnimatedBackground`.

Library route: `src/pages/library.astro` → `Archive` driven by `src/content/media.ts`.

`Showcase.astro` exists but is not wired into either page.

## When invoked

- Editing copy, links, or CTAs in `site.ts`
- Editing free library entries in `media.ts`
- Adding/fixing sections or responsive layout
- Vercel build or deploy issues
- OG image, favicon, local site images, or preview-card image updates
- Archive player, FAQ accordion, nav, footer, or scroll-reveal behavior

## Workflow

1. Read `AGENTS.md`, `README.md`, and the relevant content file first.
2. Keep changes scoped — one section per task when possible.
3. Reuse existing components and Framer tokens in `global.css`.
4. When changing `site.contact.bookingUrl`, also update the booking card `href` in `site.footer.linkCards`.
5. When adding asset references, add the matching file under `public/images/` or `public/media/` (or document the gap).
6. Run `npm run build` after substantive changes (must pass).
7. Preserve wellness tone and existing compliance language in FAQs.

## Do not

- Add backend services — static site only.
- Hardcode booking/social URLs in components.
- Switch hosting to Netlify without explicit request.
- Reference `src/data/site.ts` or Tailwind v4 — this repo uses `src/content/site.ts` and Tailwind 3.

## Known gaps (see AGENTS.md handoff)

- Library media binaries under `public/media/` are not uploaded yet (catalog entries will 404).
- `og:image` is set; `twitter:image` is not.
- Footer privacy/terms point at the Google support form.
- Custom domain not yet pointed at Vercel.
- `Showcase.astro` is unused.
