# Review routine notes — issue #37 (2026-12-17)

## Resolved automatically

Added 4 new venues to `data/venues.yaml` (verified by web research):

- **Foley Art Center** — 211 N McKenzie St, Foley, AL 36535 (`foleyartcenter.com`). Nonprofit gallery/school downtown, runs the annual Art in the Park show. Source: [Alabama Tourism Dept listing](https://alabama.travel/places-to-go/foley-art-center-3), [gulfshores.com](https://gulfshores.com/things-to-do/foley-art-center).
- **The Ruby Slipper Café (Mobile)** — 100 N Royal St, Mobile, AL 36602 (`therubyslippercafe.net`). New Orleans-based brunch chain's downtown Mobile location. Source: [Toast ordering page](https://www.toasttab.com/local/the-ruby-slipper-cafe-mobile), [Downtown Mobile Alliance](https://www.downtownmobile.org/ruby-slipper/).
- **Orange Beach Waterfront Park** — 26425 Canal Rd, Orange Beach, AL 36561. City park on Wolf Bay with a fishing pier and kids' park; hosts the Orange Beach Festival of Art. Source: [City of Orange Beach parks page](https://orangebeachal.gov/375/Waterfront-Park-Kids-Park).
- **Jacinto Port Trail System** — Alabama Forever Wild multi-use trail network off US-43 N via Station Ave, north Mobile County (no civic street address; trailhead at N 30.810888 W -88.062085). Source: [alabamaforeverwild.com](https://www.alabamaforeverwild.com/jacinto-port-trail-system).

Ran `pytest` (69 passed), YAML validation, `pipeline process` + `pipeline queue` after the edits — all 4 venues dropped off the `venue_unknown` list, no new errors introduced.

## Needs Brooks

**Out of scope, not added — `TrainTastic Interactive Model Railroad Museum`:** This is in **Gulfport, Mississippi** (615 Pass Road, Gulfport, MS 39501), not anywhere in Mobile/Baldwin County AL or the FL panhandle — outside the site's coverage area entirely. themobmom.com (a Mississippi/Alabama Gulf Coast mom blog) is apparently cross-posting Gulfport, MS events; this is the first time one has shown up in the queue. Two separate questions for you: (1) what to do with these 3 specific occurrences, and (2) whether `themobmom` as a source needs a filter to stop pulling MS events going forward (that's outside what I'm allowed to touch — `pipeline/collect.py` is collector code).
`ignore 1802` `ignore 1803` `ignore 1805`

**Possibly cancelled — could not verify, 22 items:** mobilemuseumofart.com, mobilecountyal.gov, business.eschamber.com, innovation-portal.com, and the Eastern Shore Art Center's NeonCRM portal (esartcenter.app.neoncrm.com) were all unreachable from this cloud session (DNS blocked by its network allowlist — same issue noted in issue #29's notes back in November). Web search turned up nothing conclusive for any of them either. Recommend you check each organizer's site directly; ready commands below once you know which way it goes (`not-cancelled <id>` if still listed, `cancel <id>` if gone):

- `#567` / `#572` Tuesday Teen Art Club, Mobile Museum of Art, Dec 15 / Dec 22 — `not-cancelled 567` / `not-cancelled 572` or `cancel 567` / `cancel 572`
- `#645` Holiday Extravaganza, Eastern Shore Art Center, Dec 23 — `not-cancelled 645` or `cancel 645`
- `#391` / `#1343` LA-AI Meetup, Innovation Portal, Dec 25 / Jan 29 — note Dec 25 is Christmas Day, so that one occurrence may just be skipped rather than cancelled outright — `not-cancelled 391` or `cancel 391`; `not-cancelled 1343` or `cancel 1343`
- `#1993` Gulf Coast Holiday HS Basketball Classic, Bishop State, Dec 28 — search only turned up the 2025 edition (held Dec 27–30, 2025); no 2026 edition found yet — `not-cancelled 1993` or `cancel 1993`
- `#392` / `#1124` / `#1721` Prototyping Lab workshops, Innovation Portal, Dec 29 / Jan 14 / Feb 11 — `not-cancelled <id>` or `cancel <id>`
- `#646` / `#1067` Sculpting the Figure, Eastern Shore Art Center, Jan 1 / Jan 8 — both share the same source URL (NeonCRM event 53403), so a check of that page only confirms the class series is alive, not this specific date — `not-cancelled <id>` or `cancel <id>`
- `#1532` Fairhope First Friday Art Walk, Jan 1 — falls on New Year's Day, may be skipped that month — `not-cancelled 1532` or `cancel 1532`
- `#657` Painting with Pan Patels, Jan 6 — listed venue "Downtown Fairhope" but the source link is an Eastern Shore Art Center NeonCRM page; may be a venue-mapping mismatch worth a look, separate from the cancellation question — `not-cancelled 657` or `cancel 657`
- `#1125` Women Powered by AI, Innovation Portal, Jan 14 — `not-cancelled 1125` or `cancel 1125`
- `#1229` 9th Annual King Cake-Off, Mobile Convention Center, Jan 15 — `not-cancelled 1229` or `cancel 1229`
- `#1230` 'Steel Magnolias', Joe Jefferson Playhouse, Jan 16 — `not-cancelled 1230` or `cancel 1230`
- `#1168` / `#1760` Poppy's Preschool Paint Party, Eastern Shore Art Center, Jan 16 / Feb 13 — same shared-URL caveat as the Sculpting the Figure pair above (NeonCRM event 61699) — `not-cancelled <id>` or `cancel <id>`
- `#1322` Semmes Camellia Festival 2027, Boys & Girls Clubs (Semmes), Jan 23 — `not-cancelled 1322` or `cancel 1322`
- `#1824` Teen Girls Self-Esteem Forum, Ben May Main Library, Jan 23 — `not-cancelled 1824` or `cancel 1824`
- `#1853` STEM Wonderland, Gulf Coast Exploreum, Jan 30 — `not-cancelled 1853` or `cancel 1853`
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Mobile Museum of Art, Feb 13 — `not-cancelled 1753` or `cancel 1753`

**Source alerts (no action taken, per instructions not to touch collector code):**
- 92ZEW returned 30 events, expected ≥40
- Eastern Shore Chamber of Commerce: pull failed, 403 Forbidden
- City of Gulf Shores: returned 0 events, expected ≥2
- Mobile Chamber: pull failed, 403 Forbidden; no successful pull since 2026-10-22 (>3 weeks)
- The Mob Mom: returned 8 events, expected ≥10

**Separate observation, not from this issue:** there are 19 open GitHub issues labeled `review` going back to issue #8 (2026-10-08) that never got closed — #8, #9, #12, #13, #14, #20–#24, #26, #28–#31, #33, #35, #36, plus today's #37. Each week's issue seems to stay open because it always has a handful of "possibly cancelled" items that can't be conclusively resolved (often due to the same network-access limits noted above), and the close-when-empty logic in `apply-config`/`review-commands` apparently never triggers as a result. Worth a look at whether that's intended behavior or a bug — right now it looks like the queue is effectively append-only rather than clearing out.
