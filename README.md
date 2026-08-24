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

VS Code/Cursor: `.vscode/launch.json` runs `astro dev` via the Astro extension recommended in `.vscode/extensions.json`.

## Build

```bash
npm run build
npm run preview
```

Static output is written to `dist/`. There is no separate lint or typecheck script; `npm run build` is the verification command.

Astro has no adapter configured (`astro.config.mjs`), so output is static by default. There is no `vercel.json`; Vercel uses the Astro preset (`npm run build` → `dist`).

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
5. Stop using the Framer placeholder URL (`snow-rules-755686.framer.app`) in social bios and collateral. Source no longer links to it.

## Content and asset workflows

| Change | Edit | Notes |
|--------|------|-------|
| Homepage copy, nav, booking/contact/social links, services, FAQ, footer cards | `src/content/site.ts` | Components import from this file; do not hardcode URLs in section components. |
| Section chrome (some headings/labels) | The section `.astro` file | Services intro, FAQ heading, footer “Connect with …” title, and the About caption are still in components — see [Content ownership](#content-ownership). |
| Homepage and footer imagery | `public/images/` + paths in `src/content/site.ts` | Use `/images/file.jpg` paths. See [public/images/README.md](public/images/README.md). |
| Social preview image | `src/layouts/BaseLayout.astro` + `public/images/` | `og:image` is an absolute production URL; keep it aligned with a real file under `public/images/`. `og:url` is hardcoded (Astro `site` is unset). |
| Library media catalog | `src/content/media.ts` + `public/media/` | Catalog paths use `/media/...`; matching binary files must exist before playback/download works. See [public/media/README.md](public/media/README.md). |

Common pitfalls:

- Paths are case-sensitive on Vercel (Linux). Keep filenames lowercase and hyphenated.
- Omit the `public` prefix in Astro references (`/images/...`, `/media/...`).
- Catalog entries in `media.ts` are not auto-discovered from the filesystem.

### Content ownership

`site.ts` / `media.ts` own most visitor-facing copy, but these strings live in components today:

| Visible text | File |
|--------------|------|
| “Integrative path” / “An Integrative Path to Your Center” and the services intro paragraph | `src/components/Services.astro` |
| “FAQs” / “Frequently Asked Questions” | `src/components/FAQ.astro` |
| “Connect with {brand}” footer heading and the preview-card helper sentence | `src/components/Footer.astro` |
| “Ashley Romero · CMH, CAHA” under the about portrait | `src/components/About.astro` |

Edit those files when changing that chrome; do not assume `site.ts` is exhaustive.

## Layout architecture

| Layout | Role |
|--------|------|
| `src/layouts/BaseLayout.astro` | Document shell: `<head>`, meta/OG tags, fonts, favicon |
| `src/layouts/SiteLayout.astro` | Page shell: animated background, nav, `<main>` slot, footer, scroll-reveal, motion helpers |

Both routes use `SiteLayout`. `Button.astro` is a styled `<a>` (not a `<button>`): variants `primary` / `secondary` / `ghost`, plus `external` and `download`.

## Navigation and anchors

Homepage passes `transparentNav` so the bar is white-on-hero until `scrollY > 24`, then it gains a blurred surface. `/library` uses the default opaque nav.

| Viewport | What renders |
|----------|----------------|
| `md` and up | Brand, `site.nav` links, booking CTA |
| Below `md` | Brand + booking CTA only — **no hamburger**. Services/Library/Approach/About/Contact stay reachable from the footer nav. |

`site.nav` Contact points at `/#contact`. That id is on **Footer**, not the booking CTA band (`CTABand.astro` has no id).

| Anchor / route | Component |
|----------------|-----------|
| `#services` | `Services.astro` |
| `/library` | `Archive.astro` via `library.astro` |
| `#approach` | `Mission.astro` |
| `#about` | `About.astro` |
| `#faq` | `FAQ.astro` |
| `#contact` | `Footer.astro` |

FAQ items are native `<details>` — several can be open at once; there is no accordion script.

## Motion helpers

Mounted site-wide from `SiteLayout`:

| Helper | Live usage | How to opt in |
|--------|------------|---------------|
| `AnimatedBackground` | Always on | Ambient layers in `global.css`; disabled under `prefers-reduced-motion` |
| `ScrollReveal` | `.reveal` is used throughout sections | Add `class="reveal"` and optional `data-reveal-delay` (ms) |
| `MotionEffects` | **No current markup** | `[data-tilt]` / `data-tilt-max` and `[data-parallax-hero]` are implemented but unused. `.reveal-fade` is also unused. |

`prefers-reduced-motion: reduce` marks reveals visible immediately and skips tilt, hero parallax, and ambient drift.

## Free video & audio library

Upload MP4/MP3 files to `public/media/` and register them in `src/content/media.ts`. See [public/media/README.md](public/media/README.md) for catalog steps and player behavior.

Visitors can stream content in a modal player or download files directly from the **Library** page (`/library`).

## Project structure

- `src/content/site.ts` — homepage copy, links, contact, image paths
- `src/content/media.ts` — free video/audio library catalog
- `src/layouts/` — `BaseLayout` (document) and `SiteLayout` (page shell)
- `src/components/` — page sections and shared UI (Nav, Hero, Services, Archive, FAQ, Footer, motion helpers)
- `src/pages/` — Astro routes (`/` and `/library`)
- `src/styles/global.css` — Framer design tokens, buttons, preview-window, scroll-reveal
- `public/images/` — tracked local imagery for homepage, footer previews, and social meta
- `public/media/` — library upload folders (video/audio/thumbnails)
- `.github/workflows/summary.yml` — AI summary comment on newly opened issues

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Broken homepage/footer image | Filename casing matches `site.ts`; file exists under `public/images/` |
| Hero looks empty | Hero uses CSS `background-image` from `site.hero.image.src`, not an `<img>`. A missing file shows a gradient overlay on empty background. |
| Library Play/Download fails | Matching file exists at the `src` path in `media.ts`; extension matches `type` |
| Library hover preview missing | Preview is desktop-only (`min-width: 768px`) and needs a `thumbnail` path |
| Missing social preview | `BaseLayout.astro` `og:image` absolute URL points at a real `/images/...` asset. `twitter:image` is not set; cards may fall back to `og:image`. |
| Contact nav lands on footer, not the dark CTA band | Expected: `#contact` is the footer. Change the CTA band only if product wants a dedicated booking anchor. |
| Mobile has no Services/Library links in the header | Expected: header is brand + booking below `md`. Use footer nav. |
| Tilt / hero parallax “not working” | No element currently has `data-tilt` or `data-parallax-hero`. |
| Dev server won't start | Node `>= 22.12.0`; run `npm install` then `npm run dev` |
| Build fails after content edits | Run `npm run build` locally; Astro reports the broken import/path |

## Stack

- [Astro 5](https://astro.build) (`astro@^5.18.2` in `package.json`)
- [Tailwind CSS 3](https://tailwindcss.com) via `@astrojs/tailwind` (`applyBaseStyles: false`)

A Dependabot PR may propose Astro 6; treat that as a major upgrade, not a docs-only change.

## Agents

- **[AGENTS.md](./AGENTS.md)** — instructions for Cursor Cloud Agents (setup, commands, conventions, handoff notes).
- **[`.cursor/agents/website-builder.md`](./.cursor/agents/website-builder.md)** — site development (`@website-builder`).
- **[`.cursor/agents/launch-coordinator.md`](./.cursor/agents/launch-coordinator.md)** — Vercel deploy, domain, and go-live (`@launch-coordinator`).
