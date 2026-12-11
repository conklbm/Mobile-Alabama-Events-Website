# Review routine notes — 2026-12-11 (issue #35)

Note: this issue was already partly worked by an earlier run today (commit `a22a2f46`
added Dauphin Way United Methodist Church, Monte L. Moorer/Spring Hill Branch Library,
and The Outsider) — those don't need re-doing and aren't repeated below. This pass
picked up what was still in the live queue after that run.

## Resolved automatically

- **Virginia's Health Foods** — added to `data/venues.yaml` (slug `virginias-health-foods`),
  3055 Dauphin St, Mobile, AL 36606. The source record's venue field was blank, but the
  event title ("92ZEW Live! @ Virginia's Health Foods") names it; added a `force_publish`
  override for `#2228` since a blank raw field can't match an alias. Source:
  [Mobile Bay Magazine](https://mobilebaymag.com/?p=5463), corroborated by MapQuest listings.
- **`#1178` 17th Annual Charlie Brown Jazz Christmas Concert** (Soul Kitchen, Dec 11) —
  added to `not_cancelled` in `data/overrides.yaml`. Confirmed live tonight at 7:30 PM by
  [Fox10/WALA (2026-12-08)](https://www.fox10tv.com/2026/12/08/17th-annual-charlie-brown-jazz-christmas-concert/)
  and an independent ticket aggregator (eventticketscenter.com), both posted this week.

## Needs Brooks

**Unknown venues**

- `TrainTastic Interactive Model Railroad Museum` (6 occurrences: `#1794 #1795 #1801 #1802 #1803 #1805`,
  via themobmom) — this is a real place, but it's in **Gulfport, MS** (615 Pass Road, Gulfport,
  MS 39501 — [Coastal Mississippi](https://www.coastalmississippi.com/listings/traintastic/6379),
  [MapQuest](https://www.mapquest.com/us/mississippi/train-tastic-525333101)), ~60 miles west of
  Mobile. That's outside both of the site's defined rings (core: Mobile/Eastern Shore/Dauphin Island;
  outer: Baldwin coast, Pensacola — `pipeline/areas.py`). I didn't add it since there's no region
  tag that fits and I don't want to silently expand scope. Recommend: `ignore 1794 1795 1801 1802 1803 1805`
  if out of scope, or tell me what region/ring to file Mississippi Gulf Coast under if you want it
  covered going forward.
- `Location: Santa's Workshop, Alvin's Island` (`#1870` Elf Academy, via eastern-shore-chamber) —
  Alvin's Island is a real souvenir-shop chain, but it has multiple locations (100 W Beach Blvd,
  Gulf Shores AL 36542; 24949 Perdido Beach Blvd, Orange Beach AL 36561; at least one more in FL),
  and the raw venue string doesn't say which one. The source page (business.eschamber.com) isn't
  reachable from this session to check directly. Left unresolved rather than guess.
  Recommend: `ignore 1870`, or tell me which Alvin's Island location hosts the "Santa's Workshop"
  setup and I'll add it as `alias "Location: Santa's Workshop, Alvin's Island" = <slug>`.
- `(blank)` — `#1148` Young Professionals of Mobile December 2026 Social (mobilechamber) — the
  source's venue field is blank and I couldn't find this specific December 2026 social's venue via
  search (my.mobilechamber.com isn't reachable from this session either). Recommend: `ignore 1148`,
  or if you know the venue, `venue <slug> "<Name>" <City>` and I'll wire up a force_publish.
- `(blank)` — `#2228` 92ZEW Live! @ Virginia's Health Foods — venue resolved above (see "Resolved
  automatically"); this item may still show up in a future issue tagged `source_underdelivered`
  from 92ZEW's short pull — that's a separate, unaddressed source alert, not a venue problem.

**Possibly cancelled** — of the ~27 flagged this run, only `#1178` (above) had a clear, dated,
corroborating source. For the rest (Innovation Portal meetups, Eastern Shore Art Center classes,
Mobile Museum of Art Tuesday Teen Art Club, Saraland Mistletoe Market, Semmes Christmas Parade,
Mobile Convention Center tournaments, Fairhope First Friday Art Walk, Joe Jefferson Playhouse,
Semmes Camellia Festival, Ben May Main Library, Gulf Coast Exploreum STEM Wonderland), web search
turned up only past-year editions of each recurring event with no 2026/2027-dated confirmation
*or* cancellation notice — most of their own calendar domains (mobilecountyal.gov, eschamber.com,
mobilechamber.com, meetup.com, innovation-portal.com, mobilemuseumofart.com, esartcenter's NeonCRM
pages) aren't reachable from this session, same issue past runs hit. Leaving these for the two-miss
guard / your own check rather than guessing `cancelled` or `not_cancelled` with no real evidence.
`approve`/`cancel`/`not-cancel` as you see fit per item in the issue.

**Source alerts** (not actionable by this routine — reporting only):
- 92ZEW returned 34 events, expected ≥40.
- Eastern Shore Chamber of Commerce pull failed: 403 Forbidden.
- Mobile Chamber pull failed: 403 Forbidden, no successful pull since 2026-10-22 (>3 weeks).
