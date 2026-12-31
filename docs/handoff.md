# Handoff notes for the next maintainer

Read this first, then `README.md` and `updating-each-year.md`.

## How it fits together

- **Source** lives on `main`. It is an [Astro](https://astro.build) static site, with no server or database.
- **Content is data, not code.** Nearly everything you will change is JSON in `src/data/`: `campaigns/<year>.json` (deadline, locations, partners, copy), `history.json` (past results), `site.json` (current year, `mode`, analytics).
- **Publishing**: `npm run publish` builds the site and pushes `dist/` to the `gh-pages` branch, which GitHub Pages serves at **patelbrostoydrive.org** (see `public/CNAME`). You need push access to this repo. `main` and `gh-pages` are separate; never edit `gh-pages` by hand.
- **Modes**: `"mode": "thankyou"` in `site.json` shows only the thank-you and Impact pages (between drives). `"mode": "drive"` shows the full donation site.
- **Auto behaviour**: the countdown, and the switch to a thank-you message the day after the deadline (US Eastern), need no action.
- A manual-only GitHub Actions workflow (`.github/workflows/deploy.yml`) exists as an alternative to `npm run publish`; it only works if Pages is switched to "GitHub Actions". Ignore it otherwise.

## Setup

Requires Node 24 (`nvm use` reads `.nvmrc`).

```bash
npm ci
npm run dev      # http://localhost:4321/
npm run build    # output in dist/, must finish with no errors
```

## Things outside this repo

Check these exist and who holds them before the next drive:

- **Domain** patelbrostoydrive.org: registrar account and renewal date.
- **GitHub Pages** settings: source is the `gh-pages` branch, custom domain set.
- **Venmo** account that receives donations (handle is in the campaign JSON).
- **Umami** analytics (cloud.umami.is) login; the website ID is in `site.json`. See `measurement.md`.

## Previous years

- 2025's site is kept at the git tag `2025-site`.
- `archive/` holds the research, design mockups and flyer from the 2026 rebuild.
