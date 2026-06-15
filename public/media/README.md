# Media uploads

Add your free video and audio files here. The `/library` page streams and offers downloads for every item registered in `src/content/media.ts`.

## Folders

| Folder | Formats |
|--------|---------|
| `videos/` | `.mp4` (H.264 recommended for broad browser support) |
| `audio/` | `.mp3`, `.m4a`, `.wav` |
| `thumbnails/` | `.jpg` or `.png` poster images for hover previews |

Paths are served from the `public/` root. For example, `public/media/videos/morning-intention.mp4` is referenced in code as `/media/videos/morning-intention.mp4`.

## Add a new item

1. Copy your file into the correct folder above.
2. Open `src/content/media.ts` and add an entry to the `items` array:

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

## Current catalog

`src/content/media.ts` currently expects these files:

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

If a catalog entry points at a missing file, the page can still build, but the player and download link for that item will be broken in the browser. There is no remote fallback.

## Tips

- Keep video files under ~50MB when possible for faster loads.
- Use square or 16:9 thumbnails (~800px wide) for best hover previews.
- File names: use lowercase and hyphens, no spaces.
- Keep site imagery separate under `public/images/`; see `../images/README.md`.
