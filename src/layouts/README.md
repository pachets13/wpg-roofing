# src/layouts — Page Layouts

Layout wrappers that provide consistent shell (Nav, Footer, meta tags) around page content.

## Layout inventory

| File | Purpose |
|---|---|
| `BaseLayout.astro` | Universal layout: `<head>` with meta/OG tags, Nav, slot for page content, Footer |

## BaseLayout props

```typescript
interface Props {
  title: string;           // <title> tag — unique per page
  description: string;     // <meta name="description"> — unique per page
  ogImage?: string;        // Open Graph image — defaults to site default if not set
  canonicalUrl?: string;   // Canonical URL — defaults to current page URL
}
```

## Usage in a page

```astro
---
import BaseLayout from '../layouts/BaseLayout.astro';
---

<BaseLayout
  title="Shingle Roofing | WPG Roofing"
  description="Premium Shingle Manufacturer certified roofing. Written workmanship warranty on every job."
>
  <!-- page content here -->
</BaseLayout>
```
