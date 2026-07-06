# Media uploads

Add your free video and audio files here. The Library page (`/library`) will stream and offer downloads automatically for files registered in `src/content/media.ts`.

## Folders

| Folder | Formats |
|--------|---------|
| `videos/` | `.mp4` (H.264 recommended for broad browser support) |
| `audio/` | `.mp3`, `.m4a`, `.wav` |
| `thumbnails/` | `.jpg` or `.png` poster images for hover previews |

## Add a new item

1. Copy your file into the correct folder above.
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

## Tips

- Keep video files under ~50MB when possible for faster loads.
- Use square or 16:9 thumbnails (~800px wide) for best hover previews.
- File names: use lowercase and hyphens, no spaces.
- Paths in `src/content/media.ts` are public URLs. For example, `public/media/audio/grounding-breath.mp3` is referenced as `/media/audio/grounding-breath.mp3`.

## Troubleshooting

- If a Library row opens but the player shows a browser media error, confirm the `src` path in `archive.items` has a matching file under `public/media/`.
- If hover previews are blank, either add the referenced thumbnail file or remove the `thumbnail` field for that item.
- Empty `audio/`, `videos/`, and `thumbnails/` folders are kept with `.gitkeep` files so the upload locations exist before final media is available.
