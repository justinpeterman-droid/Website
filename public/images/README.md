# Site images

Place marketing and preview images here. Reference them with root-relative paths such as `/images/hero-forest.jpg` (no `public/` prefix).

## Where images are used

| Consumer | Role |
|----------|------|
| `src/content/site.ts` | Hero background, service cards, about headshot, footer preview cards |
| `src/layouts/BaseLayout.astro` | Open Graph `og:image` (`hero-forest.jpg`) |
| `src/components/PreviewWindow.astro` | Footer link-card preview frames |
| `src/components/Showcase.astro` | Optional showcase band (not currently on any page) |

## Current files

These files are tracked and referenced by live routes:

```text
hero-forest.jpg
service-nlp.jpg
service-hypnotherapy.jpg
service-sound.jpg
service-yoga.jpg
service-nutrition.jpg
about-headshot.jpg
preview-booking.jpg
preview-library.jpg
preview-instagram.jpg
preview-facebook.jpg
preview-support.jpg
```

Also present but unused by live routes:

```text
showcase-meditation.jpg   # only referenced by Showcase.astro (not imported)
```

Missing files do not fail `npm run build`; they show as broken images and can break social previews.

## Add or replace an image

1. Save under `public/images/` with a lowercase hyphenated name (no spaces).
2. Update the matching path and alt text in `src/content/site.ts`.
3. If changing the social preview, update `og:image` in `src/layouts/BaseLayout.astro` (absolute production URL).
4. Run `npm run build` and spot-check the affected section.

## Sizing guidelines

- Hero / OG: landscape, ≥1200px wide (full-bleed CSS background on the homepage).
- Service cards and footer previews: landscape ~1200px wide.
- About headshot: portrait or square ~1000px wide.
- Prefer compressed `.jpg` for photos.

Library audio/video/thumbnails belong in `public/media/`, not here.
