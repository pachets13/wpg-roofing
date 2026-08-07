# CLAUDE.md — WPG Roofing Website Project

> This file is the master navigation guide for Claude Code. Read this first in any new session before touching any file.

---

## Project Overview

**Client:** WPG Roofing
**Goal:** Full build of a modern static website deployable on GitHub Pages.
**Framework:** Astro (static site generator)
**Deployment target:** GitHub Pages

---

## Repository Structure

```
/wpg-roofing/
├── CLAUDE.md                          ← YOU ARE HERE — master routing file
│
├── docs/
│   ├── PRD.md                         ← Product Requirements Document (full build spec)
│   ├── brand.md                       ← Brand voice, color palette, typography, tone rules
│   └── decisions.md                   ← Architectural & design decisions log
│
├── src/
│   ├── pages/                         ← One .astro file per route (maps to site URLs)
│   │   ├── index.astro                ← Homepage (/)
│   │   ├── [slug].astro               ← Dynamic route for all 6 service pages
│   │   ├── quote.astro                ← /quote — free quote form
│   │   ├── contact.astro              ← /contact — address, phone, map
│   │   ├── testimonials.astro         ← /testimonials — review cards
│   │   └── why-us.astro            ← /why-us — differentiators + credentials
│   │
│   ├── components/                    ← Reusable UI components
│   │   ├── Nav.astro                  ← Sticky top nav with mobile hamburger menu + text wordmark
│   │   ├── Footer.astro               ← 3-column footer + bottom bar + text wordmark
│   │   ├── FloatingCallButton.astro   ← Fixed bottom-right call CTA (visible site-wide except /quote)
│   │   ├── TrustBadgeRow.astro        ← Horizontal credentials strip (variant: dark | light)
│   │   ├── CTABlock.astro             ← High-contrast CTA section (headline, subhead, buttons)
│   │   └── ChecklistSection.astro     ← Section with headline + icon checklist (columns: 1 | 2)
│   │
│   ├── layouts/
│   │   └── BaseLayout.astro           ← Page shell — wraps every page with Nav, Footer, head tags
│   │
│   ├── styles/
│   │   ├── global.css                 ← Reset, layout utilities, button classes, checklist classes
│   │   └── tokens.css                 ← CSS custom properties — colors, spacing, typography, shadows
│   │
│   └── data/                          ← All site content lives here as JSON — edit here, not in components
│       ├── site.json                  ← Phone, address, hours, formspreeId, social links
│       ├── services.json              ← All 6 service page data (slug, copy, sections)
│       ├── testimonials.json          ← Review cards (⚠ currently placeholder TODOs — needs real content)
│       ├── credentials.json           ← Certification badges for why-us page
│       ├── stats.json                 ← Stat counter values (years, roofs, reviews, rating)
│       └── projects.json              ← Project gallery items (⚠ image files are TODO placeholders)
│
└── public/
    └── assets/
        ├── logos/                     ← Certification logos (⚠ not yet present — referenced in service pages)
        └── images/                    ← Hero and project photos (Pexels placeholders in place; swap for real photos)
```

---

## Key Files to Know

| File | Why it matters |
|---|---|
| `docs/PRD.md` | Full feature scope, page specs, success criteria |
| `docs/brand.md` | Brand voice, colors, typography — read before writing any copy or CSS |
| `src/data/services.json` | All service page copy — the dynamic route reads from here. Do not hardcode service copy in pages. |
| `src/data/site.json` | Phone, address, hours, Formspree ID — single source of truth for contact info |
| `src/styles/tokens.css` | All CSS variables — use these, never introduce raw hex values or magic numbers |

---

## Development Principles

1. **Content lives in `src/data/`** — All copy and structured data is in JSON files here. Components receive content as props. Never hardcode service copy inside page or component files.
2. **One component per concept** — Nav, Footer, TrustBadgeRow, CTABlock, ChecklistSection are separate files. Don't duplicate their logic inline.
3. **Mobile-first CSS** — Base styles for mobile, `@media (min-width: 768px)` for tablet, `@media (min-width: 1024px)` for desktop. Match breakpoints used in `Nav.astro`.
4. **No JS unless needed** — Astro ships zero client JS by default. The only JS in the project is the stat counter animation (`index.astro`) and mobile menu toggle (`Nav.astro`). Don't add more without a clear reason.
5. **GitHub Pages routing** — All internal links use root-relative paths (e.g. `/quote`, `/why-us`). Do not use relative paths like `../quote`.
6. **Use existing CSS tokens** — All colors, spacing, radii, and shadows are defined in `tokens.css`. Never introduce new hex values. If a token is missing, flag it — don't invent one.
7. **Section comment banners** — Use the `<!-- ═══ SECTION NAME ═══ -->` format between major sections, matching `index.astro`.

---

## Pages & Routes

| URL | File | Status |
|---|---|---|
| `/` | `src/pages/index.astro` | ✅ Built |
| `/shingle-roofing` | `src/pages/[slug].astro` | ✅ Built |
| `/flat-roofing` | `src/pages/[slug].astro` | ✅ Built |
| `/eavestrough` | `src/pages/[slug].astro` | ✅ Built |
| `/soffit-fascia` | `src/pages/[slug].astro` | ✅ Built |
| `/siding` | `src/pages/[slug].astro` | ✅ Built |
| `/hail-storm` | `src/pages/[slug].astro` | ✅ Built |
| `/quote` | `src/pages/quote.astro` | ✅ Built |
| `/contact` | `src/pages/contact.astro` | ✅ Built |
| `/testimonials` | `src/pages/testimonials.astro` | ✅ Built |
| `/why-us` | `src/pages/why-us.astro` | ✅ Built |

The service pages are generated via `getStaticPaths()` in `[slug].astro`, which reads all entries from `src/data/services.json`. Adding a new service requires only a new entry in that JSON file — no new page file needed.

---

## Components Reference

| Component | Props | Notes |
|---|---|---|
| `BaseLayout` | `title`, `description`, `ogImage?`, `canonicalUrl?` | Wraps every page. Renders Nav + Footer + FloatingCallButton automatically — don't add them manually. |
| `FloatingCallButton` | _(none)_ | Fixed bottom-right call button. Reads phone from `site.json`. Hidden on `/quote` via BaseLayout logic. |
| `TrustBadgeRow` | `variant: 'dark' \| 'light'`, `compact?: boolean` | Dark variant for use on hero sections; light for use on white/alt backgrounds. |
| `CTABlock` | `headline?`, `subhead?`, `primaryLabel?`, `primaryHref?`, `dark?: boolean` | All props have sensible defaults. |
| `ChecklistSection` | `headline`, `items: string[]`, `intro?`, `columns?: 1 \| 2`, `background?: 'white' \| 'alt'` | Items render with ✓ icons. No ✗ variant yet — Phase 2. |

---

## Known TODOs (Content Gaps Requiring Client Input)

| Item | File | Notes |
|---|---|---|
| Real testimonial text | `src/data/testimonials.json` | All 3 entries are placeholder text. Need 10–15 real reviews from Google. |
| Formspree ID | `src/data/site.json` → `formspreeId` | Currently `"TODO_REPLACE_WITH_FORMSPREE_ID"`. Quote form won't submit until replaced. |
| Real hero/project photos | `public/assets/images/` | Pexels placeholders are in place. Swap for actual job-site photos when available. |
| Certification logos | `public/assets/logos/` | Certification logos referenced in service pages but not present in `public/assets/logos/`. |
| Social media links | `src/data/site.json` → `social` | Facebook and Instagram are empty strings. Footer social icons won't render until populated. |
| Google review URL | `src/pages/testimonials.astro` | Currently set to `"#"` — replace with real Google review link when available. |

---

## Current Build Status

**Phase 1 — Complete ✅**
- All 11 pages built and serving (no 404s)
- All nav links resolve
- `npm run build` passes cleanly
- Site rebranded to WPG Roofing (fictional portfolio company) — copy, routes, and
  asset filenames. Enforced by `npm run build`; see *Anonymity gate* below
- Nav and Footer use text wordmark — no logo image dependency
- FloatingCallButton wired into BaseLayout (visible site-wide except `/quote`)
- Hero and project photos replaced with Pexels placeholders

**Blocked on client content:**
- Real testimonials (needed for testimonials page and homepage strip)
- Real job-site photos (Pexels placeholders in place as stand-ins)
- Formspree ID (needed to activate quote form submissions)
- Social media URLs (footer social icons hidden until populated)
- Google review link (testimonials page "Leave a Review" button points to `"#"`)

**Up next (no blockers):**
- Replace Formspree ID once account is set up
- Swap Pexels placeholder photos for real job-site images

**Phase 2 — Not started**
See `docs/PRD.md` → Section 6 for full Phase 2 scope (standalone gallery page, FAQ, blog, etc.)

---

## Running the Project

```bash
npm install
npm run dev        # local dev server at localhost:4321
npm run build      # production build into /dist
npm run preview    # preview production build locally
npm run deploy     # build + publish to the gh-pages branch
```

### ⚠️ Deploy — pushing to `main` does NOT update the live site

The live site is served from the `gh-pages` branch. Publishing is always a
deliberate second step:

```bash
git push origin main     # source only — the live site does not change
npm run deploy           # build + publish (scripts/deploy.sh)
```

This replaced a GitHub Actions workflow on 2026-08-06. All three published
concept sites now deploy the same way, so there is no per-repo model to
remember. The change was forced by an Actions major outage during which
neither Actions-based site could ship, while the branch-based one deployed
fine.

`dist/.nojekyll` is load-bearing — branch-based Pages runs Jekyll over the
branch and hard-fails without it. It comes from `public/.nojekyll`; the deploy
script refuses to run if it is missing.

Pages takes 1–2 minutes. Verify the **live bundle hash**, not the command's
exit code.
