# Hometown Serenity

Premium static website for **Hometown Serenity** — Ashley Romero, CMH, CAHA.

Content is sourced from the Canva business site. Visual design follows the high-end layout patterns from the Framer Brandora template (Inter typography, card shadows, sticky nav, accordion FAQ).

## Routes

| Route | Purpose | Main codepath |
|-------|---------|---------------|
| `/` | Marketing homepage (services, approach, about, booking CTA, FAQ) | `src/pages/index.astro`, `src/content/site.ts` |
| `/library` | Free video/audio library with modal playback and downloads | `src/pages/library.astro`, `src/components/Archive.astro`, `src/content/media.ts` |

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

Static output is written to `dist/`. There is no separate lint or typecheck script; `npm run build` is the verification command.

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

## Content and asset workflows

| Change | Edit | Notes |
|--------|------|-------|
| Homepage copy, nav, booking/contact/social links, services, FAQ, footer cards | `src/content/site.ts` | Components import from this file; do not hardcode URLs or visible copy in section components. |
| Homepage and footer imagery | `public/images/` + paths in `src/content/site.ts` | Use `/images/file.jpg` paths. See [public/images/README.md](public/images/README.md). |
| Social preview image | `src/layouts/BaseLayout.astro` + `public/images/` | `og:image` is an absolute production URL; keep it aligned with a real file under `public/images/`. |
| Library media catalog | `src/content/media.ts` + `public/media/` | Catalog paths use `/media/...`; matching binary files must exist before playback/download works. See [public/media/README.md](public/media/README.md). |

Common pitfalls:

- Paths are case-sensitive on Vercel (Linux). Keep filenames lowercase and hyphenated.
- Omit the `public` prefix in Astro references (`/images/...`, `/media/...`).
- Catalog entries in `media.ts` are not auto-discovered from the filesystem.

## Layout architecture

| Layout | Role |
|--------|------|
| `src/layouts/BaseLayout.astro` | Document shell: `<head>`, meta/OG tags, fonts, favicon |
| `src/layouts/SiteLayout.astro` | Page shell: animated background, nav, `<main>` slot, footer, scroll-reveal, motion helpers |

Both routes use `SiteLayout`. Motion helpers mounted site-wide:

- `AnimatedBackground` — ambient layered background
- `ScrollReveal` — IntersectionObserver for `.reveal` / `.reveal-fade` (respects `prefers-reduced-motion`)
- `MotionEffects` — pointer tilt via `[data-tilt]` (respects `prefers-reduced-motion`)

## Free video & audio library

Upload MP4/MP3 files to `public/media/` and register them in `src/content/media.ts`. See [public/media/README.md](public/media/README.md) for step-by-step instructions.

Visitors can stream content in a modal player or download files directly from the **Library** page (`/library`).

## Project structure

- `src/content/site.ts` — homepage copy, links, contact, image paths
- `src/content/media.ts` — free video/audio library catalog
- `src/layouts/` — `BaseLayout` (document) and `SiteLayout` (page shell)
- `src/components/` — page sections and shared UI (Nav, Hero, Services, Archive, FAQ, Footer, motion helpers)
- `src/pages/` — Astro routes (`/` and `/library`)
- `src/styles/global.css` — Framer design tokens and scroll-reveal utilities
- `public/images/` — tracked local imagery for homepage, footer previews, and social meta
- `public/media/` — library upload folders (video/audio/thumbnails)
- `.github/workflows/summary.yml` — AI summary comment on newly opened issues

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Broken homepage/footer image | Filename casing matches `site.ts`; file exists under `public/images/` |
| Library Play/Download fails | Matching file exists at the `src` path in `media.ts`; extension matches `type` |
| Missing social preview | `BaseLayout.astro` `og:image` absolute URL points at a real `/images/...` asset |
| Dev server won't start | Node `>= 22.12.0`; run `npm install` then `npm run dev` |
| Build fails after content edits | Run `npm run build` locally; Astro reports the broken import/path |

## Stack

- [Astro 5](https://astro.build)
- [Tailwind CSS 3](https://tailwindcss.com)

## Agents

- **[AGENTS.md](./AGENTS.md)** — instructions for Cursor Cloud Agents (setup, commands, conventions, handoff notes).
- **[`.cursor/agents/website-builder.md`](./.cursor/agents/website-builder.md)** — site development (`@website-builder`).
- **[`.cursor/agents/launch-coordinator.md`](./.cursor/agents/launch-coordinator.md)** — Vercel deploy, domain, and go-live (`@launch-coordinator`).
