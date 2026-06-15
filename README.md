# Hometown Serenity

Premium Astro website for **Hometown Serenity** - Ashley Romero, CMH, CAHA.

The site has a home page (`/`) and a free video/audio library (`/library`). Content is sourced from the Canva business site and styled with the Framer Brandora-inspired design language: Inter typography, card shadows, sticky navigation, soft motion, and accordion FAQ.

## Local Development

Requires **Node >= 22.12.0**.

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

## Build

```bash
npm run build
npm run preview
```

Static output is written to `dist/`.

## Content Sources

- `src/content/site.ts` controls visible copy, contact details, navigation, CTAs, social links, FAQ entries, and all `/images/*` references.
- `src/content/media.ts` controls the free library catalog shown on `/library`.
- Components should import from these content files instead of hardcoding booking, social, image, or media URLs.

## Site Images

Site imagery lives in `public/images/` and is referenced with root-relative paths such as `/images/hero-forest.jpg`. The same hero image is used by Open Graph metadata in `src/layouts/BaseLayout.astro`.

Current live routes expect these image paths:

```text
/images/hero-forest.jpg
/images/service-nlp.jpg
/images/service-hypnotherapy.jpg
/images/service-sound.jpg
/images/service-yoga.jpg
/images/service-nutrition.jpg
/images/about-headshot.jpg
/images/preview-booking.jpg
/images/preview-library.jpg
/images/preview-instagram.jpg
/images/preview-facebook.jpg
/images/preview-support.jpg
```

Add or replace image files in `public/images/`, then run `npm run build`. See [public/images/README.md](public/images/README.md) for naming, sizing, and verification notes.

## Free Video & Audio Library

Upload MP4/MP3 files to `public/media/` and register them in `src/content/media.ts`. See [public/media/README.md](public/media/README.md) for step-by-step instructions.

Visitors can open `/library`, stream content in a modal player, or download files directly from the Library list. Missing files referenced in `media.ts` will produce broken play/download links because the archive has no remote fallback.

## Deploy To Vercel

1. Push this repository to GitHub.
2. Import the project in [Vercel](https://vercel.com/new).
3. Framework preset: **Astro**
4. Build command: `npm run build`
5. Output directory: `dist`
6. Before production cutover, verify all `/images/*` and `/media/*` paths referenced by `site.ts`, `media.ts`, and `BaseLayout.astro` exist in `public/`.
7. Deploy.

## Custom Domain

1. In Vercel -> Project -> Settings -> Domains, add `hometownserenity.com` and `www.hometownserenity.com` if desired.
2. Update DNS at your registrar:
   - Apex: `A` record -> `76.76.21.21`
   - `www`: `CNAME` -> `cname.vercel-dns.com`
3. Wait for SSL provisioning.
4. Check social previews after DNS is live because Open Graph metadata uses `https://hometownserenity.com`.
5. Update Instagram/Facebook bios or older collateral that still points at the Framer placeholder URL (`snow-rules-755686.framer.app`).

## Project Structure

- `src/pages/index.astro` - home page sections.
- `src/pages/library.astro` - free video/audio library route.
- `src/layouts/BaseLayout.astro` - document shell, fonts, favicon, and social meta tags.
- `src/layouts/SiteLayout.astro` - shared nav, footer, background, and motion shell.
- `src/content/site.ts` - all core copy, links, contact info, and site image paths.
- `src/content/media.ts` - free library catalog and media paths.
- `src/components/` - page sections and shared UI (`Nav`, `Hero`, `Services`, `Archive`, `FAQ`, `Footer`, etc.).
- `public/images/` - image assets referenced by `site.ts` and social metadata.
- `public/media/` - video/audio library files and thumbnails.
- `src/styles/global.css` - Framer design tokens and scroll-reveal utilities.

## Stack

- [Astro 5](https://astro.build)
- [Tailwind CSS 3](https://tailwindcss.com)

## Agents

- **[AGENTS.md](./AGENTS.md)** - instructions for Cursor Cloud Agents (setup, commands, conventions, handoff notes).
- **[`.cursor/agents/website-builder.md`](./.cursor/agents/website-builder.md)** - site development (`@website-builder`).
- **[`.cursor/agents/launch-coordinator.md`](./.cursor/agents/launch-coordinator.md)** - Vercel deploy, domain, and go-live (`@launch-coordinator`).
