# src/components — Component Catalog

Reusable UI building blocks. One file per concept.

## Component inventory

| File | What it renders | Used on |
|---|---|---|
| `Nav.astro` | Top navigation bar with mobile hamburger | All pages (via BaseLayout) |
| `Footer.astro` | 3-column footer + bottom bar | All pages (via BaseLayout) |
| `HeroSection.astro` | Full-bleed hero: eyebrow, H1, subhead, CTA buttons, hero image | Most pages |
| `TrustBadgeRow.astro` | Horizontal row of credential badges | Homepage hero, service page heroes |
| `ServiceStrip.astro` | 6-service horizontal quick-nav | Homepage |
| `ServiceCard.astro` | Single card: photo, name, 1-line desc, link | Homepage services grid |
| `ChecklistSection.astro` | Headline + icon checklist | Service pages (What's Included, Signs, Warranty) |
| `StatCounter.astro` | Animated scroll-triggered number counter | Homepage |
| `TestimonialCard.astro` | Single review: stars, quote, name, location | Testimonials page + homepage strip |
| `TestimonialsStrip.astro` | 3-card row of testimonials | Homepage, service pages |
| `ProjectGallery.astro` | Masonry/grid of project photos with neighborhood labels | Homepage, service pages |
| `CTABlock.astro` | High-contrast section: headline, subhead, button(s) | Bottom of every page |
| `QuoteForm.astro` | Full quote request form | `/quote` page |
| `CredentialBadge.astro` | Single credential icon + label | TrustBadgeRow |
| `SystemDiagram.astro` | Product system component breakdown (6-panel grid) | Shingle, Flat, Eavestrough pages |

## Conventions

- All components accept content via props — no hardcoded copy inside component files
- Component filenames are PascalCase
- Keep components focused — if a component has more than ~80 lines of markup, consider splitting it
