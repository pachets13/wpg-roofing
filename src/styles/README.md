# src/styles — Global Styles

## Files

| File | Purpose |
|---|---|
| `global.css` | CSS reset, base element styles, utility classes |
| `tokens.css` | CSS custom properties (design tokens) — colors, fonts, spacing, breakpoints |

## Design tokens structure (tokens.css)

All values that appear more than once in the codebase live as custom properties here.
Never hardcode a hex color or font size directly in a component — reference a token.

```css
:root {
  /* Colors */
  --color-primary: #211E1C;
  --color-accent: #2E6B4F;
  --color-on-accent: #FFFFFF;
  --color-bg: #FFFFFF;
  --color-bg-alt: #F5F3EF;
  --color-text: #2A2624;
  --color-muted: #E3DFD9;

  /* Typography */
  --font-sans: 'Inter', system-ui, sans-serif;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
  --text-3xl: 1.875rem;
  --text-4xl: 2.25rem;
  --text-5xl: 3rem;

  /* Spacing */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-24: 6rem;

  /* Breakpoints (reference only — use in media queries) */
  /* --bp-sm: 640px */
  /* --bp-md: 768px */
  /* --bp-lg: 1024px */
  /* --bp-xl: 1280px */
}
```

## Mobile-first rule

All styles default to mobile. Use `min-width` media queries to expand layouts for larger screens.

```css
/* ✅ correct */
.services-grid {
  display: grid;
  grid-template-columns: 1fr;
}
@media (min-width: 768px) {
  .services-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* ❌ wrong */
.services-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}
@media (max-width: 767px) {
  .services-grid {
    grid-template-columns: 1fr;
  }
}
```
