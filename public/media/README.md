# Media uploads

Add free video and audio files here. The `/library` page (`Archive.astro`) streams and offers downloads for every item registered in `src/content/media.ts`.

## Folders

| Folder | Formats |
|--------|---------|
| `videos/` | `.mp4` (H.264 recommended) |
| `audio/` | `.mp3`, `.m4a`, `.wav` |
| `thumbnails/` | `.jpg` or `.png` poster images for hover previews |

Paths are served from `public/`. Example: `public/media/videos/morning-intention.mp4` → `/media/videos/morning-intention.mp4`.

Folders currently contain only `.gitkeep` placeholders — no media binaries are committed yet.

## Add a new item

1. Copy the file into the correct folder above.
2. Open `src/content/media.ts` and add an entry to `archive.items`:

```ts
{
  id: 'my-unique-slug',
  title: 'My Session Title',
  tags: ['Video', 'Mindfulness'],
  type: 'video',
  src: '/media/videos/my-file.mp4',
  thumbnail: '/media/thumbnails/my-file.jpg',
  description: 'Optional short description.',
},
```

3. Rebuild or refresh the dev server.
4. Click Play and Download on `/library` to confirm the file responds with HTTP 200.

## Current catalog expectations

`src/content/media.ts` currently expects:

```text
/media/audio/grounding-breath.mp3
/media/audio/solfeggio-restoration.mp3
/media/videos/identity-reflection.mp4
/media/videos/morning-intention.mp4
/media/thumbnails/grounding-breath.jpg
/media/thumbnails/identity-reflection.jpg
/media/thumbnails/solfeggio-restoration.jpg
/media/thumbnails/morning-intention.jpg
```

If a catalog entry points at a missing file, the page still builds, but that item’s player and download link are broken. There is no remote fallback.

## Tips

- Keep videos under ~50MB when possible.
- Use square or 16:9 thumbnails (~800px wide).
- Lowercase hyphenated filenames; no spaces.
- Site imagery lives in `public/images/` — see [../images/README.md](../images/README.md).
