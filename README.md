# assets-vfx-particles

Game VFX and particle effects (explosions, trails, impacts, magic)

## Stats

- **Total assets**: 527
- **License**: CC0-1.0 (all Kenney assets are public domain)
- **Source**: [kenney.nl](https://kenney.nl)

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| Kenney Particle Pack | 193 | CC0-1.0 | [Link](https://kenney.nl/assets/particle-pack) |
| Kenney Pattern Pack Extra | 255 | CC0-1.0 | [Link](https://kenney.nl/assets/pattern-pack-extra) |
| Kenney Smoke Particles | 79 | CC0-1.0 | [Link](https://kenney.nl/assets/smoke-particles) |

## Structure

```
assets-vfx-particles/
├── assets/kenney/    # Organized by source pack
├── previews/         # Pack preview images
├── LICENSES/         # License files per pack
├── manifest.json     # Machine-readable asset index (527 entries)
├── tags.json         # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kenney-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kenney/<pack>/...",
  "source": "Kenney <Pack Name>",
  "sourceUrl": "https://kenney.nl/assets/<pack>",
  "license": "CC0-1.0",
  "tags": [...],
  "fileType": "png|ogg|obj|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero) — public domain, free for any use including commercial, no attribution required. See `LICENSES/` for original license files from each pack.
