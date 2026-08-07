# Decisions Log — WPG Roofing Website Build

> Running log of architectural and design decisions made during this project. Add new entries at the top with a date.

---

## 2026-04-13 — Initial decisions

### Framework: Astro (not plain React, not Weebly)
**Decision:** Use Astro as the static site generator.
**Rationale:** This is a content/marketing site — it doesn't need client-side state or a SPA framework. Astro ships zero JS by default (fast load times, good Lighthouse scores), uses a React-like component syntax that's easy to learn, supports Markdown/JSON content files, and has a first-class GitHub Pages deployment workflow. React can be added later for interactive components (e.g. a quote form) without rearchitecting the site.

### Deployment: GitHub Pages
**Decision:** Deploy via GitHub Pages using the official Astro GitHub Actions workflow.
**Rationale:** Client wants GitHub-hosted, free, no server management. Static export is fully supported by Astro.

### Content approach: Code-edited, no CMS (Phase 1)
**Decision:** All content lives in `src/content/` as JSON or Markdown files, edited directly in code. No CMS or admin panel in Phase 1.
**Rationale:** Keeps the stack minimal for launch. A headless CMS (Contentful, Sanity, etc.) or Astro's built-in Content Collections can be layered on later without rearchitecting components, since content is already decoupled from markup.

### Quote form: Static form with Netlify Forms or Formspree (Phase 1)
**Decision:** Use a third-party form service rather than building a backend.
**Rationale:** No server = no backend form handler. Formspree and Netlify Forms both work with static GitHub Pages sites and provide email notification on submission. Free tiers are sufficient for a small contractor.

---

---

## 2026-04-13 — Stat counter values confirmed

| Stat | Value | Source |
|---|---|---|
| Years in Business | 10 | Confirmed (founded 2015) |
| Roofs Completed | 1,500 | Confirmed by client |
| Google Reviews | 100 | Confirmed by client |
| Star Rating | **4.9** | Confirmed by client |

**Decision:** Use **4.9** in the trust badge and stat counter.
**Rationale:** Accurate, credible, and reflects well-earned reputation. Displaying real numbers builds more trust than rounded claims.

---

*Add new decisions above this line*
