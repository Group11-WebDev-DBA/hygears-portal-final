# QA: final prototype (2026-11-27)

## How it was checked
- **Flows were clicked by script.** A headless Chrome page loaded each page in a 390px frame and drove it: it filled fields, pressed Next, Back, Edit, Send, Approve, Decline, Mark picked up, Mark returned and Publish, then read the results. That run covered 37 pass/fail checks: tools search, filters and empty state; all four reserve steps with each error case (too many units, return before pickup, pickup in the past, a bad student number and email); today accepted as a pickup date; the success ticket; Track for every status, a bad format and an unknown number; officer approve, decline and stock math; Track showing the officer's decision; the consumable path; join validation, success and closed season; the application reaching the officer; a published post showing first on News; and a bad article id.
- **Layout was checked by script.** At 360 and 390, every page was checked for sideways scroll, tap targets under 44px and images without alt text.
- **Screenshots** (one headless Chrome at a time, deleted afterwards): home at 390 and 1280; tools at 360; reserve step 1 and success at 390; track at 360; officer at 390 and 1280; join errors and article at 390; the menu sheet and featured tools at 360.
- **Greps** of every file found no em dashes, no oklch, `:has()`, `@container`, `clamp()` or modules, no `../` paths, no "robotics" and no AI-sounding copy.

Severity: **B** blocker, **M** major, **m** minor.

---

## 1. Sir Cadaoas (WebDev professor), against `ui-requirements-nov21.md`
**Works:** one `style.css` with hex variables in `:root`; the same header and footer on every page, marked `header.php` / `footer.php`; the nav highlights the current page (Reserve lights up Tools); red only on buttons and the current page; two fonts; 16px body; the same h1/h2/h3 sizes everywhere; labels, hints and an error under every field, each with a "!" so colour is not the only signal; status always shows an icon plus a word; alt text on every image; visible focus ring; mobile first with media queries; real content with sample data labelled; About has the borrowing rules and contact links. The form `name`s match the planned columns, so the PHP version is a direct copy.

| # | Finding | Sev | Fix |
|---|---|---|---|
| P1 | Taste's app.js mixed `var` functions, arrow functions and `Object.assign`/`reduce`, so the code read like two authors. | M | Rewrote app.js in one style: `function`, `const`/`let`, template strings, `forEach`/`filter`/`map`. No `Object.assign`, `reduce`, spread or modules. |
| P2 | Taste's pages had inline `style=""` attributes and skill markup (`data-type`, `data-source`, `site-kind` meta, deal comments). | M | Removed it all. Inline styles became classes (`h3-size`, `mt-3`, `frame--photo`, `quote`). |
| P3 | `accent-color` on the checkbox was not taught. | m | Removed. |
| P4 | The header was different on each page in more than the current link. | m | All 9 headers and footers come from one template. The only difference is `aria-current`, which maps to `$page` in PHP. |
| P5 | Could the group explain the silhouettes? Impeccable built them from JS path functions and an SVG sprite. | M | They are now 12 plain `.svg` files in `assets/tools/`, shown with `<img>`. In PHP, `items.icon` holds the file name. |

## 2. Students: Mika (2nd year, budget Android, mobile data) and Bea (1st year, from the FB recruitment post)
**Mika, needs a soldering station tomorrow:** Home → "Reserve a tool" → the Soldering station card says "2 of 3 units available now" → Reserve opens with the item already chosen → 4 steps with big Next buttons → Review → Send → a ticket with HYG-2026-0149 and the 4 stages. It all works with one thumb at 360 with no sideways scroll.
**Bea, from the ASCEND post:** Join shows "Applications open, ASCEND 2026"; the form has the five committees and a link to the post explaining them; she gets a clear message after sending. The red, the HG mark and the footer sign-off "Engineering Innovation • Research • Technology • Leadership" match the Facebook page.

| # | Finding | Sev | Fix |
|---|---|---|---|
| S1 | The home page was very long on a phone: four tall featured-tool cards stacked one per row. | M | On phones they show as small cards, 2 per row, without the description. The full cards stay on the Tools page. |
| S2 | Track at 360: five full-width sample buttons pushed the result below the fold. | M | The sample buttons now wrap 2 to a row, so the result sits right under them. |
| S3 | On the success screen, the "What happens next" panel repeated the same 4 stages under the ticket. | m | The panel hides once the ticket shows. |
| S4 | Searching "drill" also showed Safety goggles, because the search read descriptions ("for drilling"). | m | Search now matches the name and category only. |
| S5 | The header logo link was 32px tall, under 44px. | m | Set `min-height: 44px`. |
| S6 | "Remember my details" was ticked by default in Impeccable, which is risky on a shared lab PC. | m | Now off by default. |
| S7 | Pickup place and hours are nowhere in the source material. | m | Shown as a marked slot ("to come from the officers") on Reserve and About. Not invented. |

## 3. Officer: Paolo (phone after class, then laptop)
**Works:** the stat row (requests to review, items overdue, new applications, out of stock), jump buttons, tables that turn into cards on a phone, Approve/Decline with a spoken status message, and Posts with create, edit, publish and unpublish.

| # | Finding | Sev | Fix |
|---|---|---|---|
| O1 | In Taste, Approve only swapped the cell for a badge: nothing moved, stock didn't change and Track never knew. | B | Requests are one shared list. Approve moves the row to "Approved and out", lowers the stock, and Track shows Approved. It continues with Mark picked up and Mark returned, and then Track shows Returned. |
| O2 | Overdue items were a fixed list unrelated to the requests or stock. | M | Overdue is worked out (picked up, tool, return date before today) and listed first in "Approved and out", with "Overdue, was due 18 Nov". |
| O3 | Approve allowed more units than were free. | M | Approve checks the units free now and refuses with a reason ("asks for 2 and only 1 ... is free"). |
| O4 | Applications from join.html never reached the dashboard. | M | They are saved and listed with Approve/Decline. The test application from "Bea Santos" showed up. |
| O5 | On phones, the card label "Reference:" was in the monospace font. | m | Only the number is mono now. |
| O6 | The page head said "Officer dashboard", then the panel said "Dashboard" again. | m | The panel is now "Today's queue". |
| O7 | The stock list on a phone is 12 cards long. | m | Left as it is: the "Stock" jump button takes him there and the laptop view is a compact table. |

## 4. Professional web designer
**Works:** a calm white/gray system, one heavy grotesk, red used sparingly, consistent cards, badges and buttons, real photographs. The black silhouettes on gray panels give the tools list its own look, and it reads like a workshop wall instead of stock photos. The ticket with a dashed tear line is a memorable, useful object. The 1280 layout has clear hierarchy: hero, news, how it works, tools, join.

| # | Finding | Sev | Fix |
|---|---|---|---|
| D1 | At 1280 the header showed "Reserve a tool" twice (the phone-menu copy leaked into the desktop nav, because a later `.btn` rule beat the hide rule). | B | The hide rule is now scoped as `.nav__links .nav__sheet-only`. Re-shot at 1280: one button. |
| D2 | The hero headline "Borrow tools from PUP's electric vehicle team" read as a slogan and put borrowing ahead of what the org is. | M | It is now "PUP Hygears builds energy-efficient electric vehicles", with a lead that names news, tools and joining, and the news strip directly after the hero (news-led). |
| D3 | Taste's 3 "borrow" cards drew fake UI with fixed dates ("Mon, 30 Nov") that would go stale. | M | Replaced with the "How borrowing works" 01/02/03 steps on a gray band, with no dates. |
| D4 | The footer repeated a 240 to 420px team photo on every page. That is heavy on mobile data and repetitive. | M | The footer is now a CTA line plus the directory. Photos stay on Home, Join, About and News. |
| D5 | Finished stages still read in the future tense ("Bring your PUP ID on 17 Nov" on a picked-up request). | m | Done stages now say "Approved", "Picked up, Tue 17 Nov 2026" and "Returned". |
| D6 | Quantities were worded differently on the review ("1 unit"), the ticket ("1") and the officer table. | m | One helper, `qtyText()`: "1 unit", "2 spools" everywhere. |
| D7 | The menu icon stays two lines when the sheet is open; it doesn't turn into an X. | m | Left as it is: the button's label changes to "Close menu" and Escape closes it. Cosmetic only. |

## 5. Logic checker (actual content, dates, counts, statuses)
| # | Finding | Sev | Fix |
|---|---|---|---|
| L1 | Taste's `today()` used UTC, so before 8 AM in Manila the pickup minimum and post date were yesterday. | B | `localDate()` builds the date from local getters. Tested: today is accepted as a pickup date, yesterday is refused. |
| L2 | The sample dates were fixed: Track said "Pending, pickup 30 Nov" and the officer list said "Overdue 18 Nov", so the samples would contradict themselves on any later date. | M | Sample request dates are counted from today (for example, pickup in 3 days, due 6 days ago), so pending is always in the future and overdue always in the past. |
| L3 | Stock did not match the requests: the torque wrench was 0 available with no one holding it in one list, and overdue in another. In Impeccable the counts differed again. | M | Available = stock minus Approved or Picked up. Torque wrench and heat gun read 0 because their overdue borrowers still have them. Soldering reads 2 of 3 because D. Cruz has one. |
| L4 | The Track sample buttons said "Pending" and similar, which became wrong once an officer acted on them. | m | The buttons show only the number ("Sample references to try"). |
| L5 | The declined sample's reason ("the drill is out on those dates") did not match the stock list (a drill was free). | m | The reason now says the purpose was too vague: "Send a new request that says what the drill is for." |
| L6 | Join gave an "APP-2026-xxxx" number that nothing could look up. | m | Removed. The success message says who replies and where. |
| L7 | A dead state was possible: Taste's officer Approve on a consumable had no next step. | m | Consumables finish at "Picked up" (stage 4 shows "Used up, nothing to return") and leave the "Approved and out" list. |
| L8 | Is it consistent across pages? | ok | Reference format (HYG-YYYY-NNNN), the five committees, the six programs, "four steps" on Home vs. the actual form, the category lists on News vs. officer, and the nav vs. footer links all agree. No dead buttons: every button was clicked in the script run. |

---

## After fixes
- All 37 scripted checks pass after the fixes (search "drill" now finds 1 item; Approved now shows its pickup date; quantities read "1 unit" throughout).
- The layout audit at 360 and 390 found no sideways scroll, no tap targets under 44px and no images without alt on any of the 9 pages (plus join closed and officer signed in).
- Re-shot after fixing: home 1280 (one Reserve button), track 360 (samples in rows, result close by), reserve success (no repeated panel), officer 390 and 1280, menu sheet and featured tools at 360.

## Still open (and why)
- **Overlapping dates:** Approve checks the units free now, not per date. It's fine for a demo; the PHP build should check overlapping borrow_date/return_date ranges.
- **O7 / D7:** the long stock list on phones and the menu icon not turning into an X. Both are cosmetic and covered by the jump links and the "Close menu" label.
- **Real material** (see NOTES.md): pickup place and hours, final rules, the real item list, real posts, the current logo.
- **Not checked:** a real screen reader (structure, labels, `role="status"` and focus moves were checked in code only) and a real low-end Android phone (emulated by width only).
