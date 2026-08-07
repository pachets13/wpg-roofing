# WPG Roofing

A concept website for a Winnipeg roofing and exterior contractor, built as an unpaid portfolio project by [Pachet Web Design & Automation](https://www.pachetdigital.ca).

**Live:** https://pachets13.github.io/wpg-roofing/
**Case study:** https://www.pachetdigital.ca/work/wpg-roofing-redesign

## About this build

WPG Roofing is a fictional company. The project began as a speculative redesign of a real contractor's site, and every identifying detail was replaced before publishing. Names, phone numbers, and addresses in this repository are invented. Any resemblance to a real business is not intended.

The redesign work was structural. The original site had strong copy and legitimate credentials trapped in a template built on HTML tables, so the goal was a frame that let the existing content do its job.

## Stack

Astro 4, hand-rolled CSS with design tokens, content as JSON in `src/data/`. No CSS framework. Deploys to GitHub Pages from the `gh-pages` branch via `npm run deploy` — pushing to `main` does not publish.

```bash
npm install
npm run dev      # local dev server
npm run build    # production build to dist/
```

## History

This repository carries a single commit by design. The history was squashed to remove the real business details that the earlier commits contained.
