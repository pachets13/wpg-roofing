# Product Requirements Document
## WPG Roofing — Website Build

**Version:** 1.0
**Date:** 2026-04-15
**Owner:** Shawn Pachet
**Status:** Draft — pending client review

---

## 1. Problem Statement

The goal is to build a modern static website for WPG Roofing: clean design, complete content, fast load, GitHub Pages hosted, and structured so it's easy to maintain and extend over time.

Key requirements:
- **Trust signals prominently placed:** Stat counters animate correctly. Testimonials are on-page with real content.
- **All pages complete:** No empty or stub pages in the nav.
- **Conversion-focused:** Multiple clear paths to contact (form, phone).
- **SEO-ready:** Proper meta tags, canonical URLs, semantic HTML.
- **Platform:** GitHub Pages (free static hosting).

---

## 2. Users

### Primary user: Local homeowner
- Age 30–65, homeowner, triggered by an immediate problem (leak, storm damage, aging roof) or planning a renovation
- Comparing 2–4 local contractors
- Key questions: "Are these people trustworthy?", "Are they qualified?", "What will it cost and what do I get?"
- Device: Mobile-first. Majority of local contractor searches happen on phone.

### Secondary user: Property manager / commercial buyer
- Managing multiple properties, possibly residential + commercial
- Needs flat roofing and/or eavestrough at scale
- Key question: "Are they insured for commercial work?" (yes — $5M liability)

### Admin user: WPG Roofing staff / site maintainer
- Updates content by editing files in this repo
- Not a developer — content edits should be obvious (change text in a JSON or MD file, not hunt through components)

---

## 3. Goals & Success Criteria

| Goal | Metric | Target |
|---|---|---|
| Increase quote form submissions | Form submissions / month | Baseline TBD post-launch |
| Improve mobile experience | Google PageSpeed mobile score | ≥ 90 |
| Fix broken trust signals | Stat counter animation works, testimonials on-page | 100% functional at launch |
| Complete all pages | No empty or stub pages in nav | 0 empty pages at launch |
| Improve SEO surface | Pages indexed, core keywords ranking | Track via Google Search Console |
| Reduce bounce rate on homepage | Bounce rate | < 55% |

---

## 4. Sitemap & Page Specifications

### Navigation structure (proposed)

```
HOME
├── About (The WPG Advantage)
├── Services
│   ├── Shingle Roofing
│   ├── Flat Roofing
│   ├── Eavestrough
│   ├── Soffit & Fascia
│   ├── Siding
│   └── Hail & Storm Claims
├── Projects (Gallery)
├── Testimonials
└── GET FREE QUOTE  ← primary CTA nav item, styled as button
```

**Note:** Projects and Testimonials may start as sections on the homepage rather than standalone pages in Phase 1, promoted to their own pages in Phase 2 when content warrants it.

---

### 4.1 Homepage

**URL:** `/`
**Priority:** P0 — most important page on the site.

**Sections (in order):**

1. **Hero**
   - Eyebrow: "SINCE 2015 · YOUR TOP-RATED EXTERIOR TEAM"
   - H1: "Your #1 Exterior Specialists"
   - Subhead: 2-sentence pitch covering climate toughness + written warranty
   - Primary CTA: "Get My Free Quote →" → `/quote`
   - Secondary CTA: "Call or Text: 555-0100"
   - Background: Full-bleed hero image (quality roof photo — placeholder for real photo)
   - Trust badge row below CTA: 4.9 Google ⭐ | $5M Insured | Shingle Certified | Fully Insured | Safety Certified

2. **Service strip**
   - Horizontal scrollable row (mobile) / 6-column grid (desktop)
   - Items: Shingle Roofing | Flat Roofing | Eavestrough | Soffit & Fascia | Siding | Hail Claims
   - Each links to its service page

3. **About / Why WPG**
   - Short brand story: local, 10+ years, craftsman not franchise
   - Three pillar icons: Honesty | Climate-Built | Written Warranty
   - Stat counters (animated on scroll): Years in Business / Roofs Completed / Google Reviews / Star Rating
   - **Requirements:** Counters must be populated with real numbers and animate correctly.

4. **Services Grid**
   - 2×3 grid (desktop), 1-column stack (mobile)
   - Each card: service photo, service name, 1-sentence description, "Learn More →" link
   - Services: Shingle, Flat, Eavestrough, Soffit & Fascia, Siding, Hail & Storm

5. **Testimonials strip**
   - 3 featured reviews shown inline on homepage (actual text, not just a Google redirect)
   - Star rating visual
   - "See All Reviews →" link → `/testimonials`
   - **Requirements:** Real testimonial text must be entered here.

6. **Recent Projects**
   - Photo grid — 6 photos with neighborhood labels (Riverside, Oakwood, etc.)
   - "View All Projects →" link (Phase 2 — full gallery page)

7. **Final CTA block**
   - Headline: "Ready to Get Started?"
   - Subhead: free quote pitch, no pressure
   - Button: "Get My Free Quote →" + phone/text link

8. **Footer**
   - Column 1: Logo + brand blurb + credentials list
   - Column 2: Services links + Company links
   - Column 3: Address, Phone, Hours, Social links
   - Bottom bar: © WPG Roofing | tagline

---

### 4.2 Shingle Roofing

**URL:** `/shingle-roofing`
**Priority:** P0 — highest traffic service page.

1. Hero with trust checkmarks (Since 2015, Fully Insured, Licensed & Insured, Written Warranty)
2. Intro paragraph (Premium Shingle Manufacturer certification, local climate)
3. "What's Included" — 8-item checklist component
4. Premium Shingle Manufacturer Certified section — certification explanation + logo
5. 4-Star Manufacturer Warranty — 6-item checklist component
6. Premium Roof System — 6-component breakdown (name + description)
7. "Signs Your Roof Needs Attention" — 8-item checklist + no-pressure assessment pitch
8. Testimonials strip (3 reviews)
9. Recent Projects — photo grid
10. Final CTA block

---

### 4.3 Flat Roofing

**URL:** `/flat-roofing`
**Priority:** P0

Mirror the Shingle Roofing structure with membrane applicator content.

Sections same as Shingle Roofing pattern, adapted for flat:
- Authorized Membrane Applicator section
- Manufacturer warranty section
- System component breakdown
- Residential & Commercial capabilities note (cite $5M liability for commercial)

---

### 4.4 Eavestrough

**URL:** `/eavestrough`
**Priority:** P1

Upsell structure for the Premium Continuous Hanger System should be preserved prominently.

---

### 4.5 Soffit & Fascia

**URL:** `/soffit-fascia`
**Priority:** P1 — needs full rebuild from the wall-of-text format.

1. Hero with trust checkmarks
2. Intro paragraph
3. "What's Included" checklist
4. Product options (aluminum soffit/fascia options)
5. Why it matters (ventilation, ice dam prevention, curb appeal)
6. Warranty section
7. Project gallery
8. Final CTA block

---

### 4.6 Siding

**URL:** `/siding`
**Priority:** P1 — needs full rebuild from the wall-of-text format.

Two product lines to feature:
1. Premium Fiber Cement Siding — section with features (longevity, fire resistance, storm resistance, eco-friendly)
2. Vinyl Siding — section with features (durability, insulation, maintenance-free, cost-effective)

Add:
- "What's Included" checklist
- Warranty section
- Project gallery
- Structured CTAs

---

### 4.7 Hail & Storm Claims

**URL:** `/hail-storm`
**Priority:** P0 — high-intent lead category.

1. Hero — "Storm or Hail Damage? We've Got You Covered."
   - Urgency without panic tone
   - CTA: "Get a Free Damage Assessment →"
2. "Here's How We Help" — step-by-step process:
   - Step 1: Free no-obligation roof inspection
   - Step 2: We document all damage with photos
   - Step 3: We support your insurance claim with our report
   - Step 4: We complete the repair or replacement
3. Insurance claim support — explain that WPG Roofing works with (not for) insurance companies
4. Why timing matters — the urgency case for acting quickly after a storm
5. Final CTA — prominent, urgent tone

---

### 4.8 Testimonials

**URL:** `/testimonials`
**Priority:** P1

1. Page hero
2. **Minimum 10 testimonials displayed on-page** as structured cards (name, neighborhood, star rating, review text)
3. Google review CTA (secondary)
4. Filtering by service type (Phase 2 enhancement)

**Requirements:** Testimonial content to be provided by client.

---

### 4.9 The WPG Advantage

**URL:** `/why-us`
**Priority:** P2

1. Hero
2. 6 differentiators grid:
   - We Tell You the Truth
   - Written Warranty on Every Job
   - Certified, Insured & Fully Covered
   - We Finish On Time
   - You Speak to Someone Who Knows the Business (not a call centre)
   - No Job Too Big or Too Small
3. Certifications & Credentials section
4. Final CTA

---

### 4.10 Get Free Quote

**URL:** `/quote`
**Priority:** P0 — primary conversion page.

Form fields:
- Name (required)
- Phone (required)
- Email (required)
- Service type (dropdown: Shingle Roofing / Flat Roofing / Eavestrough / Soffit & Fascia / Siding / Hail & Storm / Not Sure)
- Home address / general area
- Message / describe your project (optional)
- How did you hear about us? (optional — analytics value)
- Submit button: "Send My Request →"

**Requirements:**
- Form handled by Formspree or similar static-friendly service (no backend required)
- Submissions send email notification to WPG Roofing's email address
- Success state: clear confirmation message ("We'll be in touch within one business day")
- No redirects to external pages on submit

---

### 4.11 Contact

**URL:** `/contact`
**Priority:** P1

- Address with embedded map
- Phone / text
- Business hours
- Email (if client is willing to publish it — confirm)
- Links to social profiles

---

## 5. Design Specifications

### Design principles

1. **Mobile-first** — 50%+ of contractor site visits are on mobile. Design for the phone, then expand to desktop.
2. **Clarity over cleverness** — homeowners don't want to figure out where things are. Navigation, CTAs, and contact info should be obvious immediately.
3. **Trust is the conversion** — the primary job of every page is to build trust. Credentials, warranties, photos of real work, and real testimonials should be prominent and impossible to miss.
4. **Speed** — Google PageSpeed ≥ 90 on mobile. Optimize all images. Astro's zero-JS default is an advantage here.
5. **Accessibility** — WCAG 2.1 AA minimum. Proper contrast ratios, semantic HTML, keyboard navigation.

### Layout patterns

- **Hero:** Full-bleed photo background, dark overlay, white text, centered or left-aligned content block
- **Trust badge row:** Horizontal strip of icon + short credential label, subtle background (dark or light)
- **Service cards:** Photo thumbnail, service name, 1-sentence description, arrow link
- **Checklist sections:** Icon checkmarks (✓ in brand red), item text, clean vertical list
- **CTA blocks:** High-contrast background (brand red or near-black), white headline, white button with border
- **Testimonial cards:** Quote text, stars, name + neighborhood

### Component inventory (required for Phase 1)

| Component | Purpose |
|---|---|
| `Nav` | Top navigation with mobile hamburger menu |
| `Footer` | 3-column footer + bottom bar |
| `HeroSection` | Full-bleed hero with eyebrow, H1, subhead, CTA |
| `TrustBadgeRow` | Horizontal strip of trust credentials |
| `ServiceStrip` | 6-service horizontal quick-nav |
| `ServiceCard` | Service grid card (photo, name, description, link) |
| `ChecklistSection` | Section with headline + icon checklist items |
| `StatCounter` | Animated number counter on scroll |
| `TestimonialCard` | Individual review card |
| `TestimonialsStrip` | Row of 3 testimonial cards |
| `ProjectGallery` | Photo grid with neighborhood labels |
| `CTABlock` | High-contrast CTA section with headline + button |
| `QuoteForm` | Full quote request form |
| `CredentialBadge` | Individual credential icon + label |

---

## 6. Phased Build Plan

### Phase 1 — Foundation & Core Pages (Current focus)

**Goal:** Deployable site with all P0 pages complete, correct, and on-brand.

- [ ] Project scaffold (Astro, GitHub repo, GitHub Actions deployment)
- [ ] Base layout (Nav, Footer)
- [ ] Design tokens (colors, typography, spacing in CSS custom properties)
- [ ] Homepage (all sections)
- [ ] Shingle Roofing page
- [ ] Flat Roofing page
- [ ] Hail & Storm page
- [ ] Get Free Quote page (form with Formspree)
- [ ] All shared components built and tested

---

### Phase 2 — Remaining Service Pages & Content

- [ ] Eavestrough page (rebuild in new template)
- [ ] Soffit & Fascia page (full rebuild to match Shingle/Flat depth)
- [ ] Siding page (full rebuild)
- [ ] Testimonials page (with real testimonial content)
- [ ] The WPG Advantage page
- [ ] Contact page
- [ ] Standalone project gallery page

---

### Phase 3 — Growth & SEO

- [ ] FAQ page
- [ ] Service area pages
- [ ] Blog (manual post creation via Markdown files in `src/content/blog/`)
- [ ] Team page
- [ ] Financing page (if applicable)
- [ ] Google Analytics / Search Console integration
- [ ] Structured data / schema markup for local business SEO

---

### Phase 4 — Conversion Optimization

- [ ] Live chat widget (if desired)
- [ ] SMS opt-in
- [ ] Calendar booking integration
- [ ] Progressive lead capture (multi-step form)
- [ ] A/B test headline variants

---

## 7. Content Requirements

### Content to create or migrate
- All service page copy (Shingle, Flat, Eavestrough, Siding, Soffit & Fascia, Hail & Storm)
- All trust credentials and certifications
- Footer content (address, hours, phone)
- Contact info

### Content gaps requiring client input
1. **Testimonial text** — pull from Google Reviews or ask client to provide 10–15 favorites
2. **Real project photo files** — provide image files for the project gallery
3. **Stat counter numbers** — confirm "Roofs Completed" and "Google Reviews" count
4. **Email address** — decide whether to display on Contact page
5. **Social profiles** — footer links to social; confirm which platforms are active
6. **Google review link** — replace the `#` placeholder in testimonials.astro with the real URL

---

## 8. Technical Requirements

### Hosting & Deployment
- **Host:** GitHub Pages (free, static)
- **Deployment:** Automated via GitHub Actions on push to `main`
- **Domain:** Custom domain pointed to GitHub Pages via DNS

### Performance
- Lighthouse Performance score ≥ 90 on mobile
- All images served as WebP with appropriate srcset
- No render-blocking resources
- Fonts loaded with `font-display: swap`

### SEO
- Unique `<title>` and `<meta description>` on every page
- Canonical URLs set
- Open Graph tags for social sharing
- `robots.txt` and `sitemap.xml` generated by Astro
- Local business schema markup (Phase 3)

### Accessibility
- WCAG 2.1 AA compliance
- All images have descriptive alt text
- Color contrast ratio ≥ 4.5:1 for body text
- Focus states visible on all interactive elements
- Skip-to-content link

### Analytics
- Google Analytics 4 (Phase 3, or earlier if client wants baseline data from day 1)

### Form handling
- Formspree (or Netlify Forms if hosted on Netlify instead of GitHub Pages)
- Spam protection: honeypot field
- Email notification on every submission

---

## 9. Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | What are the actual stat counter numbers (Roofs Completed, Google Review count)? | Client | Open |
| 2 | Can client provide project photo files? | Client | Open |
| 3 | What Google reviews should be featured as on-page testimonials? | Client | Open |
| 4 | Should the email address be published on the Contact page? | Client | Open |
| 5 | Which social platforms are active (Facebook? Instagram? Other)? | Client | Open |
| 6 | Is Formspree acceptable for form submissions, or does client have a preferred tool? | Client | Open |
| 7 | Custom domain confirmed? Any DNS access issues? | Client | Open |
| 8 | Approve color palette and typography (from brand.md) before build begins | Client + Shawn | Open |
