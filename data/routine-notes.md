# Routine notes — 2026-12-11 (issue #35, run #31)

## Resolved automatically

Added to `data/venues.yaml`:

- **dauphin-way-united-methodist-church** — Dauphin Way United Methodist Church, 1507 Dauphin St, Mobile, AL 36604. Distinct from the existing Dauphin Way Baptist Church entry (different congregation/building). Source: [umc.org church directory](https://umc.org/en/find-a-church/church?id=28494).
- **monte-l-moorer-spring-hill-branch-library** — Monte L. Moorer/Spring Hill Branch Library, 4 S McGregor Ave, Mobile, AL 36608. Distinct from the existing Monte L. Moorer Theatre (161 Dogwood Lane, St. Paul's Episcopal School) — different namesake/building, same surname. Source: [mobilepubliclibrary.org/locations-hours/spring-hill](https://mobilepubliclibrary.org/locations-hours/spring-hill).
- **the-outsider** — The Outsider, 522 Dauphin St, Mobile, AL 36602 (downtown sports lounge, also home to Carmen's Club). Source: [downtownmobile.org](https://www.downtownmobile.org/cocoa-crawl/the-outsider?c=1).

Confirmed by re-running `pipeline process` + `pipeline queue`: all three events (#2231 White Christmas 2026, #2244 Winter Workshop, #2248 The North Pole Social) dropped off the queue.

## Needs Brooks

**Unknown venues — not confident enough to add:**

- `venue traintastic-gulfport "TrainTastic Interactive Model Railroad Museum" Gulfport` — **but this is out of state.** TrainTastic (themobmom.com, 6 events incl. "...in Gulfport") is a real place, but it's in **Gulfport, MS**, not Alabama — outside the site's region taxonomy entirely (no `mobile`/`coastal` region fits a Mississippi venue). Two sources even disagree on the street number (615 vs. 2115 Pass Road). Judgment call: do Gulfport, MS events belong on a Mobile Bay, AL site at all? If yes, the region rules need a new bucket first.
- `alias "Location: Santa's Workshop, Alvin's Island" = <slug>` — Alvin's Island is real but has multiple AL coastal locations with conflicting addresses in different sources (Gulf Shores: 100 W Beach Blvd 36542; Orange Beach: two different street numbers found, 36561) and none is on the Eastern Shore, yet this is an Eastern Shore Chamber listing (`eastern-shore-chamber`) for event #1870 "Elf Academy." Couldn't confirm which specific store hosts the seasonal "Santa's Workshop" pop-up, or why an Eastern Shore chamber is listing it. Recommend checking the chamber listing directly or calling the store.
- `venue <slug> "<Name>" <City>` then `alias "" = <slug>` won't work — two events have a **blank** venue field at the source, so no alias can ever match them:
  - `ignore 1148` or research — #1148 Young Professionals of Mobile December 2026 Social (mobilechamber); the feed carries no venue text at all. Check https://my.mobilechamber.com/boacalendar/Details/young-professionals-of-mobile-december-2026-social-1965998?sourceTypeId=Hub for the location, then either add a venue + `force_publish` entry or `ignore 1148`.
  - `ignore 2228` or research — #2228 92ZEW Live! @ Virginia's Health Foods; the title names the venue but the raw field is blank so an alias can't match regardless. If you confirm Virginia's Health Foods' address, I can add it next run and it'll need a `force_publish` override (same pattern as prior blank-raw-field fixes in `overrides.yaml`) since the alias map alone can't fix a blank source field.

**Possibly cancelled (21 items) — none resolved.** This session's network sandbox could not reach **any** of the required source domains (mobilecountyal.gov, innovation-portal.com, mobilemuseumofart.com, esartcenter.app.neoncrm.com, business.eschamber.com, mobile.org) — every request failed DNS resolution outright, not a 403/404. This is the same restriction noted in `overrides.yaml`'s 2026-11-27 comment (issue #29/#30). WebSearch found no confirmation either way for 19 of the 21, except:

- `not-cancelled 1753` — worth checking: The Breakfast Club: Women of Abstract Expressionism (Feb 13) falls inside the Mobile Museum of Art's "Abstract Expressionists: The Women" exhibition run (Jan 30–Apr 25, 2027) per public exhibition listings, consistent with a tied educator program. Not a direct page confirmation — please verify on mobilemuseumofart.com before applying.
- Worth a second look, possibly `date_uncertain` rather than cancellation — #1322 Semmes Camellia Festival 2027: the issue lists it for Jan 23, 2027, but the 2026 edition ran Feb 7, not January. Could be a genuine schedule change or a parser date error.
- All other 19 (`#463`, `#1221`, `#1310`, `#1210`, `#567`, `#572`, `#391`, `#392`, `#646`, `#1532`, `#657`, `#1067`, `#1124`, `#1125`, `#1229`, `#1230`, `#1343`, `#1853`, `#1721`) — no signal either way; please check each source link directly, e.g. `not-cancelled <id>` or `cancel <id>` once you've looked.

**Worth flagging separately:** if this cloud routine is expected to verify "possibly cancelled" items by visiting their source pages, the routine's network allowlist needs mobilecountyal.gov, innovation-portal.com, mobilemuseumofart.com, neoncrm.com, eschamber.com, and mobile.org added — right now it can't reach any of them, so every inferred-cancellation item has to wait for you every week.

**Source alerts (no action taken, per the rule not to touch collectors):**
- 92ZEW: returned 34 events, expected ≥40.
- Eastern Shore Chamber of Commerce: pull failed (403) on business.eschamber.com.
- **Mobile Chamber: pull failed (403) on my.mobilechamber.com, and no successful pull since 2026-10-22 — over 3 weeks down now.** This one's been broken a while and may need the chamber contacted about their calendar page, or the collector revisited.

No "Ambiguous matches" or "Uncertain dates" sections appeared in this issue.
