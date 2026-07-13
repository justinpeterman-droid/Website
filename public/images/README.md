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

`Showcase.astro` is available but is not currently mounted in `src/pages/index.astro`.

## Update an image

1. Add the replacement image to this folder.
2. Use lowercase, hyphenated filenames with the correct extension, for example `service-sound.jpg`.
3. Update the matching path in `src/content/site.ts` or `BaseLayout.astro`.
4. Keep paths public-root relative: use `/images/file.jpg`, not `public/images/file.jpg`.
5. Update the accompanying alt text when the visual subject changes.
6. Run `npm run build` before opening a PR.

## Troubleshooting

- Broken image in production: confirm the filename casing exactly matches the path in source. Vercel runs on Linux, so `Hero-Forest.jpg` and `hero-forest.jpg` are different files.
- Missing social preview: confirm `BaseLayout.astro` points to an absolute URL on the production domain.
- Large image payloads: resize or compress before committing. Keep hero/showcase images wide enough for desktop, but avoid uploading raw camera exports.
