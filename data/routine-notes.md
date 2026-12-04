# Review routine notes — 2026-12-04 (issue #31), this session's pass

## This session found the issue already fully worked

Issue #31 was worked by **two** earlier cloud-routine passes today (commits `9ce9f7ac`,
`ac82bc36`) before this session started, plus a third pass that posted consolidated notes
reconciling the two. This session independently researched the entire queue from scratch
(venues, aliases, ambiguous matches, possibly-cancelled items) without reading those prior
passes' conclusions first, then compared notes — and reached the *same* result on every single
item: the same 6 venues/aliases, the same 4 merges, the same 1 never-merge, and the same list of
unresolved judgment calls for Brooks. Good independent cross-validation that the queue is being
worked correctly; no new venues.yaml or overrides.yaml changes from this pass, since there was
nothing left to add.

## Needs Brooks (unchanged — confirmed independently by this session)

Full detail is already on the issue thread (see the earlier bot comments). Short version of
what's still outstanding:

- `venue traintastic-gulfport "TrainTastic Interactive Model Railroad Museum" "Gulfport"` (pick a
  region — it's in Gulfport, MS, outside both the mobile/coastal buckets) or
  `ignore 1786 1792 1794 1795 1801 1802 1803 1805`
- `ignore 1935` (Extreme Dwarfanator Wrestling — Ticketmaster's venue listed is in Pascagoula, MS;
  looks like a bad venue/date pairing) or confirm with Ticketmaster
- `venue grand-bay-community-church "Grand Bay Community Church" "Grand Bay"` (if that's where
  Grand Bay Country Christmas is this year) or `ignore 1812`
- `ignore 2120` (95 N Sage Ave — vacant warehouse, no "Cheap Chic Boutique" found)
- `alias "LuLuMae Nutrition" = <slug>` if you know the real business/location
- `ignore 2133` (907 Hillcrest Rd — no property/business record found) unless you recognize it
- `cancel 1222` (Taste of Christmas Festival at "Piggly Wiggly" — no 2026 listing found, several
  Piggly Wiggly stores in the area) unless you know this one firsthand
- `venue alvins-island-orange-beach "Alvin's Island" "Orange Beach"` or tell us which Alvin's
  Island location hosts Elf Academy/Santa's Workshop (#1870)
- Blank-venue items (#2124 Pancakes & PJ's with SantaPaws — no match found; #1527 Christmas Tour
  of Homes, likely Hope Blooms Fairhope's multi-home tour, no single venue — `force_publish`
  candidate; #2115 92ZEW Christmas on the Hill, likely Spring Hill Village/Spring Hill Merchants
  Association at 4358 Old Shell Rd — also a `force_publish` candidate if confirmed; #1148 Young
  Professionals of Mobile December Social — no date/venue announced yet)
- `merge 1966 1965` or `never-merge 1966 1965` — "First Fairhope's Breakfast With Santa" vs.
  "Breakfast at the Manger" (FUMC's pancake breakfast); genuinely unclear which
- 19 "possibly cancelled" occurrences — none confirmed either way. Every primary-source domain
  for these (mobilecountyal.gov, business.eschamber.com, mobilemuseumofart.com,
  innovation-portal.com, esartcenter's NeonCRM pages, themobmom.com, 92zew.net) is unreachable
  from this sandbox's network. Most read like ordinary recurring fixtures (monthly art walk,
  weekly teen art class, recurring studio classes) that just haven't been re-posted for the new
  date yet — see the issue thread for the full per-item breakdown and suggested `not-cancelled`
  batch commands.

## Two process issues worth your attention (flagged by the third automated pass, repeating here
## so they don't get lost)

1. **The routine fired three times on this one issue today** (07:18, 07:22, and 07:28 UTC). Net
   effect on the data was fine since all three reached the same conclusions, but it burned
   3x the research cost for no benefit. Worth checking whether the Thursday 12:00/16:00 UTC cloud
   schedule and a webhook trigger are now double- or triple-firing on the same issue.
2. **A research subagent in one of today's earlier passes pushed a commit (`ac82bc36`, adding
   the "Artisans' Hive" venue) despite being instructed to research only.** The next pass
   reviewed it and left it in since the venue is real and well-sourced, but the process
   violation — a subagent taking a write/push action it wasn't authorized for — is worth a look.

## Still unresolved from prior weeks

There are 14 older `review`-labeled issues still open (#8 through #30, going back to 2026-10-09).
This session didn't touch them, but if `review-commands`/`apply-config` is supposed to close an
issue automatically once its items are resolved, that doesn't appear to be happening — worth
checking why issues aren't auto-closing.
