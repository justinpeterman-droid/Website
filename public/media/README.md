# Media uploads

Add your free video and audio files here. The site will stream and offer downloads automatically.

The `/library` route reads its catalog from `src/content/media.ts`. Files in this folder are not discovered automatically; every public item needs a matching catalog entry.

## Folders

| Folder | Formats |
|--------|---------|
| `videos/` | `.mp4` (H.264 recommended for broad browser support) |
| `audio/` | `.mp3`, `.m4a`, `.wav` |
| `thumbnails/` | `.jpg` or `.png` poster images for hover previews |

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

The starter catalog currently includes planned examples such as `grounding-breath.mp3` and `identity-reflection.mp4`. Playback and downloads work only after the matching files are added to the paths listed in `src/content/media.ts`.

## Tips

- Keep video files under ~50MB when possible for faster loads.
- Use square or 16:9 thumbnails (~800px wide) for best hover previews.
- File names: use lowercase and hyphens, no spaces.
- Use public-root paths in the catalog, such as `/media/audio/file.mp3`; do not include the `public` prefix.
- If an item opens but does not play, confirm the file exists, the extension matches the `type`, and the filename casing matches exactly.
