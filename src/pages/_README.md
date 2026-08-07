# src/pages — Page Routing

In Astro, every `.astro` file in this folder becomes a URL. File name = URL path.

## Page inventory

| File | URL | Phase | Status |
|---|---|---|---|
| `index.astro` | `/` | 1 | Not started |
| `shingle-roofing.astro` | `/shingle-roofing` | 1 | Not started |
| `flat-roofing.astro` | `/flat-roofing` | 1 | Not started |
| `hail-storm.astro` | `/hail-storm` | 1 | Not started |
| `quote.astro` | `/quote` | 1 | Not started |
| `eavestrough.astro` | `/eavestrough` | 2 | Not started |
| `soffit-fascia.astro` | `/soffit-fascia` | 2 | Not started |
| `siding.astro` | `/siding` | 2 | Not started |
| `testimonials.astro` | `/testimonials` | 2 | Not started |
| `why-us.astro` | `/why-us` | 2 | Not started |
| `contact.astro` | `/contact` | 2 | Not started |
| `404.astro` | 404 error page | 1 | Not started |

## Notes

- Page files should import content from `src/content/` not hardcode copy inline
- Each page uses `BaseLayout` from `src/layouts/BaseLayout.astro`
- Page-specific meta (title, description) is passed as props to BaseLayout
