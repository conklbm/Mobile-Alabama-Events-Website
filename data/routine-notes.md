# Review routine notes — 2026-12-25 (issue #39, run #35)

**Resolved automatically:** nothing new this pass. Issue #39 is the same 79-item queue
two earlier passes today/yesterday already worked: one merged the Black History Month
duplicate (`#2380`/`#2353`, now in `overrides.yaml`), the other concluded the remaining
items are judgment calls because the venue/organizer domains this check needs are
blocked by this session's network policy (DNS doesn't resolve for
`mobilecountyal.gov`, `business.eschamber.com`, `innovation-portal.com`,
`esartcenter.app.neoncrm.com`, `ussalabama.com`, `mobilemuseumofart.com`, `mobile.org`).
Web search alone can't confirm or deny a specific future-dated occurrence — I tried
for the higher-signal ones (Roman Street, Steel Magnolias, King Cake-Off, Semmes
Camellia Festival, Fairhope Art Walk, MMoA Breakfast Club, STEM Wonderland) and got
only general/past-year info, nothing that confirms or cancels the specific date held.
Nothing added to `venues.yaml` or `overrides.yaml` this run — re-confirming the prior
pass's conclusion, not re-litigating it.

## Needs Brooks

**Unknown venues**
- `#1805` **Holiday Lights at TrainTastic in Gulfport** — TrainTastic Interactive
  Model Railroad Museum, 615 Pass Road, Gulfport, **MS** 39501 (confirmed via
  coastalmississippi.com + WLOX). Real place, but Gulfport isn't in any defined
  region (mobile or coastal) — it's Mississippi, not the Alabama Gulf Coast. Same
  conclusion as the earlier pass. → reply `ignore 1805` to leave it held, or tell me
  the region/ring you want it in and I'll add
  `venue traintastic-rr-museum "TrainTastic Interactive Model Railroad Museum" Gulfport`
  with a region flag.
- `#2416` **Palafox Market** — raw name is "two locations: Martin Luther King Jr
  Plaza and Plaza Ferdinand," both in downtown Pensacola (confirmed via
  visitpensacola.com / downtownpensacola.com: Palafox Market North at MLK Jr. Plaza,
  Palafox Market South at Plaza Ferdinand, same Saturday market, two sites). This
  isn't one venue, so I can't add a clean alias. → reply
  `venue palafox-market "Palafox Market" Pensacola` if you want it filed under one
  canonical venue (I'd point it at Plaza Ferdinand's address), or `ignore 2416` to
  leave it held.

**Possibly cancelled** (primary source missed two runs; I could not confirm either
way — venue sites are network-blocked from this session and these are all 3+ weeks
out, too far for independent press/ticket-aggregator coverage to have caught up yet).
Check each venue's own listing and reply `not-cancelled <id>` if still live or
`cancel <id>` if gone:
- `#572` Tuesday Teen Art Club, Dec 22 — Mobile Museum of Art
- `#645` Holiday Extravaganza, Dec 23 — Eastern Shore Art Center
- `#391` LA-AI Meetup, Dec 25 — Innovation Portal
- `#1993` 2026 Gulf Coast Holiday High School Basketball Classic, Dec 28 — Bishop State
- `#392` Prototyping Lab 3D Modeling Workshop, Dec 29 — Innovation Portal
- `#646` Sculpting the Figure, Jan 1 — Eastern Shore Art Center
- `#1532` Fairhope First Friday Art Walk, Jan 1 — Downtown Fairhope (this one's a
  decades-old monthly institution; falling on New Year's Day may just mean it's
  moved or skipped this month rather than actually cancelled)
- `#657` Painting with Pan Patels, Jan 6 — Eastern Shore Art Center
- `#1820` Roman Street (3 Performances), Jan 8 — The People's Room of Mobile (county
  calendar confirms the dates/act; couldn't confirm the venue independently)
- `#1067` Sculpting the Figure, Jan 8 — Eastern Shore Art Center
- `#1124` Prototyping Lab Open House Night!, Jan 14 — Innovation Portal
- `#1125` Women Powered by AI, Jan 14 — Innovation Portal
- `#2164` LA-AI Meetup, Jan 15 — Innovation Portal
- `#1229` 9th Annual King Cake-Off, Jan 15 — Mobile Convention Center
- `#1230` 'Steel Magnolias' (Multiple Performances), Jan 15 — Joe Jefferson Playhouse
- `#1168` Poppy's Preschool Paint Party, Jan 16 — Eastern Shore Art Center
- `#1322` Semmes Camellia Festival 2027, Jan 23 — Boys & Girls Clubs of South Alabama
- `#1824` Teen Girls Self-Esteem Forum, Jan 23 — Ben May Main Library
- `#1343` LA-AI Meetup, Jan 29 — Innovation Portal
- `#1853` STEM Wonderland, Jan 30 — Gulf Coast Exploreum Science Center
- `#2191` Snowbird Lecture: Home Away from Home, Feb 11 — USS Alabama Battleship Memorial Park
- `#1721` Prototyping Lab Open House Night!, Feb 11 — Innovation Portal
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Feb 13 — Mobile Museum of Art
- `#1760` Poppy's Preschool Paint Party, Feb 13 — Eastern Shore Art Center
- `#2165` LA-AI Meetup, Feb 19 — Innovation Portal

Note the pattern: nearly every "possibly cancelled" item this run is a recurring
series at just three venues — Eastern Shore Art Center (7), Innovation Portal (6, all
the same 3 recurring program titles), and one-offs elsewhere. That clusters like a
source-side parsing issue (a URL pattern or page structure that changed) more than
like six separate real cancellations. Worth a source check next time those domains
are reachable, rather than treating each as independent.

**Ambiguous matches / uncertain dates:** none open this run (the one ambiguous match,
Black History Month, was already merged by an earlier pass).

**Source alerts (unchanged, just reporting, not fixing):**
- Eastern Shore Chamber of Commerce (`eastern-shore-chamber`) — 403 Forbidden on
  every pull, no successful pull since 2026-11-26 (now 4+ weeks)
- Mobile Chamber (`mobilechamber`) — 403 Forbidden on every pull, no successful pull
  since 2026-10-22 (now 9+ weeks)
- 92ZEW returned 28 events (expected ≥40), Mobile County returned 39 (expected ≥40),
  City of Gulf Shores returned 0 (expected ≥2), The Mob Mom returned 3 (expected ≥10)
  — all one-off undercounts this run, not multi-week patterns yet

## Separate from this issue: the review queue backlog

Issue #39 is the 21st open `review`-labeled issue — every one since `#8`
(2026-10-08) is still open. Each has at least one automated routine comment (bot
report only; `#33` and `#14` have none at all, likely superseded same-day by another
run), but none show a reply from Brooks, so the `review-commands` close-on-reply loop
has never fired and nothing has rolled off. Worth a look when there's time — either
the backlog reflects genuinely undecided judgment calls piling up, or some of it is
stale/superseded by later runs on the same events and could be closed by hand.
