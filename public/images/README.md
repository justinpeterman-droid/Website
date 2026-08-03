# Site images

Local site imagery lives in this folder and is served from `/images/<file-name>`.

## Where images are used

| Slot | Source file | Current asset |
|------|-------------|---------------|
| Homepage hero background | `src/content/site.ts` (`site.hero.image.src`) | `hero-forest.jpg` |
| Service cards | `src/content/site.ts` (`site.services[].image`) | `service-nlp.jpg`, `service-hypnotherapy.jpg`, `service-sound.jpg`, `service-yoga.jpg`, `service-nutrition.jpg` |
| About portrait | `src/content/site.ts` (`site.about.headshot`) | `about-headshot.jpg` |
| Footer preview cards | `src/content/site.ts` (`site.footer.linkCards[].preview.image`) | `preview-booking.jpg`, `preview-library.jpg`, `preview-instagram.jpg`, `preview-facebook.jpg`, `preview-support.jpg` |
| Social share image | `src/layouts/BaseLayout.astro` (`og:image`) | `hero-forest.jpg` |
| Optional showcase section | `src/components/Showcase.astro` | `showcase-meditation.jpg` |

`Showcase.astro` exists but is **not** mounted in `src/pages/index.astro`. Re-enable it only if product wants that section back.

## Update an image

1. Add the replacement file to this folder.
2. Use lowercase, hyphenated filenames with the correct extension (example: `service-sound.jpg`).
3. Update the matching path in `src/content/site.ts` or `BaseLayout.astro`.
4. Keep paths public-root relative: `/images/file.jpg`, not `public/images/file.jpg`.
5. Update alt text when the visual subject changes.
6. Run `npm run build` before opening a PR.

## Troubleshooting

- **Broken image in production:** filename casing must match the path in source exactly. Vercel runs Linux, so `Hero-Forest.jpg` ≠ `hero-forest.jpg`.
- **Missing social preview:** confirm `BaseLayout.astro` points to an absolute URL on the production domain and the file exists here.
- **Large payloads:** resize or compress before committing. Prefer wide hero/showcase assets, not raw camera exports.
