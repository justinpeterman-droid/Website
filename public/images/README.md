# Site Images

Place site images in this folder and reference them from code with root-relative paths such as `/images/hero-forest.jpg`.

## Where Images Are Used

- `src/content/site.ts` controls the hero image, service card images, about headshot, and footer preview-card images.
- `src/layouts/BaseLayout.astro` uses `/images/hero-forest.jpg` for Open Graph previews.
- `src/components/PreviewWindow.astro` renders footer preview-card images from `site.footer.linkCards`.

## Current Required Files

The current live routes expect these files:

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

Missing files will not fail `npm run build`, but they will render as broken images in the browser and can break social previews.

`src/components/Showcase.astro` also references `showcase-meditation.jpg`, but `Showcase` is not currently imported by `src/pages/index.astro` or `src/pages/library.astro`. Add that image only if the Showcase component is re-enabled.

## Add Or Replace An Image

1. Save the image in `public/images/` using lowercase hyphenated names with no spaces.
2. Update the matching path and alt text in `src/content/site.ts`.
3. If changing the social preview image, update `src/layouts/BaseLayout.astro`.
4. Run `npm run build`.
5. Manually check the affected page in a browser. For launch checks, verify the production URL returns each referenced image with HTTP 200.

## Sizing Guidelines

- Hero and social preview: use a landscape image at least 1200px wide.
- Service cards and footer previews: use landscape images around 1200px wide.
- About headshot: use a portrait or square crop around 1000px wide.
- Prefer `.jpg` for photos and keep files compressed enough for fast mobile loads.

Free video, audio, and library thumbnails belong in `public/media/`, not this folder.
