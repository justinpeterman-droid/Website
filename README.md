# Hometown Serenity

Premium Astro website for **Hometown Serenity** — Ashley Romero, CMH, CAHA.

Routes: marketing homepage (`/`) and free video/audio library (`/library`). Content comes from the Canva business site. Visual design follows Framer Brandora patterns (Inter, card shadows, sticky nav, soft motion, accordion FAQ).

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

Static output is written to `dist/`. There is no separate lint or typecheck script; `npm run build` is the verification gate.

## Routes

| Route | Page | Content source | Notes |
|-------|------|----------------|-------|
| `/` | `src/pages/index.astro` | `src/content/site.ts` | Full-bleed hero, services, approach, about, booking CTA, FAQ |
| `/library` | `src/pages/library.astro` | `src/content/media.ts` | Archive list with modal play + download via `Archive.astro` |

Both pages use `SiteLayout.astro` (nav, footer, ambient background, scroll-reveal, motion). `BaseLayout.astro` owns the document shell, fonts, favicon, and social meta.

## Content and assets

| Change | Edit | Constraint |
|--------|------|------------|
| Copy, nav, CTAs, contact, social, FAQ, footer cards, site image paths | `src/content/site.ts` | Do not hardcode booking/social/image URLs in components |
| Library catalog | `src/content/media.ts` + files under `public/media/` | Missing binaries still build, but play/download links break |
| Marketing imagery | `public/images/` + paths in `site.ts` | Root-relative `/images/...` paths; case-sensitive in production |
| Social preview image | `src/layouts/BaseLayout.astro` | `og:image` is an absolute `https://hometownserenity.com/...` URL |

See [public/images/README.md](public/images/README.md) and [public/media/README.md](public/media/README.md).

**Pitfalls**

- `site.footer.linkCards` currently duplicates the booking URL as a string literal; when changing `site.contact.bookingUrl`, update the matching footer card `href` too.
- Privacy Policy and Terms & Support footer links both use `site.contact.supportFormUrl` (Google Form) — there is no local privacy page yet.
- `Showcase.astro` is not wired into either page; `public/images/showcase-meditation.jpg` exists only for that unused component.
- Library folders under `public/media/` are empty placeholders (`.gitkeep` only). Catalog entries in `media.ts` will 404 until files are uploaded.

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the project in [Vercel](https://vercel.com/new).
3. Framework preset: **Astro**
4. Build command: `npm run build`
5. Output directory: `dist`
6. Confirm referenced `/images/*` and `/media/*` files exist under `public/` before production cutover.
7. Deploy.

## Custom domain

1. In Vercel → Project → Settings → Domains, add `hometownserenity.com` (and `www` if desired).
2. Update DNS at your registrar:
   - Apex: `A` record → `76.76.21.21`
   - `www`: `CNAME` → `cname.vercel-dns.com`
3. Wait for SSL provisioning.
4. Recheck social previews — Open Graph metadata uses `https://hometownserenity.com`.
5. Update Instagram/Facebook bios that still point at the Framer placeholder (`snow-rules-755686.framer.app`).

## Automation

`.github/workflows/summary.yml` comments an AI summary on newly opened GitHub issues (`actions/ai-inference`). It needs `models: read` and `issues: write` permissions; no extra secrets beyond `GITHUB_TOKEN`.

## Project structure

- `src/pages/index.astro` — homepage sections
- `src/pages/library.astro` — free library route
- `src/layouts/BaseLayout.astro` — document shell + social meta
- `src/layouts/SiteLayout.astro` — shared chrome and motion
- `src/content/site.ts` — core copy, links, contact, image paths
- `src/content/media.ts` — library catalog
- `src/components/` — sections and shared UI
- `src/styles/global.css` — design tokens, ambient background, scroll-reveal
- `public/images/` — marketing and preview images
- `public/media/` — library audio/video/thumbnails
- `.github/workflows/summary.yml` — issue summarizer

## Stack

- [Astro 5](https://astro.build)
- [Tailwind CSS 3](https://tailwindcss.com)

## Agents

- **[AGENTS.md](./AGENTS.md)** — Cursor Cloud Agent instructions.
- **[`.cursor/agents/website-builder.md`](./.cursor/agents/website-builder.md)** — site development (`@website-builder`).
- **[`.cursor/agents/launch-coordinator.md`](./.cursor/agents/launch-coordinator.md)** — Vercel deploy and go-live (`@launch-coordinator`).
