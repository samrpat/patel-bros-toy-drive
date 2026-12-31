<div align="center">

<img src="docs/images/logo.svg" width="64" alt="">

# Patel Brothers’ Toy Drive

### *Please help us, help others.*

Three brothers. One holiday toy drive. **915 toys in 2026**, our biggest year yet.

[**Visit the website → patelbrostoydrive.org**](https://patelbrostoydrive.org)

<br>

<img src="docs/images/hero.jpg" alt="The three brothers and their cat in front of a wall of donated toys" width="780">

</div>

<br>

## What is this?

Every December, the Patel brothers collect **new, unwrapped toys** and turn them into a **holiday store** for the YMCA of Greater Boston’s Partner Schools, so hundreds of K–8 kids can pick out gifts for their families and make the holidays better.

Friends, family and neighbors help in three ways: **give through Venmo** (every dollar goes to toys, and the brothers do the shopping), **drop off** toys at a local collection point, or **ship** them in. This repository is the website that makes that easy.

<br>

## The drive in pictures

<table>
  <tr>
    <td width="33%"><img src="docs/images/carts.jpg" alt="Shoppers with carts full of toys"><br><sub><b>Shopping.</b> Donations become carts full of toys.</sub></td>
    <td width="33%"><img src="docs/images/sorting.jpg" alt="Volunteers sorting games"><br><sub><b>Sorting.</b> Volunteers sort every toy by hand.</sub></td>
    <td width="33%"><img src="docs/images/crew.jpg" alt="The store crew posing together"><br><sub><b>Delivering.</b> The crew gets it to the kids.</sub></td>
  </tr>
</table>

<br>

## Five years of growth

| Year | Toys collected | |
|:---:|:---|:---|
| **2026** | **915** | Our biggest year so far, and the 5th drive |
| 2025 | 878 | |
| 2023 | 700+ | |
| 2022 | 400+ | |
| 2020 | | Where it started |

<br>

## Our partners

**[YMCA of Greater Boston](https://www.ymca.org)** · **Boston United Volleyball Club** · **Storytime Crafts** · **Hometown Arcade**

<br>

---

## For the next maintainer

The site is small and built to be handed down: a static [Astro](https://astro.build) site with **no server, no database and no hosting cost**. Almost everything you will change each year is a text file, not code.

> **New here? Start with [`docs/handoff.md`](docs/handoff.md)**, then [`docs/updating-each-year.md`](docs/updating-each-year.md).

### Everyday tasks

| I want to… | Edit this |
|---|---|
| Change the deadline, addresses, Venmo handle, partners | `src/data/campaigns/2026.json` |
| Add drop-off hours | `hours` / `instructions` for the location in that file |
| Add toy guidance, the Venmo explanation, the brothers’ story, a contact email | the `content` section of that file |
| Publish past totals and last year’s photos | set the matching item under `confirmed` to `true` |
| Show the final toy count after the drive | `finalToyCount` in that file |
| Turn on analytics | paste the Umami website ID into `src/data/site.json` |
| Replace a photo | swap the file in `src/assets/photos/` (keep the name) |

Anything left as `null` is simply not shown on the public site.

### Running it

```bash
npm ci             # once (Node 24, see .nvmrc)
npm run dev        # preview at http://localhost:4321/ (exactly what the public will see)
npm run build      # the real public site, written to dist/
npm run publish    # build and put it live (updates in a few minutes)
```

The live site is served from the `gh-pages` branch. `main` holds the source. The 2025 site is kept at the tag `2025-site`.

### How the year works

```
 Before the drive        During the drive          After the deadline        Between drives
 ────────────────        ────────────────          ──────────────────        ──────────────
 new campaign file  →    countdown + donate   →    automatic thank-you  →    "thankyou" mode:
 mode: "drive"           buttons on every page     message, toy count        Impact page only
```

### What’s in the repo

| Path | What it is |
|---|---|
| `src/data/` | All the content: campaigns by year, past results, site settings |
| `src/pages/`, `src/components/` | The pages and their building blocks |
| `src/assets/` | Photos and partner logos |
| `docs/` | Handoff notes, yearly checklist, how donations are measured |
| `archive/` | 2026 research, design mockups and flyer (reference only) |
| `scripts/publish.sh` | Builds and publishes to GitHub Pages |

### More

- [`docs/handoff.md`](docs/handoff.md) — how it fits together, and the accounts to check
- [`docs/updating-each-year.md`](docs/updating-each-year.md) — starting next year’s drive
- [`docs/measurement.md`](docs/measurement.md) — what is tracked and how to count real donations
- [`docs/donation-log-template.csv`](docs/donation-log-template.csv) — the donation log
- [`archive/`](archive/) — 2026 research, design mockups and flyer

<br>

<div align="center">
<sub>Made with ♥ by the Patel brothers and friends · Questions: patelbrotherstoydrive@gmail.com</sub>
</div>
