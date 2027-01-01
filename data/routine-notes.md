# Review routine notes — 2027-01-01 (issue #42, run #37)

This pass found issue #42 already mostly worked by the prior routine run (2026-12-31, ~24h
earlier): the 2 unknown venues and 3 ambiguous matches from that run were already in
`venues.yaml` / `overrides.yaml` and confirmed dropped from the live queue. No new pipeline
run has happened since (the Dec 31 weekly run's only failed step was the by-design
"fail so GitHub emails you" source-alerts step — not a bug). So this pass only had the
queue's remaining **possibly-cancelled** items to work, including a few that weren't in
the prior note.

## Resolved automatically

**Possibly cancelled** (`data/overrides.yaml` → `not_cancelled:`)

- `#2349` **'The Little Mermaid'** (Mobile Ballet), Saenger Theatre, Mar 13–14 2027 —
  still listed on Mobile Ballet's own site (mobileballet.org/performances), dates/times
  match exactly (Sat 7pm, Sun 2pm). Source: https://mobileballet.org/performances/

No unknown venues or ambiguous matches were open in the live queue this pass — both were
already cleared by the prior run.

## Needs Brooks

**Network note:** `WebFetch` is blocked for essentially every external host from this
session right now (confirmed — even en.wikipedia.org failed to resolve), not just the
handful of sources previously reported as DNS-blocked. Only `WebSearch` works. That limited
what could be confirmed below to what a search index happens to surface, not what the
primary source itself says.

**Possibly cancelled — could not confirm either way:**
- `#1183` 'The Sixties Show', Jan 13 — Saenger Theatre (ticketmaster). Search found this
  tour playing other cities around that date but no Mobile/Saenger listing for Jan 13.
  `not-cancelled 1183` if the venue's own calendar still shows it, else `cancel 1183`.
- `#1296` Liverpool Legends: The Complete Beatles Experience, Jan 22 — Saenger Theatre
  (ticketmaster). Ticket resale sites show this act at the Saenger on **Jan 21**, not
  Jan 22 — possible date error upstream rather than a cancellation. `ignore 1296` to hold,
  or reply with the corrected date if you know it.
- `#648` Digital Illustration (TEENS), Jan 4 — Eastern Shore Art Center. No web trace found
  either way.
- Everything below is unchanged from issues #39/#41 and the prior note on this issue — same
  sources (`esartcenter.app.neoncrm.com`, `business.eschamber.com`, `innovation-portal.com`,
  `mobilecountyal.gov`, `ussalabama.com`, `mobilemuseumofart.com`) still not reachable, and
  web search turned up nothing newer since yesterday's pass:
  - `#646` / `#1067` Sculpting the Figure, Jan 1 / Jan 8 — Eastern Shore Art Center
  - `#1532` Fairhope First Friday Art Walk, Jan 1 — Downtown Fairhope (primary source,
    Eastern Shore Chamber, itself 403'ing for 3+ weeks — the "two misses" behind this flag
    may just be their site being down)
  - `#657` Painting with Pan Patels, Jan 6 — Eastern Shore Art Center
  - `#1820` Roman Street (3 Performances), Jan 8 — The People's Room of Mobile
  - `#1124` / `#1721` Prototyping Lab Open House Night!, Jan 14 / Feb 11 — Innovation Portal
  - `#1125` Women Powered by AI, Jan 14 — Innovation Portal
  - `#2164` / `#1343` / `#2165` LA-AI Meetup, Jan 15 / Jan 29 / Feb 19 — Innovation Portal
    (confirmed a real, active monthly meetup.com series — just not these specific dates)
  - `#1229` 9th Annual King Cake-Off, Jan 15 — Mobile Convention Center (established annual
    event, no 2027 announcement found yet)
  - `#1230` 'STEEL MAGNOLIAS' (Multiple Performances), Jan 16 — Joe Jefferson Playhouse
  - `#1168` / `#1760` Poppy's Preschool Paint Party, Jan 16 / Feb 13 — Eastern Shore Art Center
  - `#1322` Semmes Camellia Festival 2027, Jan 23 — Boys & Girls Clubs of South Alabama
    (established annual event, no 2027 date posted yet)
  - `#1824` Teen Girls Self-Esteem Forum, Jan 23 — Ben May Main Library
  - `#1853` STEM Wonderland, Jan 30 — Gulf Coast Exploreum Science Center
  - `#2191` Snowbird Lecture: Home Away from Home, Feb 11 — USS Alabama Battleship Memorial Park
  - `#1753` The Breakfast Club: Women of Abstract Expressionism, Feb 13 — Mobile Museum of Art
    (the underlying exhibit is confirmed running Jan–Apr 2027; just not this specific date)

  Reply `not-cancelled <id>` / `cancel <id>` / `ignore <id>` per id above.

**Backlog flag — third time reporting this, now asking outright:** 23 "N items need review"
issues (#8 through #42, oldest from 2026-10-08) are open at once. This isn't broken
automation — apply-config correctly re-lists each issue's unresolved items after every pass,
and the unresolved items are almost entirely this same recurring Eastern Shore Art Center /
Innovation Portal / Mobile County "possibly cancelled" set, because this session's network
can't reach those sites to actually check the gate (cancellation needs a confirmed source
pull, which isn't possible here). One batch reply covering the ~20 ids above — even blanket
`ignore` on the ones you don't want to look up — would clear most of the backlog at once,
since the override persists and won't need repeating. Recommend also deciding whether
`business.eschamber.com` and `my.mobilechamber.com`'s 403s (3+ and 10+ weeks with no
successful pull) warrant pausing those two collectors rather than continuing to flag their
events as possibly-cancelled every week.

**Source alerts (report only):**
- 92ZEW returned 34 events, expected ≥40
- Eastern Shore Chamber of Commerce: pull failed (403), no successful pull since 2026-11-26
- City of Gulf Shores: returned 0 events, expected ≥2
- Mobile Chamber: pull failed (403), no successful pull since 2026-10-22
- The Mob Mom: returned 0 events, expected ≥10
