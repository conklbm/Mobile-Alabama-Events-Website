# Routine notes — 2026-12-24 (issue #39, run #35)

## Resolved automatically

Nothing this run. Every item in the queue turned out to need a judgment call —
see below. `data/venues.yaml` and `data/overrides.yaml` are unchanged.

**Tooling note:** this session's network policy blocks DNS resolution for the
venue/organizer domains that matter most for cancellation checks
(mobilemuseumofart.com, esartcenter.app.neoncrm.com, innovation-portal.com,
mobilecountyal.gov, ussalabama.com, business.eschamber.com, my.mobilechamber.com,
mobmom's own site). Only WebSearch worked, and it found nothing that could
confirm or deny any of the 25 "possibly cancelled" far-future dates below —
search engines simply haven't indexed pages that specific yet. If those
domains get allowed for this session, most of the "possibly cancelled" list
is probably resolvable automatically next time.

## Needs Brooks

### Unknown venues

- **TrainTastic Interactive Model Railroad Museum** (`#1805`, Holiday Lights at
  TrainTastic in Gulfport, Dec 26). Confirmed real: 615 Pass Road, Gulfport,
  **MS** 39501 (coastalmississippi.com, WLOX/Fox10 coverage of its 2023
  opening). It's a recurring item from The Mob Mom (Mississippi Gulf Coast
  source) — this is the first time it's actually shown up as a 1-item batch
  instead of a larger cluster, but it's been unresolved for 7+ weeks now. The
  real question isn't the venue's identity, it's scope: Gulfport, MS isn't in
  any of the site's region buckets (mobile / coastal / outer-ring). Does it
  belong on the Mobile Bay site at all?
  - If yes, add it as `regions: [coastal]` (closest fit) —
    `venue traintastic-gulfport "TrainTastic Interactive Model Railroad Museum" Gulfport`
  - If no — recommended —
    `ignore 1805` (and expect this to keep recurring weekly from The Mob Mom
    until the source is scoped down or this venue is permanently aliased to
    nothing)

- **"two locations: Martin Luther King Jr Plaza and Plaza Ferdinand"** (`#2416`,
  Palafox Market, Dec 26, from 92zew-rundown). This is Pensacola's long-running
  Saturday farmers market, historically run as two linked sites downtown:
  Palafox Market North at MLK Jr. Plaza and Palafox Market South at Plaza
  Ferdinand (downtownpensacola.com, visitpensacola.com). Pensacola is in the
  outer/coastal ring, so geography isn't the issue — two things are:
  (1) the raw venue string names two physical spots, not one, so a single
  venue alias is a simplification; (2) the only schedule pages I could find
  via search were dated 2025, so I can't confirm the two-site format is still
  how it runs for Dec 2026.
  - If you want it published as one listing —
    `venue palafox-market "Palafox Market" Pensacola` with alias
    `alias "two locations: Martin Luther King Jr Plaza and Plaza Ferdinand" = palafox-market`
  - Otherwise: `ignore 2416`

### Ambiguous match

- `#2380` **City of Mobile Celebrates Black History** — Sat Feb 27, 2027 —
  Mobile Museum of Art ↔ candidate `#2353` **2027 Black History Month
  Celebration**. The city ran a same-concept event in Feb 2026 ("Celebrating a
  Century of Black History," Feb 28 2026, Mobile Museum of Art), so an annual
  repeat is plausible, but I have no date/venue for `#2353` to compare against
  and found no 2027 announcement yet from the city.
  - If the same event: `merge 2380 2353` (or the reverse order, whichever id
    you want to keep)
  - If different: `never-merge 2380 2353`

### Possibly cancelled (25 items — all "unclear," see tooling note above)

All from recurring series (Innovation Portal's LA-AI Meetup / Prototyping Lab
/ Women Powered by AI, Eastern Shore Art Center classes, Fairhope First
Friday Art Walk, the annual King Cake-Off, Semmes Camellia Festival, USS
Alabama's Snowbird Lecture series, etc.) with dates far enough out (Dec 25 –
Feb 19) that neither WebSearch nor the blocked direct fetches turned up
confirmation either way. None looked cancelled — these read like ordinary
series where the organizer hasn't posted that specific future date yet,
which is the known false-positive pattern from the 2026-10-18 decision log
entry. Recommend leaving all as-is (no override) unless you want to spot
check a few yourself:

`#572` Tuesday Teen Art Club (Dec 22, Mobile Museum of Art) · `#645` Holiday
Extravaganza (Dec 23, Eastern Shore Art Center) · `#391` LA-AI Meetup (Dec 25,
Innovation Portal) · `#1993` Gulf Coast Holiday HS Basketball Classic (Dec 28,
Bishop State) · `#392` Prototyping Lab 3D Modeling Workshop (Dec 29,
Innovation Portal) · `#646` Sculpting the Figure (Jan 1, ESAC) · `#1532`
Fairhope First Friday Art Walk (Jan 1) · `#657` Painting with Pan Patels
(Jan 6, ESAC) · `#1820` Roman Street, 3 Performances (Jan 8, The People's
Room of Mobile) · `#1067` Sculpting the Figure (Jan 8, ESAC) · `#1124`
Prototyping Lab Open House Night (Jan 14, Innovation Portal) · `#1125` Women
Powered by AI (Jan 14, Innovation Portal) · `#2164` LA-AI Meetup (Jan 15,
Innovation Portal) · `#1229` 9th Annual King Cake-Off (Jan 15, Mobile
Convention Center) · `#1230` 'Steel Magnolias' (Jan 15, Joe Jefferson
Playhouse) · `#1168` Poppy's Preschool Paint Party (Jan 16, ESAC) · `#1322`
Semmes Camellia Festival 2027 (Jan 23) · `#1824` Teen Girls Self-Esteem Forum
(Jan 23, Ben May Main Library) · `#1343` LA-AI Meetup (Jan 29, Innovation
Portal) · `#1853` STEM Wonderland (Jan 30, Gulf Coast Exploreum) · `#2191`
Snowbird Lecture: USO in WWII (Feb 11, USS Alabama) · `#1721` Prototyping Lab
Open House Night (Feb 11, Innovation Portal) · `#1753` The Breakfast Club:
Women of Abstract Expressionism (Feb 13, Mobile Museum of Art) · `#1760`
Poppy's Preschool Paint Party (Feb 13, ESAC) · `#2165` LA-AI Meetup (Feb 19,
Innovation Portal)

Ready-to-send commands, if you check any of these yourself:
`not-cancelled <id>` to clear the flag, `cancel <id>` to confirm it's off.

### Source alerts (not touched — collector code, out of scope for this routine)

- **92ZEW** (`92zew`): 28 events returned, expected ≥40
- **Eastern Shore Chamber of Commerce**: 403 Forbidden on the Dec 1 calendar
  pull; no successful pull since 2026-11-26 (>3 weeks)
- **City of Gulf Shores**: 0 events returned, expected ≥2
- **Mobile County community calendar**: 39 events, expected ≥40 (just under)
- **Mobile Chamber**: 403 Forbidden; no successful pull since 2026-10-22
  (>8 weeks now — this one's been broken a while)
- **The Mob Mom**: 3 events returned, expected ≥10

### Uncertain dates

None in this issue.
