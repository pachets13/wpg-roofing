# src/data — Structured Content

> **Note:** JSON data files live in `src/data/`, not here. This `src/content/` folder is reserved for Astro Content Collections (Markdown posts, etc.) if needed in Phase 3. For now it is intentionally empty except for this README.

All site copy and data lives in `src/data/`. Components receive content as props from those files.
To update site content, edit files in `src/data/` — not the component or page files.

## Files (to be created)

| File | What it contains |
|---|---|
| `services.json` | All 6 services: name, slug, short description, full intro, checklists, warranty info |
| `testimonials.json` | All testimonials: name, neighborhood, rating, review text, service type |
| `projects.json` | Project gallery: photo filename, neighborhood label, service type, caption |
| `credentials.json` | Trust badges/credentials: icon, label, short description |
| `stats.json` | Homepage stat counters: label, value (Years in Business, Roofs Completed, etc.) |
| `nav.json` | Navigation structure: label, href, children |
| `site.json` | Global site config: company name, phone, address, hours, email, social links |

## Content schema examples

### services.json
```json
[
  {
    "slug": "shingle-roofing",
    "name": "Shingle Roofing",
    "shortDescription": "Premium Shingle Manufacturer certified. Built for seasonal extremes.",
    "heroHeadline": "Shingle Roofing Built for Your Home",
    "intro": "...",
    "whatsIncluded": [
      "Complete tear-off and debris removal",
      "Deck inspection and repair as needed",
      "..."
    ],
    "warrantyPoints": [...],
    "systemComponents": [...],
    "warningSignsHeadline": "Signs Your Shingle Roof Needs Attention",
    "warningSigns": [...]
  }
]
```

### site.json
```json
{
  "companyName": "WPG Roofing",
  "phone": "555-0100",
  "address": "123 Main Street, Anytown, ST 00000",
  "hours": "Monday–Friday, 8:00 AM – 6:00 PM",
  "tagline": "Built for every season.",
  "social": {
    "facebook": "",
    "instagram": ""
  }
}
```
