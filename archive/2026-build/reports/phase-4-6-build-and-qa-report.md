# Patel Brothers' Toy Drive Website — Build and QA Report

**Phases 4, 5 and 6 · 11 November 2026 · Nothing has been published**

The site is built and running locally in the `site/` folder. Last year's repository and live site are untouched.

---

## 1. What was built

| Page | Contents |
|---|---|
| Home | Headline, this year's sign photo, three donation cards, five-years photo strip, "where your gift goes", numbers, partner logos with "…and you!" beneath them |
| Donate | Full instructions for Venmo, Drop off and Ship; QR code on desktop only; share button |
| About & FAQ | The drive, partner roles, questions, privacy note |
| Impact | Sign photos by year; past results and gallery (held back, see section 3) |
| Not found | A friendly page for bad links |

Also in place: automatic countdown, automatic switch to a thank-you version after 8 December, social sharing preview image, sitemap, and guides for yearly updates and donation measurement.

**Decisions I took as approved with the design:** Venmo listed first, and the address set to last year's (`samrpat.github.io/patel-bros-toy-drive`). The address is one setting and can be changed before launch.

---

## 2. Test results

Tested in this app's built-in browser (Chromium) at phone size (375 px) and desktop size (1280 px).

| Check | Result | Notes |
|---|---|---|
| Site builds without errors | Pass | 5 pages |
| Phone layout, all four pages | Pass | No sideways scrolling on any page |
| Desktop layout | Pass | Home and Donate checked by screenshot; About and Impact checked at phone size only |
| Internal links | Pass | Automated check, none broken |
| Images load | Pass | No broken images; every image has descriptive text |
| Venmo link | Pass (format) | `venmo.com/stephaniepatel499?txn=pay&note=Toy Drive (web)`. **Not tested in the Venmo app.** |
| Directions links | Pass (format) | Open a maps search for each address. Not tapped through on a phone. |
| Copy address | Pass | Event fires. The copy itself needs checking on a real phone. |
| Countdown | Pass | Shows "27 days left" today |
| After-deadline version | Pass | With the test switch on, no donate button or Venmo link remains visible |
| Photo viewer | Pass | Opens with photo and caption. Arrow keys not tested. |
| Unconfirmed content hidden from public build | Pass | No yellow tags, past totals or last year's photos in the public version |
| Search engine settings | Pass | Sitemap lists 4 pages; review builds are blocked from search |
| Buttons and links have readable names | Pass | Checked on the Donate page |

### Page weight

| | Last year | Now |
|---|---|---|
| Home page, first load on a phone | about 33 MB | about 0.14 MB |

Hero photo 55 KB, fonts 53 KB, page and styles 31 KB. Other photos load only as you scroll to them.

### Analytics events

| Event | Result |
|---|---|
| `donate_view` fires when the donation cards are reached | Pass |
| `donate_view` fires only once per page load, even after scrolling away and back | Pass |
| `venmo_open`, `directions_click`, `address_copy`, `method_select` each fire once per tap, with the right method and location | Pass |
| Nothing is sent anywhere yet | Expected. No Umami ID has been added. |

**One fault found and fixed:** on the Donate page `donate_view` did not fire on phones, because the trigger was attached to a block taller than the screen. It now fires when the page heading is seen. Retested on desktop; I did not re-run it at phone size after the fix.

---

## 3. Held back until you confirm

These exist in the project but are switched off in the public version. Each turns on with one setting.

| Item | Where it would appear |
|---|---|
| Past totals (878 in 2025, 700+ in 2023, 400+ in 2022) and the 2020 entry | Home numbers, Impact page |
| Last year's photos (shopping, toy wall, YMCA store, sorting, drop-off, set-up) | Home, About, Impact gallery |
| The YMCA role sentence | About |

These are simply missing, and their spots stay empty until you give me the text:

- Drop-off hours and where to leave toys, for each location
- Toy price range and anything not accepted
- What Venmo money is spent on
- Tax-deductibility statement
- The brothers' story
- Storytime Crafts' role
- A contact method
- How a business or group can help
- Partner website links
- Year labels for the four earlier sign photos

**Effect today:** with everything above still off, the public Impact page shows only the five sign photos, and "Where your gift goes" is text without pictures. The site works, but it is noticeably stronger once the photos and totals are approved.

---

## 4. Not tested

| Not tested | Why | When |
|---|---|---|
| Real iPhone and Android phones | I only have a desktop browser at phone size | Before launch, by you, on the preview |
| Venmo link opening the app with the note filled in | Needs a phone with Venmo | Before launch. This is the most important check. |
| Safari and Firefox | Not available here | Before launch |
| Live analytics in Umami, and whether its free tier includes the funnel report | No account yet | When you create the account |
| The published address | Nothing is published | Phase 7 |
| Screen-reader walkthrough | Not available here | Structure is in place; untested by ear |
| Share button and photo-viewer keyboard controls | Not exercised | Before launch |
| Verified donation counting | Needs real payments | First week of the drive |

---

## 5. Notes

- Partner logos were lifted from the flyer PDF and are small. They look acceptable but would be sharper from the original files.
- The four earlier sign photos are also flyer extracts, at lower resolution than this year's.
- Adding `?state=ended` to any page address previews the after-drive version. It is harmless on the live site but I can remove it if you prefer.
- I started local version history in `site/` and staged the files. Nothing is committed or pushed.

---

## 6. What I need from you

1. **Look at the site** in the preview pane, on Home, Donate, About and Impact.
2. **Confirm or reject the held-back items** in section 3.
3. **Send the missing text** you want included. Anything you skip stays off.
4. **Create the Umami account** and send me the website ID.
5. **Confirm the address:** reuse last year's, or a new one.

## 7. Next stop: launch (Phase 7)

Publishing to GitHub Pages, checking the live address on real phones, confirming the Venmo link and analytics, and handing over the update instructions. **Nothing is published until you explicitly authorise it.**
