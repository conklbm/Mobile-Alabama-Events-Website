# Review routine notes — 2026-12-25 (issue #41, run #36)

**Resolved automatically:** nothing new. Issue #41's "Unknown venues" and "Possibly
cancelled" sections are the same items (minus two that have since passed) already
reported to Brooks on the two previous passes (issue #39, run #35, 2026-12-24).
I re-checked rather than assuming: same conclusion holds.

## Needs Brooks

**Unknown venues**
- `#1805` **Holiday Lights at TrainTastic in Gulfport** — TrainTastic Interactive
  Model Railroad Museum, 615 Pass Road, Gulfport, **MS** 39501 (confirmed via
  [coastalmississippi.com](https://www.coastalmississippi.com/listings/traintastic/6379)
  and [WLOX](https://www.wlox.com/2023/06/16/worlds-largest-model-railroad-museum-opens-gulfport/?outputType=amp)).
  Real place, but Gulfport, MS isn't in any defined region (`mobile` or `coastal` —
  both are Alabama/Florida panhandle only). → reply `ignore 1805` to leave it held,
  or tell me what region/ring to use and I'll add
  `venue traintastic-rr-museum "TrainTastic Interactive Model Railroad Museum" Gulfport`.
- `#2416` **Palafox Market** — raw name is "two locations: Martin Luther King Jr
  Plaza and Plaza Ferdinand," both in downtown Pensacola (confirmed via
  [visitpensacola.com](https://visitpensacola.com/directory/palafox-market) and
  [downtownpensacola.com](https://downtownpensacola.com/palafox/about-palafox-market):
  Palafox Market North at MLK Jr. Plaza, Palafox Market South at Plaza Ferdinand,
  same Saturday 9am–2pm market, two sites). One alias can't point at two addresses.
  → reply `venue palafox-market "Palafox Market" Pensacola` if you want it filed
  under one canonical venue (I'd use Plaza Ferdinand, S. Palafox at E. Government
  St.), or `ignore 2416` to leave it held.

**Possibly cancelled** (primary source missed two runs in a row; I could not confirm
either way). Same blocker as the last two passes: `mobilecountyal.gov`,
`business.eschamber.com`, `innovation-portal.com`, `esartcenter.app.neoncrm.com`,
`ussalabama.com`, `mobilemuseumofart.com` and `mobile.org` don't resolve from this
session's network (DNS blocked), so I can't check the primary source directly as the
routine is supposed to. I tried web search as a fallback for the highest-signal ones
(Roman Street, Steel Magnolias, King Cake-Off, Semmes Camellia Festival, Teen Girls
Self-Esteem Forum) and got only past-year/general results — nothing that confirms or
cancels these specific 2027 dates. Check each venue's own listing and reply
`not-cancelled <id>` if still live or `cancel <id>` if gone:
- `#391` LA-AI Meetup, Dec 25 — Innovation Portal
- `#1993` 2026 Gulf Coast Holiday High School Basketball Classic, Dec 28 — Bishop State
- `#392` Prototyping Lab 3D Modeling Workshop, Dec 29 — Innovation Portal
- `#646` Sculpting the Figure, Jan 1 — Eastern Shore Art Center
- `#1532` Fairhope First Friday Art Walk, Jan 1 — Downtown Fairhope (long-running
  monthly event; falling on New Year's Day may mean moved/skipped this month rather
  than cancelled)
- `#657` Painting with Pan Patels, Jan 6 — Eastern Shore Art Center
- `#1820` Roman Street (3 Performances), Jan 8 — The People's Room of Mobile (county
  calendar confirms the act/dates; couldn't independently confirm via the venue)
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
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Feb 13 — Mobile Museum
  of Art (the underlying exhibit, "Abstract Expressionists: The Women," is confirmed
  running Jan 29/30–Apr 24/25 2027 at MMoA, so the show itself isn't cancelled — but I
  couldn't confirm this specific member-program date on the museum's own site)
- `#1760` Poppy's Preschool Paint Party, Feb 13 — Eastern Shore Art Center
- `#2165` LA-AI Meetup, Feb 19 — Innovation Portal

Same note as last pass: almost all of these cluster at just three venues (Eastern
Shore Art Center, Innovation Portal, and one-offs) — looks more like a source-side
parsing change at those two collectors than six-plus independent real cancellations.
Worth a source check next time those domains are reachable from this session, rather
than treating each as its own judgment call.

**Ambiguous matches / uncertain dates / source alerts:** none in issue #41.

**Backlog flag:** 22 "N items need review" issues are open right now (#8 through
#41, oldest from 2026-10-08). The ones I've checked stay open because they're
waiting on a reply, not because anything's broken — the apply-config workflow is
correctly leaving each one open with its unresolved items relisted after every pass.
Most of the backlog is the same recurring Eastern Shore Art Center / Innovation
Portal "possibly cancelled" judgment call repeating weekly. One reply with
`not-cancelled` or `cancel` for the recurring series' ids would clear a large chunk
of it going forward (the alias/override entries persist, so it only needs doing once
per id).

## Validation
`uv sync`, `uv run pytest -q`, YAML loads clean, `pipeline process` + `pipeline queue`
confirm no change in the held queue (nothing in `venues.yaml` or `overrides.yaml` was
touched this run — there was nothing confident enough to act on).
