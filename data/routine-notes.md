# Routine notes — 2026-12-12 (issue #36)

## Resolved automatically

None. Every item in this run's queue needed a judgment call or hit an
unreachable source — see below. No edits were made to `data/venues.yaml` or
`data/overrides.yaml` this run.

**Environment note:** several of the source domains this run needed to check
are not reachable from the routine's sandbox (DNS fails): `mobilecountyal.gov`,
`esartcenter.app.neoncrm.com`, `innovation-portal.com`, `mobilemuseumofart.com`,
`business.eschamber.com`, `baldwincountyal.gov`. That blocked direct
confirmation for all 26 "possibly cancelled" items and two of the three
unknown venues below. Worth allowlisting if these routines should keep
resolving items from these sources.

## Needs Brooks

### Unknown venues (3)

- **`TrainTastic Interactive Model Railroad Museum`** (5 occurrences: #1795,
  #1801, #1802, #1803, #1805) — Real place, confirmed at 615 Pass Road,
  Gulfport, MS 39501 (Coastal Mississippi tourism listing; WLOX and Fox10
  coverage of its 2023 opening). That's Mississippi, ~70 miles from Mobile,
  and doesn't fit any region in the regions rule (not Mobile-area, not
  Baldwin coastal, not Pensacola/Perdido Key). Judgment call on whether it's
  in scope for this site at all, not just a venue I couldn't confirm.
  Recommend: decide scope, then either
  `venue traintastic-gulfport "TrainTastic Interactive Model Railroad Museum" Gulfport`
  (if Brooks wants out-of-state day-trip events) or `ignore 1795` / `ignore 1801` /
  `ignore 1802` / `ignore 1803` / `ignore 1805` (if not).

- **`Courthouse Square`** (1 occurrence: #2259, Bay Minette Christmas Fest,
  Dec 12) — "Courthouse Square" is a real street/plaza in Bay Minette
  (Baldwin County Courthouse is at 312 Courthouse Square, Bay Minette, AL
  36507), but sources disagree on this year's festival location: Fox10
  (2026-11-30) and AllEvents say Courthouse Square; FestivalNet (updated
  2026-03-10) says Blackburn Park (E. Railroad St & Hoyle Ave, Bay Minette,
  AL 36507). Couldn't settle it — `baldwincountyal.gov` and the North
  Baldwin Chamber's own site weren't reachable from here to check. Recommend:
  `venue bay-minette-courthouse-square "Courthouse Square" "Bay Minette"` with
  address `312 Courthouse Square, Bay Minette, AL 36507` if Brooks confirms
  that's this year's site, otherwise `ignore 2259`.

- **`Location: Santa's Workshop, Alvin's Island`** (1 occurrence: #1870,
  "Elf Academy," Dec 12, source: eastern-shore-chamber) — Couldn't confirm.
  The source page (business.eschamber.com) wasn't reachable. Oddly, "Elf
  Academy" shows up in web search as an annual Eastern Shore Chamber /
  Perdido Chamber event held at **Downtown OWA** (Foley) in past years
  (Dec 2025, Dec 2023), not at any Alvin's Island location — so the raw
  venue text may be mis-tagged data from the source rather than the real
  venue. Alvin's Island itself is a multi-location beach-gift chain (Gulf
  Shores: 100 W Beach Blvd; Orange Beach: 24949 Perdido Beach Blvd), so even
  if it is Alvin's Island, which store isn't clear. Recommend Brooks check
  the source link directly: https://business.eschamber.com/events/details/elf-academy-12-11-2026-44271
  — then either `alias "Location: Santa's Workshop, Alvin's Island" = downtown-owa`
  (if it's actually the OWA event) or report back the correct address for a
  `venue` command.

### Possibly cancelled (26)

All 26 are "stopped listing two runs running" flags. None could be checked
against their own source because every relevant domain
(`mobilecountyal.gov`, `esartcenter.app.neoncrm.com`, `innovation-portal.com`,
`mobilemuseumofart.com`) is unreachable from this routine's sandbox — so this
is an infrastructure gap, not an editorial judgment call. Recommend Brooks
(or a session with normal network access) check each source link from issue
#36 directly and reply `not-cancelled <id>` or `cancel <id>`:

- `not-cancelled 1221` / `cancel 1221` — 7th Annual Port City Volley Jolley Christmas Volleyball Tournament, Mobile Convention Center, Dec 11
- `not-cancelled 1310` / `cancel 1310` — Saraland Mistletoe Market, Town Center Park, Dec 12
- `not-cancelled 1210` / `cancel 1210` — Semmes Christmas Parade, Mary G. Montgomery High School, Dec 12
- `not-cancelled 644` / `cancel 644` — Holiday Extravaganza, Eastern Shore Art Center, Dec 12
- `not-cancelled 567` / `cancel 567` — Tuesday Teen Art Club, Mobile Museum of Art, Dec 15
- `not-cancelled 572` / `cancel 572` — Tuesday Teen Art Club, Mobile Museum of Art, Dec 22
- `not-cancelled 645` / `cancel 645` — Holiday Extravaganza, Eastern Shore Art Center, Dec 23
- `not-cancelled 391` / `cancel 391` — LA-AI Meetup, Innovation Portal, Dec 25 (falls on Christmas Day — plausibly skipped this month)
- `not-cancelled 1993` / `cancel 1993` — 2026 Gulf Coast Holiday High School Basketball Classic, Bishop State Community College, Dec 28
- `not-cancelled 392` / `cancel 392` — Prototyping Lab 3D Modeling Workshop, Innovation Portal, Dec 29
- `not-cancelled 646` / `cancel 646` — Sculpting the Figure, Eastern Shore Art Center, Jan 1
- `not-cancelled 1532` / `cancel 1532` — Fairhope First Friday Art Walk, Downtown Fairhope, Jan 1 (New Year's Day — plausibly skipped)
- `not-cancelled 657` / `cancel 657` — Painting with Pan Patels, Downtown Fairhope (ESAC), Jan 6
- `not-cancelled 1067` / `cancel 1067` — Sculpting the Figure, Eastern Shore Art Center, Jan 8
- `not-cancelled 1124` / `cancel 1124` — Prototyping Lab Open House Night!, Innovation Portal, Jan 14
- `not-cancelled 1125` / `cancel 1125` — Women Powered by AI, Innovation Portal, Jan 14
- `not-cancelled 1229` / `cancel 1229` — 9th Annual King Cake-Off, Mobile Convention Center, Jan 15
- `not-cancelled 1230` / `cancel 1230` — 'STEEL MAGNOLIAS' (Multiple Performances), Joe Jefferson Playhouse, Jan 15
- `not-cancelled 1168` / `cancel 1168` — Poppy's Preschool Paint Party, Eastern Shore Art Center, Jan 16
- `not-cancelled 1322` / `cancel 1322` — Semmes Camellia Festival 2027, Boys & Girls Clubs of South Alabama (Semmes), Jan 23
- `not-cancelled 1824` / `cancel 1824` — Teen Girls Self-Esteem Forum, Ben May Main Library, Jan 23
- `not-cancelled 1343` / `cancel 1343` — LA-AI Meetup, Innovation Portal, Jan 29
- `not-cancelled 1853` / `cancel 1853` — STEM Wonderland, Gulf Coast Exploreum Science Center, Jan 30
- `not-cancelled 1721` / `cancel 1721` — Prototyping Lab Open House Night!, Innovation Portal, Feb 11
- `not-cancelled 1753` / `cancel 1753` — The Breakfast Club: Women of Abstract Expressionism, Mobile Museum of Art, Feb 13 (plausibly tied to the museum's "Abstract Expressionists: The Women" exhibit, confirmed running Jan 30–Apr 25 2027 — the date falls inside that window, but no page found confirming this specific program)
- `not-cancelled 1760` / `cancel 1760` — Poppy's Preschool Paint Party, Eastern Shore Art Center, Feb 13

No "Ambiguous matches," "Uncertain dates," or "Source alerts" sections in
this issue.
