# Patel Brothers Toy Drive Website — Phase 1 Report

**Discovery, research, and requirements · 11 November 2026 · Status: complete, awaiting approval**

> Updated after reading `Patel Brothers Toy Drive-Flyer.pdf`. Current-year facts below come from the flyer only. Nothing from last year has been carried forward as a current fact.

---

## 1. Summary of findings

1. **Last year's site was a single hand-edited page with no measurement at all.** No analytics tag ever existed in any of the 46 commits, so there is no historical visitor or conversion data to recover.
2. **The biggest conversion problem was speed, not design.** The campaign page loaded about 33 MB of unresized phone photos. On a phone over cellular, most of the page would still be loading when a visitor decided whether to stay.
3. **The donation path had gaps.** The page never said what Venmo money is used for, what kinds of toys are wanted, or whether gifts are tax-deductible. The Venmo QR code is useless to someone already on their phone.
4. **Actual donations can be measured for Venmo, partly for shipped toys, and not for drop-offs.** Venmo payment links can carry a prefilled note, so a website-originated payment can be recognised in the Venmo transaction history. Details in section 7.
5. **Timing is the main risk.** The flyer's deadline is 8 December, 27 days from today. Eight separately gated phases will use up most of that. A compressed schedule is proposed in section 12 for your approval.
6. **The flyer does not mention the website.** It has no web address, and its QR code sits under the Venmo handle, so people who see the flyer will go straight to Venmo and never reach the site. If flyers are not yet printed, adding the website address is the single most valuable change available. See section 7.

---

## 2. This year's flyer

One page, made in Canva. Everything it states:

| Item | From the flyer |
|---|---|
| Name | Patel Brothers' Toy Drive |
| Tagline | "Please help us, help others" |
| Edition | "our 5th toy drive" |
| What is collected | New, unwrapped toys |
| Deadline | "All donations must be received by December 8th" |
| Who benefits | "We will create the best holiday store so YMCA's Partner Schools can make the holidays better for hundreds of K-8 kids" |
| Partners ("with help from") | Storytime Crafts · YMCA of Greater Boston · Hometown Arcade · Boston United Volleyball Club · "...and you!" |
| Partner logos shown | All four |

**Three donation methods**

| Method | Flyer wording | Details |
|---|---|---|
| Drop off | "At one of 3 locations" | 499 Webster St, Needham, MA · Hometown Arcade, 61 Endicott St Building 26A, Norwood, MA · Boston United Volleyball Club, 110 Andrew Ave, Wayland, MA |
| Venmo | "Leave the shopping to us" | @stephaniepatel499, with a QR code |
| Ship | "From an online store directly to us" | Patel Brothers' Toy Drive, 499 Webster St, Needham, MA 02494. "Please add a gift note that indicated it is for 'Patel Brothers' Toy Drive'" |

**Changes from last year's site** (for awareness, not carried over)

- Boston United Volleyball Club is new, as both a partner and a third drop-off location.
- Porch pickup is not on the flyer, so it will not be on the site unless you tell me otherwise.
- No contact email appears on the flyer.
- Deadline is 8 December rather than 7 December.

**What the flyer does not say**

- The year. I am assuming 8 December 2026.
- A start date.
- Drop-off hours, or where at each location to leave toys.
- Toy guidance beyond "new, unwrapped" and "K-8 kids": price range, anything not accepted.
- Any website address.
- Any contact method.
- Each partner's role. Two are evidently drop-off hosts and the YMCA runs the holiday store; Storytime Crafts' role is not stated.
- The date or location of the holiday store.

**Things to check on the flyer itself**

- "Please add a gift note that **indicated** it is for..." should probably read "indicating". The site will use the corrected wording unless you object.
- I have not decoded the QR code. I am assuming it opens the Venmo profile shown above it. Please confirm.

---

## 3. Evaluation of last year's website

**What it was:** one `index.html` with all styling inline, hosted free on GitHub Pages at `samrpat.github.io/patel-bros-toy-drive`. Edited directly in GitHub's web editor. After the drive, the campaign page was renamed to `.index-main.html` and replaced with a thank-you page, which is what is live today.

### Strengths worth keeping

- **Authentic photography.** The three brothers in front of a wall of toys, the "Please / Help Us / Help Others" signs, the carts on shopping day, the YMCA Toy Shop. These are far more persuasive than anything stock and should carry the new design.
- **A real growth story.** Over 400 toys (2022), over 700 (2023), 878 (2025).
- **A concrete distribution story.** Toys go to a "Toy Shop" at the YMCA where staff from partner schools pick for families they know. That answers "where does my donation go?" better than most charity sites manage.
- **Donate button near the top**, and three clear toy-donation options (drop off, ship, porch pickup).
- **The post-campaign thank-you page** with the final number. Good practice; the new site should do this without a manual file swap.

### Weaknesses

| Area | Problem | Effect |
|---|---|---|
| Performance | ~33 MB on the campaign page, ~24 MB on the thank-you page. Photos up to 8064 px wide and 6.7 MB each, shown at 250 px tall. No lazy loading. | Slow on phones; likely the largest single cause of abandonment. |
| Measurement | No analytics, ever. | No way to know whether the site worked. |
| Venmo path | Button opens a personal Venmo profile with no context. Nothing says what the money buys. QR code shown to mobile users who cannot scan their own screen. | Hesitation at the moment of giving. |
| Toy guidance | No age ranges, price guidance, wish list, or "what not to bring". | Donors must guess, or don't bother. |
| Trust | No explanation of who the brothers are, no named contact, no statement on tax-deductibility, partner logos with no explanation of each partner's role. | Looks informal to someone who doesn't know the family. |
| Sharing | No description, no social preview image, no favicon. | A link pasted into a text or Facebook shows a bare URL. |
| Accessibility | Most photos have no alt text; emoji used as heading icons; body text grey on pale blue. | Poor for screen readers and low vision. |
| Visual design | Gradients, glassy cards, hover lifts, continuous snowfall script. | Reads as a template; the snow animation runs forever for no benefit. |
| Maintenance | Everything in one file; images in the repo root; annual changeover done by renaming files. | Error-prone. Evidence: code comments label the 2023 section "2024", and the 2022 section "2023". |
| Privacy | A home street address and a personal Gmail address published in plain text. | Your call, but it should be a deliberate decision. See section 11. |

### Reusable assets (subject to your approval)

- 2020, 2022, 2023 group photos; six 2025 gallery photos; three 2025 progress photos; the sign-holding hero image.
- Partner logos for Storytime Crafts, Hometown Arcade, YMCA of Greater Boston — **only if each is confirmed for this year and has approved logo use.** The Storytime Crafts file is 225 px and too small to reuse.
- Three written reflections from the brothers exist in the code but were commented out. Worth using if you approve them.

### Recoverable analytics

None. GitHub only retains 14 days of repository traffic, and it shows zero. Historical impact figures (toy counts) will be kept, clearly labelled, and kept separate from any measured website data.

---

## 4. Requirements

**Must do**

- Explain within one phone screen what the drive is, who it helps, and how to give.
- Present every confirmed donation method with complete instructions and no more than one tap to act.
- Show the deadline prominently.
- Explain where toys and money go.
- Show past results, labelled by year, separate from current-year progress.
- Load quickly on a phone over cellular.
- Measure the donation funnel and reconcile it against real donation records.
- Switch between "before", "active", and "thank you" states by changing one setting.
- Be reusable next year by editing content, not rebuilding.

**Must not do**

- Publish any date, location, partner, statistic, or donation method you have not confirmed.
- Count a click as a donation.
- Collect donor personal or financial information.

**Visitor groups and what each needs**

| Visitor | Arrives from | Needs |
|---|---|---|
| Individual donor | Flyer QR, text from a friend | Donate in under a minute |
| Family / community member | Social post, school newsletter | Where to drop toys, what to buy, deadline |
| Local business | Direct ask from the brothers | Proof it's legitimate; how to host a box or be listed |
| Potential sponsor / partner | Referral | Track record, who benefits, a contact |
| Cold discovery | Search, community outreach | The whole story, quickly |

---

## 5. Recommended sitemap

Small on purpose. Every extra page is another place to lose a donor.

| Page | Purpose |
|---|---|
| **Home** | What, who, deadline, three donation methods as cards, proof (photo + numbers), partners strip |
| **Donate** (`/donate`) | Full instructions per method. The address to print on flyers and encode in QR codes. |
| **About & FAQ** | The brothers' story, how distribution works, partners and their roles, common questions |
| **Impact** | Year-by-year results and photo gallery |

Partners get a section on About rather than their own page unless the flyer shows enough of them to justify one. A "Get involved" section for businesses can sit on About, linking to a contact method you choose.

---

## 6. Visitor journey and conversion strategy

**Principle:** a visitor from a flyer has already decided to help. The site's job is to not get in the way.

1. **One-screen answer.** Headline, one line on who benefits, deadline, and a single "Donate" button that scrolls to the method cards.
2. **Method cards, not a menu.** Each confirmed method is a card with the action on it: "Open Venmo", "Get drop-off address", "Shop the list". No intermediate page.
3. **Phone-first Venmo.** On a phone, the button opens the Venmo app with the recipient and note prefilled. On desktop, show the QR code, because that is where scanning makes sense.
4. **Say what money does.** "The brothers use every dollar to buy toys" next to the shopping-day photo, if you confirm that is accurate.
5. **Remove guesswork on toys.** Age ranges, price guidance, new and unwrapped, and anything not accepted. I need this from you.
6. **Trust at the decision point.** Final numbers from past years and the YMCA relationship sit directly beside the donation cards, not at the bottom of the page.
7. **Honest tax note.** If gifts go to a personal Venmo account they are almost certainly not tax-deductible. Saying so plainly builds more trust than silence.
8. **Sticky donate button on mobile** so the action is always one tap away while reading.
9. **After the action.** A short thank-you with a "share this" prompt, which is the cheapest source of new visitors.

**Where visitors are likely to drop off, and the response:**

| Drop-off point | Response |
|---|---|
| Page still loading | Page weight target under 1 MB on first load |
| "Is this legit?" | Named people, photos, partner roles, past results |
| "What should I buy?" | Toy guidance and, if confirmed, a wish list |
| Venmo opens to a stranger's profile | Prefilled note and recipient; the site names the account holder beforehand |
| "I'll do it later" | Deadline shown with days remaining |

---

## 7. Measuring actual donations

This is the hardest requirement, so here is exactly what is and is not possible.

### By method

| Method | Can a completed donation be verified? | How |
|---|---|---|
| **Venmo** | **Yes, by reconciliation** | The website's Venmo link prefills a note such as "Toy Drive – web". Venmo's own documentation supports prefilled notes on payment links. Payments arriving with that note came through the site. You or the account holder count them from the Venmo transaction history or its CSV export. |
| **Shipped toys / online purchase** | Partly | If a wish list is used, the list owner sees what was bought and when. It cannot be tied to a specific website visit. Reported as an organiser count. |
| **Physical drop-off** | No | Nothing connects a toy in a box to a website visit. Reported as an organiser toy count only. |

**Limits of the Venmo approach, stated up front:**

- Donors can edit or delete the note, so the web-attributed count is a floor, not an exact figure.
- Venmo offers no automatic notification to a website for a personal account. Reconciliation is a manual step, perhaps five minutes a week.
- The flyer's QR code appears to open Venmo directly, with no note. Those payments will arrive untagged and count as organiser-reported, which keeps them cleanly separate from website-originated ones.
- **The flyer currently gives nobody a reason to visit the website.** The file was created today, so it may not be printed yet. Two options, both your decision: add a short web address as a line of text, or add a second small QR code for the site while leaving the Venmo QR as it is. Either gives the site an audience without adding a step for people who just want to pay.
- I will test the prefilled link on iPhone and Android in Phase 6 before relying on it.

**Not recommended:** a card-payment processor (Stripe, Givebutter, Zeffy) would give fully automatic verification, but it is a new donation method, generally needs a registered organisation, and you have told me not to introduce unconfirmed methods. Noted as a future option only.

### Three tiers, never mixed

| Tier | Meaning | Source |
|---|---|---|
| **Verified** | A payment that arrived carrying the website's note | Venmo history |
| **Organiser-reported** | Toys counted, wish-list items received, Venmo payments without the note | Your donation log |
| **Unverified actions** | Someone tapped a donate button or viewed drop-off instructions | Website analytics |

### The funnel

| Step | Measured by |
|---|---|
| 1. Arrived at site | Analytics |
| 2. Viewed donation information | Analytics (donate section seen, or `/donate` viewed) |
| 3. Selected a method | Analytics event per method |
| 4. Clicked through / viewed instructions | Analytics event (Venmo opened, address revealed, list opened) |
| 5. Completed a donation | Donation log (verified and organiser-reported, kept separate) |

Conversion rate = verified web donations ÷ unique visitors, reported alongside the organiser-reported totals so nobody mistakes one for the other. Average donation amount is reported for Venmo only, because that is the only method with reliable amounts.

### The donation log

A simple spreadsheet you maintain: date, method, amount or toy count, and whether it carried the website note. This is the record that makes step 5 real, and it is structured so a future private dashboard could read it directly.

### Analytics platform

| Option | Cost | Strengths | Weaknesses |
|---|---|---|---|
| **Plausible** (recommended) | About $19/month on the plan that includes funnels; 30-day free trial. Roughly $20–40 per campaign if cancelled afterwards. | Clear one-page dashboard, funnels, no cookies so no consent banner, lightweight. | Not free. Returning-visitor figures are approximate because it does not use cookies. |
| Google Analytics 4 | Free | Most complete, including true new-vs-returning. | Hard to read, uses cookies, hides small numbers in some reports, commonly blocked. |
| Umami Cloud | Free tier, about 100k events/month | Cookieless, free. | I could not confirm that funnels are on the free tier. Would verify in Phase 3. |

Prices are from third-party summaries and need checking against the vendors' own pages in Phase 3.

**The trade-off you need to decide:** you asked for new versus returning visitors. Only cookie-based tools measure that properly. If that number matters to you, GA4 is the choice. If a simple dashboard and no consent banner matter more, Plausible.

---

## 8. Technology and hosting

| Layer | Recommendation | Why |
|---|---|---|
| Site builder | **Astro** (static site generator) | Reusable components, automatic image resizing, produces plain fast HTML. Content for each year lives in data files, so next year is an edit rather than a rebuild. |
| Content | One data file per campaign year (dates, locations, partners, stats) | Single place to update. A CMS or organiser dashboard can later write to the same files or replace them with a database. |
| Hosting | **Cloudflare Pages**, free | Unlimited bandwidth on the free tier, and a private preview link for every change, which suits your approval gates. |
| Source control | New GitHub repository; last year's repo left untouched as an archive | Clean history, old site stays available until you choose to redirect it. |

**Alternatives considered**

- *Plain HTML again:* simplest, but no components and no image pipeline, which is how last year's problems arose.
- *GitHub Pages:* free and already familiar. Fine, but no preview links for approvals.
- *Next.js / a hosted CMS / a database:* more than this site needs today.

**Domain.** Optional, about $10–15 per year. A short address is easier to print on a flyer and looks more credible than `github.io`. One thing to weigh: "Patel Brothers" is also the name of a large US grocery chain, so searches for the name will be crowded and a domain should make "toy drive" unmistakable. I have not checked availability of any name.

---

## 9. Initial visual direction

**What the flyer establishes**

- **Black on white.** The flyer has no brand colour of its own. All colour comes from the photographs, the brothers' marker-drawn signs, and the partner logos.
- **A playful, rounded, hand-drawn headline typeface** for the name, paired with a clean geometric sans-serif for everything else, and the tagline set in wide-spaced capitals.
- **The signs are the identity.** This year's photo of the three brothers holding "Please / Help Us / Help Others" is the hero, with four earlier years of the same pose in a strip beneath it.
- **Three equal columns** for the three ways to give. This maps directly onto three donation cards.

**Direction for the site**

- Keep the flyer's black-and-white base and friendly headline face so the site and flyer are recognisably the same campaign.
- Draw one accent colour from the signs' marker palette and reserve it for donation actions.
- Use the five-years-of-signs strip as a visual timeline. It shows longevity at a glance, which is a trust signal no statistic matches.
- Replace the flyer's emoji icons with simple drawn icons, and avoid snow effects and gradients.
- Partner logos shown at equal visual weight on a neutral background, as on the flyer.

Phase 2 will identify the exact fonts and propose the accent colour. If you have the Canva file's font names, that saves guesswork.

---

## 10. Estimated costs

| Item | One-off | Recurring |
|---|---|---|
| Hosting | $0 | $0 |
| Domain (optional) | — | ~$10–15 / year |
| Analytics | — | $0 (GA4) or ~$20–40 per campaign (Plausible) |
| **Total** | **$0** | **$0 to ~$55 / year** |

Nothing will be purchased without your approval.

---

## 11. Information I need from you

The flyer answered the deadline, methods, locations, and partners. What remains:

**Most urgent**

1. Have flyers been printed or distributed yet? If not, do you want the website address added (section 7)?
2. Does the flyer's QR code open the Venmo profile @stephaniepatel499?
3. Has the drive already started, or is there a start date?

**Donation details**

4. Is the Venmo account holder willing to do a short weekly count of website-tagged payments?
5. Is all Venmo money spent on toys? The flyer says "Leave the shopping to us"; I'd like to state it plainly.
6. Drop-off specifics for each of the three locations: hours, and where to leave toys.
7. Toy guidance: price range and anything not accepted. The flyer gives only "new, unwrapped" and "K-8".
8. Is porch pickup gone this year? It is not on the flyer.
9. Is there an online wish list, or do shippers choose freely?

**Accuracy**

10. Each partner's role in a sentence, particularly Storytime Crafts.
11. Permission from each of the four partners to show their logo and link to them online. The flyer shows all four; I want to confirm that extends to the website.
12. Which years the drive ran. This is the 5th; last year's site showed 2020, 2022, 2023, and 2025.
13. Confirmation of past totals: over 400 (2022), over 700 (2023), 878 (2025). Any figure for 2020 or the other year?
14. Which years the four small sign photos on the flyer are from.
15. "Hundreds of K-8 kids": is there a firmer number from the YMCA you would like to use, or keep the flyer's wording?

**Privacy and consent**

16. The flyer prints 499 Webster St. Confirm you want it on a public, searchable website as well.
17. A contact method for the site. The flyer has none; a dedicated address is safer than a personal one.
18. Approval to reuse last year's photos, which show minors and YMCA staff.
19. Whether the brothers' written reflections from last year can be used.

**Assets**

20. The original photo files from the flyer (this year's sign photo and the four earlier ones) and the partner logos at full resolution. Copies extracted from the PDF will be lower quality.

**Preferences**

21. Custom domain, yes or no.
22. Analytics choice (section 7).

---

## 12. Technical and project risks

| Risk | Severity | Mitigation |
|---|---|---|
| **Schedule.** The deadline is 8 December, 27 days away. Every day before launch is a day the site collects nothing. | High | Compressed schedule below, for your approval. |
| **The flyer does not point to the website.** | High | Add the address to the flyer if still possible; otherwise the site depends on links shared by text, email, and social posts. |
| Venmo prefilled notes behave differently across phones or get edited | Medium | Test on both platforms; treat the count as a floor; keep the organiser log as the full record. |
| Outstanding questions delay the build | Medium | Anything unanswered at launch is left off the site rather than guessed. |
| Name confusion with the grocery chain | Low–medium | Clear page titles, descriptions, and domain. |
| Partner logos or photos used without permission | Medium | Nothing published until you confirm each one. |
| Home address and minors' photos on a public site | Your decision | Flagged in section 11. |
| Small visitor numbers make percentages jumpy | Low | Report raw counts next to every rate. |

### Proposed compressed schedule

The approval gates stay. What changes is that related phases are reviewed together, so there are four stops instead of seven.

| Stop | Contains | You review |
|---|---|---|
| 1 | Phase 1 (this report) | Now |
| 2 | Phases 2 and 3: design and technical plan | One combined review |
| 3 | Phases 4, 5, and 6: build, analytics, and testing | A private preview link plus a QA report |
| 4 | Phase 7: launch | Explicit go-ahead before anything is public |

The aim would be a live site with roughly three weeks of the drive remaining. How fast that goes depends mostly on how quickly reviews and the questions in section 11 come back. If you prefer the original eight separate gates, I will follow them.

---

## 13. Future expansion (noted, not built)

Organiser dashboard, content management, live progress updates, a locations and partners database, volunteer coordination, year-over-year comparisons, and the flyer distribution map. The data-file structure in section 8 is chosen so each can be added without rebuilding the public site.

---

## 14. Approval

**Completed:** flyer review, inspection of last year's repository and live site, asset review, analytics-recovery check, research on hosting, analytics, and donation verification, and the recommendations above.

**What I need you to approve or decide**

- The flyer summary in section 2 is accurate.
- The four-page sitemap.
- The three-tier donation measurement approach, including the Venmo prefilled note.
- Astro on Cloudflare Pages with a new repository.
- Analytics platform.
- Whether to buy a domain.
- Whether to add the website address to the flyer.
- The compressed schedule in section 12, or the original eight gates.

**Decisions recorded 11 November 2026**

| Item | Decision |
|---|---|
| Flyer summary | Confirmed accurate |
| Four-page sitemap | Approved |
| Venmo prefilled-note measurement | Approved |
| Technology and hosting | Owner's priority is lowest cost. Proposed: Astro on Cloudflare Pages, $0. Awaiting confirmation. |
| Analytics | Proposed: a free tool only, $0. Plausible dropped. Awaiting confirmation. |
| Domain | Proposed: none, use the free hosting address, $0. Awaiting confirmation. |
| Website address on the flyer | No |
| Schedule | Compressed four-stop schedule (my reading of the owner's reply; awaiting confirmation) |

Total proposed cost: **$0**.

**Phase 2 would involve:** the design system, homepage and donation-flow mockups for phone and desktop, and interaction specifications, all built from the flyer's branding.

**I am waiting for your explicit approval. No code has been written, the repository has not been modified, and Phase 2 has not been started.**
