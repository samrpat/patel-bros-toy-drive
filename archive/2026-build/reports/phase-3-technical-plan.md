# Patel Brothers' Toy Drive Website — Phase 3 Technical Plan

**11 November 2026 · For review together with the Phase 2 designs · Nothing here has been built**

---

## 1. Summary

- A static website: plain pages generated ahead of time, with no server or database to run, secure, or pay for.
- Built with Astro, hosted on GitHub Pages, measured with Umami. **Total cost: $0.**
- Your only setup task is creating a free Umami account (about two minutes).
- Each year's campaign lives in one data file. Next year you edit that file; nothing is rebuilt.

**One change from Phase 1:** I previously suggested Cloudflare Pages for hosting. Since you asked for the easiest possible setup, I now recommend **GitHub Pages**. You already have it, it is free, and it needs no new account. The trade-off is that there are no private preview links, so you would review the built site in this app's preview pane before launch, the same way you are viewing the mockups.

---

## 2. Technology

| Part | Choice | Why |
|---|---|---|
| Site builder | Astro | Turns reusable components and data files into fast plain HTML. Resizes photos automatically, which fixes last year's 33 MB page. |
| Styling | Plain CSS with shared design tokens (the colours and type from Phase 2) | Nothing extra to learn or maintain. |
| Interactivity | A few small scripts: countdown, copy address, share, photo viewer, analytics | The site works without JavaScript; scripts only add convenience. |
| Fonts | Chewy, League Spartan, Figtree, stored with the site | No request to Google on each visit: faster and more private. |
| Hosting | GitHub Pages | Free, already in use, HTTPS included. |
| Publishing | Automatic: when an approved change is merged, GitHub rebuilds and publishes the site | No manual upload steps. |
| Analytics | Umami Cloud (free tier) | Simple dashboard, no cookies, no consent banner. |

---

## 3. One decision for you: which address?

| Option | Address | Effect |
|---|---|---|
| **A. Reuse last year's repository** (recommended) | `samrpat.github.io/patel-bros-toy-drive` | Any link shared or bookmarked last year keeps working and lands on the new site. Last year's site is preserved in the project history and can be restored at any time. |
| B. New repository | `samrpat.github.io/<new-name>` | A clean start, but last year's address keeps showing the old thank-you page unless redirected. |

Nothing is changed in either repository until you approve the build phase.

---

## 4. How the site is organised

```
toy-drive/
├── src/
│   ├── data/
│   │   ├── site.json             ← which year is current; site-wide settings
│   │   └── campaigns/
│   │       ├── 2026.json         ← this year: dates, methods, locations, partners
│   │       └── 2025.json …       ← past years: totals, photos
│   ├── components/               ← header, donation card, partner strip, FAQ, etc.
│   ├── pages/                    ← home, donate, about, impact
│   ├── assets/                   ← original photos and logos (resized automatically)
│   └── lib/analytics.js          ← the single place all tracking goes through
├── public/                       ← favicon, social preview image, robots.txt
└── docs/                         ← how to update the site; measurement guide
```

### What a campaign file holds

Everything that changes from year to year, in one place:

- Year, edition ("5th"), start date, deadline
- Tagline and headline
- Donation methods: Venmo handle and note text; shipping address; gift-note wording
- Drop-off locations: name, address, hours, notes
- Partners: name, logo, link, role
- Toy guidance and FAQ answers
- Final toy count, once known
- Photos and captions

**To run next year's drive:** copy `2026.json` to `2027.json`, change the details, add photos, and set the current year in `site.json`.

### Before, during, and after the drive

The site reads the dates in the campaign file and switches state by itself:

| State | When | What visitors see |
|---|---|---|
| Active | Up to and including the deadline | Countdown, donation buttons |
| Ended | The day after the deadline | Thank-you message, final count, no donation buttons |

No file swapping, and no need to remember to do it on the day.

---

## 5. Analytics and donation tracking

### One switch between Umami and Google

Every page reports through a single small file, `analytics.js`. Pages say "a visitor opened Venmo"; that file decides where to send it. Changing from Umami to Google Analytics later means changing one setting and adding a Google ID. No page is edited and no event is renamed, so reports stay comparable.

### What is recorded

| Event | When it fires | Funnel step |
|---|---|---|
| Page view | Each page load (automatic) | 1. Arrived |
| `donate_view` | Donation cards scroll into view, or the Donate page loads. Once per page load. | 2. Viewed donation information |
| `method_select` (venmo / dropoff / ship) | Visitor taps a method chip or a card's button | 3. Selected a method |
| `venmo_open` | "Give with Venmo" tapped | 4. Clicked through |
| `directions_click` (which location) | "Directions" tapped | 4. Viewed drop-off instructions |
| `address_copy` | "Copy address" tapped | 4. Viewed shipping instructions |
| `share_click` | "Share this page" tapped | — |

Umami also reports unique visitors, top pages, phone versus desktop, and traffic by day without any extra work.

**Not recorded:** names, emails, payment details, exact location, or anything typed. There are no forms on the site.

**Double-counting:** each event fires once per action, and `donate_view` at most once per page load. Phase 6 testing checks this explicitly.

### Step 5: actual donations

The Venmo button uses this link:

```
https://venmo.com/stephaniepatel499?txn=pay&note=Toy%20Drive%20(web)
```

It opens Venmo with the recipient and the note "Toy Drive (web)" filled in. Payments carrying that note came from the website. The flyer's QR code produces no note, so the two sources stay separate.

A donation log (a simple spreadsheet; I will supply the template) holds the real-world record:

| Date | Method | Amount / toy count | Website note? | Tier |
|---|---|---|---|---|
| | Venmo | $ | Yes | Verified |
| | Venmo | $ | No | Organiser-reported |
| | Shipped | toys | — | Organiser-reported |
| | Drop-off | toys | — | Organiser-reported |

A short guide in `docs/` will explain how to read the funnel and work out conversion: verified website donations ÷ unique visitors, always shown beside raw counts.

**Known limits**

- Donors can edit the note, so the verified count is a minimum.
- Visitors using ad blockers may not be counted. Typically a small share.
- Returning-visitor figures are approximate, because Umami does not use cookies.
- I still need to confirm Umami's free tier includes its funnel report. If not, the per-step event counts give the same information.
- The prefilled Venmo link will be tested on iPhone and Android before launch.

---

## 6. Search and sharing

- A title and description for every page, written to make "toy drive" unmistakable (the grocery chain shares the name).
- A social preview image and text, so a link pasted into Messages, WhatsApp or Facebook shows the photo and headline. This matters more than usual, because shared links are the site's only source of visitors.
- Sitemap, robots file, and event information in the structured format search engines read.

---

## 7. Performance and accessibility targets

| Target | Measure |
|---|---|
| First page load under 1 MB on a phone | Last year: about 33 MB |
| Main content visible in under 2.5 seconds on mobile data | Standard Core Web Vitals threshold |
| Usable by keyboard and screen reader | Semantic headings, labelled buttons, descriptive photo text |
| Text contrast meets WCAG AA | Already checked for the Phase 2 palette |

---

## 8. Security and privacy

- **No server, database, logins or forms**, so there is very little to attack and no donor data to protect.
- **No secrets in the project.** The Umami site ID is public by design. No passwords or keys are stored.
- **No payment handling.** All money moves inside Venmo.
- **Analytics dashboard is private** to your Umami login.
- **A short privacy note** on the site states what is measured.
- **Photos of minors and the home address** are published only on your explicit confirmation (Phase 1, questions 16 and 18).
- The flyer shows no contact email, so none is published unless you provide one.

---

## 9. Room to grow

None of this is built now. The structure simply leaves the door open.

| Future feature | How it would attach |
|---|---|
| Content editor (CMS) | Edits the same campaign files through a friendly form |
| Live progress counter | A "toys so far" field in the campaign file, or a small data feed |
| Private organiser dashboard | A separate, login-protected app reading the donation log and analytics. The public site is unaffected. |
| Locations and partners database | Replaces the lists in the campaign file; pages do not change |
| Year-over-year comparison | Campaign files are already one per year |
| Flyer distribution map | A new page reading its own locations file |
| Custom domain | A setting in GitHub Pages; about $10–15 a year |

---

## 10. Costs

| Item | Cost |
|---|---|
| Astro | $0 |
| GitHub Pages hosting | $0 |
| Umami Cloud free tier | $0 |
| Fonts | $0 |
| **Total** | **$0** |

---

## 11. What I need from you for the build

1. Approval of the Phase 2 design, or changes.
2. Repository choice: reuse last year's (A) or new (B).
3. A free Umami account and the website ID it gives you. This can wait until the site is nearly ready.
4. Answers to the open Phase 1 questions. Anything unanswered is left off the site.

---

## 12. Approval

**What I need you to approve:** the technology in section 2, the address in section 3, the content structure in section 4, and the tracking plan in section 5.

**The next stop would involve:** building the site (Phase 4), wiring up analytics (Phase 5), and testing (Phase 6), then presenting a working preview and a QA report. Nothing is published until you authorise launch.

**I am waiting for your explicit approval before building anything.**
