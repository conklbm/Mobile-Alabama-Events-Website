# Review routine notes — 2026-12-31 (issue #42, run #37)

## Resolved automatically

**Unknown venues** (`data/venues.yaml`)

- **Regions Arena** (new venue, slug `regions-arena`) — 401 Civic Center Dr, Mobile, AL 36602. New 10,000-seat city-owned arena (Oak View Group-operated), built on the former Mobile Civic Center site, which it replaces; opens March 2027 headlined by hometown act The Red Clay Strays. Confirmed via [City of Mobile's own announcement](https://www.cityofmobile.gov/city-updates/city-of-mobile-and-oak-view-group-announce-landmark-naming-rights-partnership-with-regions-bank-for-new-mobile-arena/) and [FOX10](https://www.fox10tv.com/2026/09/21/red-clay-strays-announced-regions-arena-grand-opening/). Resolves `#2485`, `#2487`, `#2488`.
- **Firehouse Wine Bar & Shop** (new venue, slug `firehouse-wine-bar`) — 216 St Francis St, Mobile, AL 36602. Wine bar/shop in the historic Mobile Hook & Ladder Co. No. 1 firehouse downtown; closed 2022, since reopened. Confirmed via [Mobile Bay Magazine](https://mobilebaymag.com/restaurant-review-firehouse-wine-bar) and a current [merchant listing](https://www.joinlolo.com/merchants/firehouse-wine-bar-shop-mobile-al-36602). Resolves `#2498`.

**Ambiguous matches** (`data/overrides.yaml` → `merge:`)

- `[1282, 2506]` — South Alabama Women's Basketball vs Southern Miss: USA's own "Kids' Game" themed listing + visit-mobile's generic duplicate, same game at USA Mitchell Center.
- `[1757, 2507]` — South Alabama Women's Basketball vs Troy: USA's own "Beat Troy/Play4Kay" themed listing + visit-mobile's generic duplicate, same game at USA Mitchell Center.
- `[1769, 2490]` — 8 Ball & MJG, Bun B, Saenger Theatre, Feb 12 2027: existing fuller-lineup listing (feat. The Renaissance Orchestra) + mobile-county's shorter-title duplicate of the same show.

Validated: `uv sync`, `uv run pytest -q` (69 passed), both YAML files parse clean, and `pipeline process` + `pipeline queue` confirm all five venue items and all three ambiguous-match items dropped out of the held queue.

## Needs Brooks

**Possibly cancelled — same network blocker as the last two passes.** `mobilecountyal.gov`, `business.eschamber.com`, `innovation-portal.com`, `esartcenter.app.neoncrm.com`, `ussalabama.com`, and `mobilemuseumofart.com` still don't resolve from this session (DNS blocked), so I can't check the primary source directly, which is what this gate actually needs. Web search found nothing that confirms or cancels any of these specific 2027 dates — only generic/past-year pages. Unchanged from issues #39 and #41: reply `not-cancelled <id>` if still live, `cancel <id>` if gone, or `ignore <id>` to leave it held.

- `#646` / `#1067` Sculpting the Figure, Jan 1 / Jan 8 — Eastern Shore Art Center
- `#1532` Fairhope First Friday Art Walk, Jan 1 — Downtown Fairhope (recurring monthly; note the primary source here, Eastern Shore Chamber, has itself been failing with a 403 for 3+ weeks per this run's source alerts — the "two misses" behind this flag may just be the chamber's site being down, not a real cancellation)
- `#657` Painting with Pan Patels, Jan 6 — Eastern Shore Art Center
- `#1820` Roman Street (3 Performances), Jan 8 — The People's Room of Mobile (Mobile County's own calendar still shows the act/dates; couldn't independently confirm via the venue itself)
- `#1124` Prototyping Lab Open House Night!, Jan 14 / `#1721` same title, Feb 11 — Innovation Portal
- `#1125` Women Powered by AI, Jan 14 — Innovation Portal
- `#2164` / `#1343` / `#2165` LA-AI Meetup, Jan 15 / Jan 29 / Feb 19 — Innovation Portal (confirmed via meetup.com that this is a real, currently-active recurring monthly series — just couldn't confirm these specific dates)
- `#1229` 9th Annual King Cake-Off, Jan 15 — Mobile Convention Center (this is an established annual event, 8 prior years running; no 2027 announcement found yet, which may just mean it hasn't been posted)
- `#1230` 'STEEL MAGNOLIAS' (Multiple Performances), Jan 16 — Joe Jefferson Playhouse
- `#1168` / `#1760` Poppy's Preschool Paint Party, Jan 16 / Feb 13 — Eastern Shore Art Center
- `#1322` Semmes Camellia Festival 2027, Jan 23 — Boys & Girls Clubs of South Alabama (Semmes) (established annual event; no 2027 date posted yet in what I could reach)
- `#1824` Teen Girls Self-Esteem Forum, Jan 23 — Ben May Main Library
- `#1853` STEM Wonderland, Jan 30 — Gulf Coast Exploreum Science Center
- `#2191` Snowbird Lecture: Home Away from Home, Feb 11 — USS Alabama Battleship Memorial Park
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Feb 13 — Mobile Museum of Art (the underlying exhibit itself, "Abstract Expressionists: The Women," is confirmed running Jan 2027–Apr 2027 at MMoA — just couldn't confirm this specific member-program date)

**Backlog flag, same as last two passes:** 23 "N items need review" issues are open right now (#8 through #42, oldest from 2026-10-08). They're almost all waiting on a reply, not broken automation — apply-config is correctly re-listing each one's unresolved items after every pass. The bulk of the backlog is this same recurring Eastern Shore Art Center / Innovation Portal "possibly cancelled" set repeating weekly because the routine can't reach those sources from this session. One batch reply (`not-cancelled`, `cancel`, or `ignore` per id above) would clear most of it going forward — the override persists, so it only needs doing once per id. Also worth considering, next time you're near a terminal that isn't network-restricted: check whether `innovation-portal.com` and `esartcenter.app.neoncrm.com` are actually still posting these recurring items on schedule, since 3 straight weeks of the exact same titles flagging with zero confirmed cancellations looks more like a source-side pattern than independent real cancellations.

**Source alerts (no action — report only, per policy):**
- 92ZEW returned 34 events, expected ≥40 (also responsible for the Red Clay Strays/Regions Arena occurrences and the recurring Moe's Beer/BBQ/Bingo series showing `source_underdelivered` this run, even though the venues themselves are fine)
- Eastern Shore Chamber of Commerce: pull failed (403), no successful pull since 2026-11-26 (>3 weeks)
- City of Gulf Shores: returned 0 events, expected ≥2
- Mobile Chamber: pull failed (403), no successful pull since 2026-10-22 (>3 weeks)
- The Mob Mom: returned 0 events, expected ≥10

**Cancelled by the source (FYI only, already removed, no action needed):** `#677` Black and Gold on the Movie Screen — Crescent Theater.
