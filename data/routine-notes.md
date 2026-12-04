# Review routine notes — 2026-12-04 (issue #31)

## Resolved automatically

**New venues added to `data/venues.yaml`:**
- **Dog Days Barkery** — 5552 Old Shell Rd, Suite A, Mobile, AL 36608. Source: [joinlolo.com merchant listing](https://www.joinlolo.com/merchants/dog-days-barkery-mobile-al-36608), corroborated by [thebamabuzz.com](https://thebamabuzz.com/4-mobile-shops-to-support-on-mom-pop-business-day).
- **Carpe Diem Coffee & Tea Co.** — 4072 Old Shell Rd, Mobile, AL 36608. Source: [joe.coffee](https://joe.coffee/locations/al/mobile/carpe-diem-coffee-and-tea-company-mobile/), corroborated by [thebamabuzz.com](https://thebamabuzz.com/an-inside-look-at-mobiles-award-winning-carpe-diem-coffee-tea-co-6-things-to-know).
- **James M. Seals, Jr. Community Center** — 540 Texas St, Mobile, AL 36603. Source: [cityofmobile.gov](https://www.cityofmobile.gov/parks-rec/james-seals-community-center-park).
- **Peter F. Alba Middle School** (raw name "Alba Middle School") — 14180 S Wintzell Ave, Bayou La Batre, AL 36509. Source: [schooldigger.com](https://schooldigger.com/go/AL/schools/0237000895/school.aspx), [hometownlocator.com](https://alabama.hometownlocator.com/schools/profiles,n,peter%20f%20alba%20middle%20school,z,36509,t,pb,i,1000090.cfm).
- **Sweet Meltdown Loxley** — 2127 N Hickory St, Loxley, AL 36551. Source: South Baldwin Chamber of Commerce member listing, corroborated by Apple Maps.

**New aliases added to existing venues:**
- "Escatawpa Hollow Park" → `escatawpa-hollow-park-campground` (15551-B Moffett Road, Wilmer). Source: [mobilecountyal.gov](https://mobilecountyal.gov/government/departments/parks/escatawpa-campground).
- "Christ United" → `christ-united-methodist-church` (6101 Grelot Rd, Mobile). Source: City of Mobile 2022 holiday guide + [pewsearch.com](https://www.pewsearch.com/churches/christ-united-church-mobile-al).
- "100 South Carlen Street, Mobile, AL" → `murphy-high-school` (same address already on file). Source: Wikipedia, MCPSS career fair page.
- "5055 Carol Plantation Road" → `tillmans-corner-community-center` (same address already on file). Source: mobilecountyal.gov historical listings, Fox10.
- "6001 Three Notch Rd, Mobile, AL" → `wc-griggs-elementary-school` (same address already on file, notes already say "In the Tillman's Corner area of Mobile" — this is the parade's gathering point).

**Ambiguous matches resolved in `data/overrides.yaml`:**
- `merge: [1836, 2138]` — Bragg-Mitchell Mansion Christmas Open House: venue's own listing vs. mobile-county's generic duplicate, same event.
- `merge: [1837, 2137]` — Central Midtown market, Dec 12: this year's "Holiday Open House and Market" name is the same monthly market already canonicalized as 1837.
- `merge: [617, 2150]` — South Alabama Women's Basketball vs. App State: USA's own listing vs. visit-mobile's generic duplicate, same game.
- `merge: [2082, 2008]` — South Alabama Women's Basketball vs. Louisiana: "Louisiana" and "Louisiana Lafayette Ragin' Cajuns" are the same school's current athletics branding; same game under two source names.
- `never_merge: [2079, 2078]` — South Alabama Softball vs. Middle Tennessee and vs. West Georgia are different opponents.

## Needs Brooks

**Unknown venues — couldn't confirm, or confirmed but out of scope:**
- **TrainTastic Interactive Model Railroad Museum** (8 occurrences, #1786 etc.) — real place, 615 Pass Road, **Gulfport, MS**. That's outside every region bucket in the CLAUDE.md rules (not AL, not Pensacola/Perdido Key). Your call whether it belongs on the site at all. → `venue traintastic-gulfport "TrainTastic Interactive Model Railroad Museum" "Gulfport"` (tell me which region) or `ignore 1786 1792 1794 1795 1801 1802 1803 1805`
- **Elmer Joseph Grant VFW Post 3373** (#1935, Extreme Dwarfanator Wrestling, Dec 8) — real VFW post, but it's in **Pascagoula, MS**, not Mobile. Public tour trackers show this act's only nearby Mobile-area date as Oct 29, 2026 at a different venue (Electric Piano Parlor), not Dec 8 — the Ticketmaster listing's venue/date pairing looks off. → `ignore 1935` or confirm directly with Ticketmaster
- **Mason Hills Park** (#1812, Grand Bay Country Christmas, Dec 4) — couldn't confirm a venue by this name. Found "Mason Hills Farm," 9560 Grand Bay Wilmer Road, Grand Bay, AL, which hosted an unrelated October BBQ event — no 2026 Christmas event listing ties it to that address. → `venue mason-hills-farm "Mason Hills Farm" "Grand Bay"` if you can confirm it's the same site, else `ignore 1812`
- **95 N Sage Ave, Mobile, AL 36607** (#2120, Cheap Chic Boutique Fundraiser) — that address is a vacant warehouse per commercial listings; no boutique by that name found anywhere online. → `ignore 2120` unless you know the host
- **LuLuMae Nutrition** (#2122, Cookies with Santa) — no business by this name found online under any spelling I tried. → `alias "LuLuMae Nutrition" = <slug>` if you know the real spelling/location
- **Artisans' Hive** (#2131, ceramic gingerbread event) — no business by this name found online. Same ask as above.
- **907 Hillcrest Rd, Mobile, AL 36695-3951** (#2133, Photos with Santa) — no property record or business found at that exact address.
- **Piggly Wiggly** (#1222, Taste of Christmas Festival, Dec 6) — flagged both unknown-venue *and* possibly-cancelled. No 2026 event by this name found anywhere, and Mobile has several Piggly Wiggly stores, so I can't pick one. → `cancel 1222` unless you know this one firsthand
- **"Location: Santa's Workshop, Alvin's Island"** (#1870, Elf Academy, Dec 12, eastern-shore-chamber) — Alvin's Island is real, but its only Alabama locations are Orange Beach (x2) and Gulf Shores/Foley — none on the Eastern Shore proper, which is odd for an Eastern Shore Chamber listing. → `venue alvins-island-orange-beach "Alvin's Island" "Orange Beach"` (or tell me which location)
- **Blank venue field** (4 occurrences — alias can't match an empty raw field, same issue as the `force_publish` entries already in overrides.yaml):
  - #2124 Pancakes & PJ's with SantaPaws (themobmom) — no matching event found online.
  - #1527 Christmas Tour of Homes (eastern-shore-chamber, Dec 5) — likely the "Second Annual Christmas Tour of Homes" in Fairhope/Point Clear run by Hope Blooms Fairhope ([Fox10](https://www.fox10tv.com/2026/12/01/second-annual-christmas-tour-homes/)), but it's a multi-home tour with no single venue address. → add a `force_publish` entry if you want it live without a venue.
  - #2115 92ZEW Live! @ Christmas On The Hill — no matching 2026 event found.
  - #1148 Young Professionals of Mobile December 2026 Social (mobilechamber) — no December 2026 date/venue announced yet on mobilechamber.com as of this run.

**Ambiguous match left open:**
- #1966 "First Fairhope's Breakfast With Santa" ↔ #1965 "Breakfast at the Manger" — both Downtown Fairhope, Dec 5, ~9am. "Breakfast at the Manger" is confirmed as Fairhope United Methodist Church's annual pancake breakfast (8:30-10:30am). Plausibly the same event under a generic aggregator title, but not certain enough to merge on my own. → `merge 1966 1965` if it's the same breakfast, else `never-merge 1966 1965`

**Possibly cancelled (19 occurrences) — none confirmed either way.** The primary sources for these (mobilecountyal.gov, business.eschamber.com, mobilemuseumofart.com, innovation-portal.com, esartcenter's NeonCRM pages) aren't reachable from this session, and none have independent 2026/2027 news coverage yet. Most read like ordinary recurring fixtures that simply haven't been re-posted for the new date — recommending `not-cancelled` on the ones with a long, well-documented recurring history; leaving the rest as genuine judgment calls:
- #961, #1532 Fairhope First Friday Art Walk (monthly fixture) → `not-cancelled 961 1532`
- #561, #567, #572 Tuesday Teen Art Club, Mobile Museum of Art (weekly class) → `not-cancelled 561 567 572`
- #642, #646, #1067, #657 Eastern Shore Art Center recurring classes (Woodfire / Sculpting the Figure / Painting with Pan Patels) → `not-cancelled 642 646 1067 657`
- #463, #1125 Women Powered by AI, Innovation Portal (recurring meetup) → `not-cancelled 463 1125`
- #1224 'A Christmas Story' in the Park, Azalea City Golf Course — no corroboration found either way
- #1221 7th Annual Port City Volley Jolley Christmas Volleyball Tournament, Mobile Convention Center — runs every December since 2020 (2025 ran Dec 12-14), but no 2026 date announced yet
- #1210 Semmes Christmas Parade — annual, no 2026 date confirmed yet
- #1229 9th Annual King Cake-Off, Mobile Convention Center — annual (8th ran Jan 2026), no 2027 date confirmed yet
- #1230 'STEEL MAGNOLIAS', Joe Jefferson Playhouse — found no trace of this production anywhere; worth a second look
- #1322 Semmes Camellia Festival 2027 — annual (ran Feb 2026), no 2027 date confirmed yet
- #1853 STEM Wonderland, Gulf Coast Exploreum — no listing found anywhere

**Source alerts (not actioned, per instructions):**
- 92ZEW: 34 events this run, expected ≥40.
- Eastern Shore Chamber of Commerce: pull failed, 403 Forbidden.
- Mobile Chamber: pull failed, 403 Forbidden, no successful pull since 2026-10-22 (>3 weeks now).

**One more thing worth a look:** there are 14 older `review`-labeled issues still open (#8 through #30, going back to Oct 9). Not something I touched this run, but if the review-commands/apply-config workflow is supposed to close them automatically, it looks like that's not happening.
