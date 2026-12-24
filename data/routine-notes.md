# Routine notes — 2026-12-24 (issue #39, run #35)

## Resolved automatically

- **Ambiguous match merged:** `#2380` "City of Mobile Celebrates Black History" (city-of-mobile, tier A) ↔ `#2353`
  "2027 Black History Month Celebration" (visit-mobile, tier C). Same date (2027-02-27), same venue (Mobile Museum
  of Art), and the descriptions match line for line ("evolution of Black storytelling/voices from print to digital
  platforms"). Confirmed via `data/events.db` directly (both rows share `local_day` and `venue_key`), not just the
  issue text. Added `merge: [[2380, 2353]]` to `data/overrides.yaml`, keeping the tier-A City of Mobile listing.
  Re-ran `pipeline process`: `auto_resolved: 1`, and the ambiguous-matches section is now empty.

No unknown venues or possibly-cancelled items were confident enough to resolve this week — see below.

## Needs Brooks

**Environment limitation (new issue, affects everything below):** This cloud session's network access is an
allowlist, and it currently allows none of the venue/organizer/county sites (`mobilemuseumofart.com`,
`esartcenter.app.neoncrm.com`, `innovation-portal.com`, `ussalabama.com`, `mobilecountyal.gov`, even
`google.com` — confirmed by testing a WebFetch against it). Only web *search* works, not direct page fetches.
Prior routines hit the same wall for the chamber/mobilechamber/mobilesaenger domains (see `overrides.yaml`
comments on issue #29/#30) but could still cross-check via ticket aggregators and press. This week's "possibly
cancelled" items are mostly recurring programs at venues with no independent aggregator coverage (art-class
calendars, a local AI meetup), so search alone could not confirm "still listed" or "cancelled" for any of them.
**Recommend:** allow outbound fetches to `mobilemuseumofart.com`, `esartcenter.org` (and its `neoncrm.com`
booking subdomain), `innovation-portal.com`, `mobilecountyal.gov`, `ussalabama.com`, `business.eschamber.com`,
and `my.mobilechamber.com` in the session's network settings — that would let this routine actually open the
calendar pages instead of guessing from search snippets.

### Unknown venues
- `TrainTastic Interactive Model Railroad Museum` (`#1805`, themobmom, "Holiday Lights at TrainTastic in
  Gulfport"): real place — 615 Pass Road, Gulfport, MS (zip given as either 39501 or 39507 by different
  directories; phone (228) 284-5731), per Coastal Mississippi's tourism listing and 2023 WLOX coverage of its
  reopening. It's in Mississippi, well outside every region bucket the routine has rules for (not Mobile County
  or its neighbors, not Gulf Shores/Orange Beach/Foley/Pensacola/Perdido Key). themobmom apparently covers some
  out-of-footprint day-trip content. Your call on whether this belongs on the site at all, and if so what
  `regions:` to give it — I didn't want to invent a bucket.
  Reply: `venue traintastic-gulfport "TrainTastic Interactive Model Railroad Museum" Gulfport` (then tell me the
  region), or `ignore 1805` to drop it.
- `two locations: Martin Luther King Jr Plaza and Plaza Ferdinand` (`#2416`, 92zew-rundown, "Palafox Market"):
  this raw string is itself the source's way of saying the market runs at two separate sites in downtown
  Pensacola — Palafox Market **North** at Dr. Martin Luther King Jr. Plaza and Palafox Market **South** at Plaza
  Ferdinand (confirmed via downtownpensacola.com and visitpensacola.com). The Dec 26 listing doesn't say which
  half this occurrence is. I don't want to guess an address for a venue that's genuinely two places.
  Reply: `venue palafox-market-north "Palafox Market" Pensacola` and/or `venue palafox-market-south "Palafox
  Market" Pensacola` if you want both as venues (I can fill in addresses next run), plus `alias "two locations:
  Martin Luther King Jr Plaza and Plaza Ferdinand" = <whichever slug is right>` once you know which one 92ZEW
  means — or `ignore 2416`.

### Possibly cancelled (couldn't confirm either way — see environment note above)
- `#572` Tuesday Teen Art Club, Mobile Museum of Art, Dec 22 — search turned up only an old (2021) teen-class
  listing, nothing current. This date has already passed; if it's stuck in the queue rather than auto-resolved,
  may be worth a look regardless of the cancellation question.
  `approve 572` / `cancel 572` / `ignore 572`
- `#645` Holiday Extravaganza, Eastern Shore Art Center, Dec 23 — no matching program found; search surfaced a
  "Christmas Crafternoon" on Dec 20 instead, which may be a renamed/different event.
  `not-cancelled 645` / `cancel 645` / `ignore 645`
- `#391`, `#392`, `#1124`, `#1125`, `#2164`, `#1343`, `#2165`, `#1721` — Innovation Portal recurring programs
  (LA-AI Meetup, Prototyping Lab, Women Powered by AI). These are active ongoing series (Fox10 covered the
  3D Modeling Workshop in Aug 2026; meetup.com shows the LA-AI group active through early 2026) but I couldn't
  pull a page listing the specific future dates in the queue. This smells like the known false-positive pattern
  from the 2026-10-18 decision log (reschedule-vs-miss), but I can't confirm it without fetching
  innovation-portal.com directly.
  `not-cancelled <id>` for each if you know the series is still running, or `cancel <id>` / `ignore <id>`
- `#646`, `#1067` Sculpting the Figure; `#657` Painting with Pan Patels; `#1168`, `#1760` Poppy's Preschool Paint
  Party — all Eastern Shore Art Center classes. No current schedule found via search.
  `not-cancelled <id>` / `cancel <id>` / `ignore <id>`
- `#1532` Fairhope First Friday Art Walk, Jan 1 2027 — this is a standing monthly event (every first Friday,
  6–8pm, downtown Fairhope/Eastern Shore Art Center) with no sign it's stopping; its source (eastern-shore-chamber)
  is also in this week's source-alert list as 403-blocked and hasn't had a successful pull since Nov 26, so the
  "miss" is very likely the chamber feed being blocked, not a real cancellation.
  `not-cancelled 1532` if you agree, else `cancel 1532` / `ignore 1532`
- `#1820` Roman Street, The People's Room of Mobile, Jan 8 2027 — the only confirmed Roman Street date at this
  venue I could find was Aug 1 2026 (already past); no Jan 2027 date turned up anywhere, including ticket sites.
  `not-cancelled 1820` / `cancel 1820` / `ignore 1820`
- `#1229` 9th Annual King Cake-Off, Mobile Convention Center, Jan 15 2027 — this is Mobile's well-established
  annual Carnival-season fundraiser (8th annual ran Jan 23 2026); a 9th annual for Jan 2027 is entirely plausible
  but not yet confirmed anywhere I could reach.
  `not-cancelled 1229` / `cancel 1229` / `ignore 1229`
- `#1230` 'Steel Magnolias', Joe Jefferson Playhouse, Jan 15 2027 — found several other theaters staging this
  play in 2027 but nothing from Joe Jefferson Playhouse itself.
  `not-cancelled 1230` / `cancel 1230` / `ignore 1230`
- `#1322` Semmes Camellia Festival, Jan 23 2027 — this is an annual City of Semmes event (2026 edition ran Feb 7
  at the Semmes Boys & Girls Club); no 2027 date published yet that I could find.
  `not-cancelled 1322` / `cancel 1322` / `ignore 1322`
- `#1824` Teen Girls Self-Esteem Forum, Ben May Main Library, Jan 23 2027 — no independent coverage found either
  way.
  `not-cancelled 1824` / `cancel 1824` / `ignore 1824`
- `#1853` STEM Wonderland, Gulf Coast Exploreum, Jan 30 2027 — its only source, mobile.org, is JS-rendered (see
  `docs/TODO.md`), so there's nothing for this routine to cross-check against; no outside mention of this event
  name found either.
  `not-cancelled 1853` / `cancel 1853` / `ignore 1853`
- `#2191` Snowbird Lecture: "Home Away from Home: The USO in World War II", USS Alabama, Feb 11 2027 — the
  Snowbird Lecture series itself is a confirmed annual Feb/March Thursday program at the park, but I found no
  mention of this specific talk title; prior seasons' topic lists don't include it either.
  `not-cancelled 2191` / `cancel 2191` / `ignore 2191`
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Mobile Museum of Art, Feb 13 2027 — no
  independent confirmation found.
  `not-cancelled 1753` / `cancel 1753` / `ignore 1753`

### Source alerts (not touched — pipeline code is out of scope for this routine)
- **92ZEW** returned 28 events, expected ≥40
- **Eastern Shore Chamber of Commerce**: pull failing with 403 since before Nov 26 (>3 weeks)
- **City of Gulf Shores**: returned 0 events, expected ≥2
- **Mobile County community calendar**: returned 39 events, expected ≥40 (1 short)
- **Mobile Chamber**: pull failing with 403 since before Oct 22 (>3 weeks) — this is issue `#40`, opened
  separately; its own alert text is the same as the one above
- **The Mob Mom**: returned 3 events, expected ≥10

### Housekeeping note
There are ~20 open `review`-labeled issues going back to October 8 (#8 through #38) that never got closed, plus
several open source-alert issues. Worth a look at whether `apply-config`/`review-commands` are actually closing
issues once a week's items are cleared, since none of the ones I can see from here show a close.
