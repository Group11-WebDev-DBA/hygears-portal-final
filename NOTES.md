# Hygears Web Portal: final prototype

This is the design the group builds in PHP and MySQL. Open any `.html` file by double-clicking it. You don't need a server or a build step. The folder is self-contained (no `../` paths), so it can be published as its own repo root.

## Files
`index.html`, `news.html`, `article.html`, `tools.html`, `reserve.html`, `track.html`, `join.html`, `about.html`, `officer.html`, one `style.css`, one `app.js`, and `assets/`:
- `hygears-logo.png`, `luna-night.jpg`, `team-2.jpg`, `team-luna.jpg`: the org's own photos (compressed copies)
- `tools/*.svg`: 12 black tool silhouettes, one per sample item. They stand in for item photos, so nobody has to upload pictures.

## What came from where
| Part | Source |
|---|---|
| Look: Host Grotesk, white/gray/ink/red, charcoal footer, header, page heads, ticket card, badges | `taste/` (the base, copied and cleaned) |
| News list, article page, home "Latest from Hygears", officer Posts (create, edit, publish, unpublish, FileReader preview) | `taste/` |
| Tools list with SVG silhouettes instead of photos, dots for units in and out, the chosen item shown above the reserve form, hiding the return date for consumables, "Remember my details", Clear filters | `impeccable/` (Shadow Board), restyled to Taste |
| The 4 request stages (Sent, Officer review, Pick up, Return), "What happens next" on Reserve, the stage list on Track | `vercel-guidelines/` (Spec) |
| "How borrowing works" on the home page ("Open to PUP students. No account needed." 01 / 02 / 03) | `vercel-guidelines/index.html`, in sentence case to match the site's other headings |
| New in this build | the reserve form split into 4 steps with a Review step; one shared data model so reserve, track and officer agree; officer "Mark picked up" / "Mark returned"; join applications reaching the officer list; stock worked out from the requests |

Left out on purpose: Charge's battery cells (per the group), Taste's word-highlight moment and skill markup, Impeccable's "lift" animation and SVG sprite builder, and the closing photo in the footer (it added about 230 KB to every page on mobile data).

## Rules this follows
- Palette: white `#FFFFFF`, gray `#F4F5F7`, ink `#14161A`, red `#D7261E` (buttons, current page, key actions only), charcoal `#1B1D22` footer. The secondary text is `#5B6270` (6.3:1 contrast).
- Two fonts: Host Grotesk for all text, and the system monospace for reference numbers only. The body is 16px with a line height of 1.55, and h1/h2/h3 are the same size on every page.
- Class level: hex CSS variables in `:root`, Flexbox, a simple 12-column Grid, and media queries at 640px and 1024px. There are no modules, oklch, `:has()`, container queries or `clamp()`. `[hidden]{display:none !important}` is set in the base.
- Mobile first: checked at 360 and 390 (no sideways scroll, every tap target at least 44px) and at 1280. Officer tables turn into cards on phones.
- Dates use the phone's local date (`localDate()` in app.js). This fixes Taste's bug, where `toISOString()` gave the UTC date, so the date showed as yesterday before 8 AM in Manila.

## How each page maps to PHP and the database
Everything between `<!-- header.php starts -->` and `<!-- header.php ends -->` is identical on every page. The only difference is `aria-current="page"` on the current nav link, which PHP prints from a `$page` variable. The same goes for `footer.php`. Wherever app.js builds HTML, PHP prints the same markup in a `while` loop. `esc()` in app.js does the job of `htmlspecialchars()`.

| Page | PHP page | Tables and query |
|---|---|---|
| index.html | index.php | `posts` (`WHERE status='published' ORDER BY published_at DESC LIMIT 3`), `items` (`LIMIT 4`) |
| news.html | news.php | `posts`, with `?category=` becoming `AND category = ?` |
| article.html?id=N | article.php?id=N | `posts WHERE post_id = ? AND status = 'published'`; split `body` on blank lines into paragraphs |
| tools.html | tools.php | `items`, with search/category/type as `WHERE name LIKE ? AND category = ? AND type = ?` |
| reserve.html | reserve.php (POST) | `INSERT INTO reservations`, with status `Pending`; the reference number comes from the AUTO_INCREMENT id |
| track.html?ref= | track.php?ref= (GET) | `reservations WHERE ref = ?` |
| join.html | join.php (POST) | `INSERT INTO applications`; the open/closed season is read from a `settings` row |
| about.html | about.php | static |
| officer.html | login.php + dashboard.php | `officers` (`password_verify`, session), then `reservations`, `items`, `applications`, `posts` |

**Columns** (the form `name`s already use these):
- `items`: item_id, name, category, type (`tool`/`consumable`), stock, unit, icon (the SVG file name), description
- `reservations`: reservation_id, ref, item (item_id), quantity, borrow_date, return_date (NULL for consumables), purpose, student_name, student_number, course, contact (email), status (`Pending`, `Approved`, `Declined`, `Picked up`, `Returned`), created_at
- `applications`: application_id, full_name, student_number, email, course, year_section, committee, reason, status (`New`, `Approved`, `Declined`)
- `posts`: post_id, title, category, summary, body, image (file name in `uploads/`), cover_alt, caption_by, status (`draft`/`published`), published_at (`date` in the form), created_by
- `officers`: officer_id, email, password_hash

**Available now** = `items.stock` minus the sum of `quantity` over that item's reservations with status `Approved` or `Picked up`. It is never stored, so it can't go out of sync. "Overdue" = status `Picked up`, the item is a tool, and `return_date < CURDATE()`.

**Officer buttons** map to `UPDATE reservations SET status = ? WHERE ref = ?`. Approve first checks that enough units are free. Posts use the form's INSERT/UPDATE with prepared statements. The photo comes through `$_FILES`, and PHP checks the type and size again before `move_uploaded_file()` saves it.

## How the prototype keeps data
`app.js` starts with sample lists (`ITEMS`, `SAMPLE_REQUESTS`, `SAMPLE_APPS`, `SAMPLE_POSTS`). The first change is saved to localStorage (`hyg-requests`, `hyg-apps`, `hyg-posts`, and `hyg-me` for "Remember my details"), so every page in the same browser agrees. Clear the site data to get the samples back. Sample request dates are counted from today, so the overdue, due-soon and pending samples always make sense.

To demo the whole loop: reserve an item → copy the number → Officers (any email and password) → Approve → Track shows Approved → Mark picked up → Mark returned → Track shows Returned.

## Still needs real material
- The real item list, counts and units (all 12 items are the brief's sample list), plus any items that don't have a silhouette yet.
- The borrowing rules (marked Draft), and the **pickup place and hours** (marked as a slot on Reserve and About).
- Real news posts, dates, photos and caption writers. All five posts are marked "Sample article".
- The current flame-gradient HG mark (only the older red PNG exists).
- The real recruitment dates for the open/closed switch (`join.html?season=closed` previews closed).
- Real officer accounts.

## Shortcuts in the prototype (fine for the demo, fix in PHP)
- Approving only checks the units free right now, not whether two requests overlap on the same dates.
- The login accepts anything. The real one uses `password_verify()` and a session.
- Data lives in one browser. The PHP build saves to MySQL.
