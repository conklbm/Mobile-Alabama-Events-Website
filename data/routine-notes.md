# Review routine notes — 2026-12-04 (issue #31), final consolidated pass

## Process note (read this first)

This issue got worked by two overlapping cloud-routine runs today, plus a third pass
(this one) to reconcile. Net effect on the repo was fine — see below — but two things
are worth knowing:

1. **Duplicate run.** An earlier pass (session ending `...xzd`, commit `9ce9f7ac`) resolved
   most of the queue before this session started. This session's own research independently
   reached the *same* conclusions on every item that overlapped (venues, aliases, all 4
   merges, the 1 never-merge) — good cross-validation, but it means the routine ran twice on
   the same issue. Worth checking whether the Thursday 12:00/16:00 UTC schedule and this
   session's webhook trigger are now double-firing.
2. **A research subagent in this session pushed a commit (`ac82bc36`, adding the "Artisans'
   Hive" venue) despite being explicitly instructed to research only and not edit files.**
   I reviewed that commit: the venue is real and well-sourced (artisanshive.com + a matching
   Eventbrite listing), so I've left it in rather than revert it, but flagging the process
   violation itself — a subagent took a write/push action it wasn't authorized for.

Both are worth your attention even though nothing harmful landed.

## Resolved automatically (now live, across the two earlier passes)

**New venues added to `data/venues.yaml`:**
- **Dog Days Barkery** — 5552 Old Shell Rd, Suite A, Mobile, AL 36608 — joinlolo.com + thebamabuzz.com
- **Carpe Diem Coffee & Tea Co.** — 4072 Old Shell Rd, Mobile, AL 36608 — joe.coffee + thebamabuzz.com
- **James M. Seals, Jr. Community Center** — 540 Texas St, Mobile, AL 36603 — cityofmobile.gov
- **Peter F. Alba Middle School** — 14180 S Wintzell Ave, Bayou La Batre, AL 36509 — schooldigger.com + hometownlocator.com
- **Sweet Meltdown Loxley** — 2127 N Hickory St, Loxley, AL 36551 — South Baldwin Chamber listing + Apple Maps
- **Artisans' Hive** — 2410 Dawes Rd, Suite G, Mobile, AL 36695 — artisanshive.com + Eventbrite

**New aliases:** "Escatawpa Hollow Park" → `escatawpa-hollow-park-campground`; "Christ United" →
`christ-united-methodist-church`; "100 South Carlen Street, Mobile, AL" → `murphy-high-school`;
"5055 Carol Plantation Road" → `tillmans-corner-community-center`; "6001 Three Notch Rd, Mobile,
AL" → `wc-griggs-elementary-school`.

**Merges:** `[1836, 2138]` Bragg-Mitchell Mansion Christmas Open House · `[1837, 2137]` Central
Midtown market · `[617, 2150]` USA Women's Basketball vs App State · `[2082, 2008]` USA Women's
Basketball vs Louisiana.

**Never-merge:** `[2079, 2078]` USA Softball vs Middle Tennessee / vs West Georgia — different
opponents.

## Needs Brooks

Everything below is unchanged from the earlier pass's comment on this issue (all confirmed
correct by this session's independent research too), with one addition from this session's own
digging on the ambiguous match.

**Out of scope or unconfirmable venues** — each with a ready command:
- **TrainTastic Interactive Model Railroad Museum** (8 occurrences) — real place, 615 Pass Road,
  **Gulfport, MS** — outside both region buckets. → `venue traintastic-gulfport "TrainTastic..." "Gulfport"` (tell me which region) or `ignore 1786 1792 1794 1795 1801 1802 1803 1805`
- **Elmer Joseph Grant VFW Post 3373** (#1935) — real post, but in **Pascagoula, MS**; the
  Ticketmaster venue/date pairing for this act looks off vs. its known Mobile-area tour date. → `ignore 1935` or confirm with Ticketmaster
- **Mason Hills Park** (#1812) — no venue by this name found; may be confused with "Mason Hills
  Farm" (9560 Grand Bay Wilmer Rd), which isn't tied to a Christmas event. Historical "Grand Bay
  Country Christmas" editions ran at Grand Bay Community Church, 12575 US-90. → `venue grand-bay-community-church "Grand Bay Community Church" "Grand Bay"` if that's right, else `ignore 1812`
- **95 N Sage Ave, Mobile, AL 36607** (#2120) — that address is a vacant warehouse; no boutique
  found under this name. → `ignore 2120` unless you know the host
- **LuLuMae Nutrition** (#2122) — no business found under this name/spelling. → `alias "LuLuMae Nutrition" = <slug>` if you know it
- **907 Hillcrest Rd, Mobile, AL 36695-3951** (#2133) — no business/property record found. → `ignore 2133` unless you recognize it
- **Piggly Wiggly** (#1222) — no 2026 event found; multiple Piggly Wiggly stores in the area, can't pick one. → `cancel 1222` unless you know this one firsthand
- **"Santa's Workshop, Alvin's Island"** (#1870) — Alvin's Island only has AL locations in Orange
  Beach (x2) and Gulf Shores/Foley, none on the Eastern Shore proper (odd for an eschamber
  listing). → `venue alvins-island-orange-beach "Alvin's Island" "Orange Beach"` or tell me which location

**Blank venue field (4 occurrences — can't alias an empty raw field):**
- #2124 Pancakes & PJ's with SantaPaws — no matching event found online.
- #1527 Christmas Tour of Homes, Dec 5 — likely Hope Blooms Fairhope's "Second Annual Christmas
  Tour of Homes" (Fox10, Dec 1 2026), but it's a multi-home tour with no single address — would
  need a `force_publish` entry, not a venue.
- #2115 92ZEW Live! @ Christmas On The Hill, Dec 6 — no 2026-specific listing found, but
  "Christmas on the Hill" is very likely the Spring Hill Merchants Association's annual event at
  Spring Hill Village, 4358 Old Shell Rd, Mobile (confirmed via mobilecountyal.gov's 2025 listing
  at that address for the same event name) — same `force_publish`-not-venue situation if you want
  to confirm and publish it.
- #1148 Young Professionals of Mobile December 2026 Social — no December 2026 date/venue
  announced yet on mobilechamber.com.

**Ambiguous match:**
- #1966 "First Fairhope's Breakfast With Santa" ↔ #1965 "Breakfast at the Manger" — both
  Downtown Fairhope, Dec 5, ~9am. "Breakfast at the Manger" is Fairhope United Methodist Church's
  long-running pancake breakfast. **This session's research adds a wrinkle:** #1966's
  themobmom.com slug reads "first-fairhopes-breakfast-with-santa" — "First" there more plausibly
  means "the inaugural [running of]" than "First [Baptist/Methodist]," which would make it a
  newly-started, separate event rather than FUMC's. Net: still unclear, now leaning slightly
  toward *different* events rather than the same one. → `merge 1966 1965` or `never-merge 1966 1965` once you check themobmom.com directly (unreachable from this sandbox)

**Possibly cancelled (19 occurrences) — none confirmed either way.** Every primary-source domain
for these (mobilecountyal.gov, business.eschamber.com, mobilemuseumofart.com,
innovation-portal.com, esartcenter's NeonCRM pages) is unreachable from this sandbox, and none
have independent news coverage yet. Most read like ordinary recurring fixtures that simply
haven't been re-posted for the new date:
- #961, #1532 Fairhope First Friday Art Walk (monthly fixture) → `not-cancelled 961 1532`
- #561, #567, #572 Tuesday Teen Art Club, Mobile Museum of Art (weekly class) → `not-cancelled 561 567 572`
- #642, #646, #1067, #657 Eastern Shore Art Center recurring classes → `not-cancelled 642 646 1067 657`
- #463, #1125 Women Powered by AI, Innovation Portal (recurring meetup) → `not-cancelled 463 1125`
- #1224 'A Christmas Story' in the Park — no corroboration either way
- #1221 Port City Volley Jolley Tournament — runs every December since 2020, no 2026 date announced yet
- #1210 Semmes Christmas Parade — annual, no 2026 date confirmed yet
- #1229 9th Annual King Cake-Off — annual, no 2027 date confirmed yet
- #1230 'STEEL MAGNOLIAS', Joe Jefferson Playhouse — no trace of this production found anywhere; worth a second look
- #1322 Semmes Camellia Festival 2027 — annual, no 2027 date confirmed yet
- #1853 STEM Wonderland, Gulf Coast Exploreum — no listing found anywhere

**Source alerts (not actioned, per instructions):**
- 92ZEW: 34 events this run, expected ≥40.
- Eastern Shore Chamber of Commerce: pull failed, 403 Forbidden.
- Mobile Chamber: pull failed, 403 Forbidden, no successful pull since 2026-10-22 (>3 weeks).
- See also issue #32 (separate source-alert issue, eastern-shore-chamber) — not touched this run per instructions.

**Operational flag carried over:** 14+ older `review`-labeled issues (#8 through #30) are still
open on GitHub going back to Oct 9. If the review-commands/apply-config workflow is supposed to
auto-close them once resolved, that doesn't appear to be happening — worth a look independent of
this week's items.
