# public/ — Static Assets

Files in this folder are served as-is at the root URL (e.g. `public/favicon.ico` → `/favicon.ico`).

## Directory structure

```
public/
├── favicon.ico
├── robots.txt
├── assets/
│   ├── images/
│   │   ├── projects/      ← project gallery photos (from client)
│   │   ├── services/      ← service page hero/section photos
│   │   └── team/          ← team photos (Phase 3)
│   └── logos/
│       ├── wpg-roofing-logo-white.png    ← TODO: provide logo file
│       ├── wpg-roofing-logo-dark.png     ← TODO: provide logo file
│       ├── shingle-cert-logo.png         ← TODO: provide certification logo
│       └── membrane-cert-logo.png        ← TODO: provide certification logo
```

## Image conventions

- **Format:** Convert all photos to WebP. Keep original JPG as fallback.
- **Naming:** lowercase, hyphenated, descriptive. e.g. `riverside-shingle-replacement-01.webp`
- **Sizing:** Hero images: 1920×1080 max. Service cards: 800×600. Project gallery: 800×600.
- **Alt text:** Written in `src/data/projects.json` and `src/data/services.json` — not embedded in filenames.

## Current asset status

Photos are currently placeholders until the client provides actual image files.
