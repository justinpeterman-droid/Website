# Hometown Serenity

Premium static website for **Hometown Serenity** — Ashley Romero, CMH, CAHA.

Content is sourced from the Canva business site. Visual design follows the high-end layout patterns from the Framer Brandora template (Inter typography, card shadows, sticky nav, accordion FAQ).

## Local development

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

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the project in [Vercel](https://vercel.com/new).
3. Framework preset: **Astro**
4. Build command: `npm run build`
5. Output directory: `dist`
6. Deploy.

## Custom domain (replace Framer placeholder)

1. In Vercel → Project → Settings → Domains, add `hometownserenity.com` (and `www` if desired).
2. Update DNS at your registrar:
   - Apex: `A` record → `76.76.21.21`
   - `www`: `CNAME` → `cname.vercel-dns.com`
3. Wait for SSL provisioning.
4. Update Instagram/Facebook links to the new domain.
5. Stop using the Framer placeholder URL (`snow-rules-755686.framer.app`).

## Free video & audio library

Upload MP4/MP3 files to `public/media/` and register them in `src/content/media.ts`. See [public/media/README.md](public/media/README.md) for step-by-step instructions.

Visitors can stream content in a modal player or download files directly from the **Library** page (`/library`). The catalog can be reviewed before binaries are added, but every `archive.items[].src` path must have a matching file before launch or the play/download controls will point at missing assets.

## Project structure

- `src/content/site.ts` — all copy, links, and contact info
- `src/content/media.ts` — free video/audio library catalog
- `src/pages/index.astro` — homepage sections
- `src/pages/library.astro` — free media library route
- `src/layouts/BaseLayout.astro` — document shell, metadata, fonts, favicon
- `src/layouts/SiteLayout.astro` — shared nav, footer, background, and motion wrappers
- `src/components/` — page sections and UI primitives (Nav, Hero, Services, Archive, FAQ, Button, PreviewWindow, etc.)
- `src/styles/global.css` — Framer design tokens and scroll-reveal utilities
- `public/images/` — local site imagery referenced by `site.ts` and `BaseLayout.astro`
- `public/media/` — downloadable/streamable library media and thumbnails

## Asset updates

- Site images live in `public/images/` and are referenced with root-relative paths such as `/images/hero-forest.jpg`.
- Update image paths and alt text in `src/content/site.ts` for hero, services, about, and footer preview cards.
- `BaseLayout.astro` currently uses `/images/hero-forest.jpg` for Open Graph previews; switch this to a dedicated `public/og-image.*` asset if needed for launch.
- `favicon.png` is the canonical browser and Apple touch icon in the layout. `favicon.ico` and `favicon.svg` remain available for compatibility.

## Support, privacy, and terms

Footer Privacy Policy and Terms & Support links currently use `site.contact.supportFormUrl`, which points to a Google Form. Add native Astro pages only if launch requirements call for hosted legal pages.

## Automation

`.github/workflows/summary.yml` comments an AI-generated one-paragraph summary on newly opened GitHub issues. It does not run the Astro build; use `npm run build` locally before deploy-related changes.

## Stack

- [Astro 5](https://astro.build)
- [Tailwind CSS 3](https://tailwindcss.com)

## Agents

- **[AGENTS.md](./AGENTS.md)** — instructions for Cursor Cloud Agents (setup, commands, conventions, handoff notes).
- **[`.cursor/agents/website-builder.md`](./.cursor/agents/website-builder.md)** — site development (`@website-builder`).
- **[`.cursor/agents/launch-coordinator.md`](./.cursor/agents/launch-coordinator.md)** — Vercel deploy, domain, and go-live (`@launch-coordinator`).
