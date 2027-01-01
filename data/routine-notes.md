# Review routine notes — issue #43 (2027-01-01)

## Resolved automatically

- **Seville Quarter** (new venue) — 130 E Government St, Pensacola, FL 32502. Historic
  multi-room entertainment complex in downtown Pensacola's Seville Historic District, a
  block from Seville Square (already in `venues.yaml` as a separate park). Source:
  [Downtown Pensacola business directory](https://downtownpensacola.com/businesses/seville-quarter)
  (130 E Government St), corroborated by Country Roads Magazine and Cvent; domain
  `sevillequarter.com` confirmed via search listings. Resolves `#2511` Pensacola Mardi
  Gras Kick-Off.

- **#1296 Liverpool Legends: The Complete Beatles Experience**, Saenger Theatre, Jan 21
  2027 — confirmed still on sale, 7:00 PM, across three independent ticket aggregators
  (Concerts50, EventTicketsCenter, RateYourSeats). Added to `overrides.yaml` `not_cancelled`.

- **#1183 'The Sixties Show'**, Saenger Theatre, Jan 13 2027 — confirmed still listed with
  active pricing ($56–58) on Vivid Seats' independent tour-date table. Added to
  `overrides.yaml` `not_cancelled`.

Re-ran `process` + `queue`: 21 open (down from the issue's original count). `pytest` (69
passed) and both YAML files validated clean.

## Needs Brooks

This run's "possibly cancelled" list was unusually large (21 items, vs. the single-digit
norm since issue #11's noise fixes) and spans many unrelated venues/sources at once
(Eastern Shore Art Center x5, Innovation Portal x5, mobilecountyal.gov x5, plus singles).
That pattern — many different sources each missing a handful of future-dated events two
runs running, rather than one source failing outright — reads more like a source-side
listing gap than real cancellations, but none of the venue/organizer sites below were
reachable from this session (network policy), and WebSearch alone couldn't independently
confirm most of them one way or the other. Worth a look if it recurs next week.

All 21 are currently held off the site by the cancellation gate. I didn't find a reliable
independent source confirming cancellation for any of them — only varying strength of
evidence that they're probably still happening. Recommendations below split into "fairly
confident it's fine" (`not-cancelled`) vs. "genuinely can't tell" (left in the queue,
source worth checking directly):

**Recommend `not-cancelled`** — established, multi-year recurring programs with no sign
of stopping; the miss looks like a listing/indexing gap, not a cancellation:
- `not-cancelled 1532` — Fairhope First Friday Art Walk (Jan 2): long-running monthly
  tradition, first Friday 6–8pm, usually at Eastern Shore Art Center; found no
  announcement of it stopping.
- `not-cancelled 2164 1343 2165` — LA-AI Meetup, Innovation Portal (Jan 15, Jan 29, Feb
  19): confirmed active recurring "Lower Alabama AI Meetup" (meetup.com/lower-alabama-ai-meetup),
  last-Friday-of-month pattern matches all three dates.
- `not-cancelled 1229` — 9th Annual King Cake-Off, Mobile Convention Center (Jan 15): 8
  straight annual editions (Fox10 covered #6–#8), proceeds benefit Big Brothers Big
  Sisters; exact 2027 date/venue just isn't published online yet.
- `not-cancelled 1322` — Semmes Camellia Festival (Jan 23): annual since at least 2022,
  same late-Jan/early-Feb window each year.
- `not-cancelled 2191` — Snowbird Lecture series, USS Alabama (Feb 11): this lecture
  series has run every Feb–March for years; 2027's specific lineup just hadn't been
  published when checked.
- `not-cancelled 1124 1721 1125` — Prototyping Lab Open House Night! (Jan 14, Feb 11) and
  Women Powered by AI (Jan 14), Innovation Portal: same recurring-programming venue as the
  confirmed LA-AI Meetup, no evidence of the program stopping.

**Genuinely can't tell — left in the queue, source worth a direct look:**
- `#646` / `#1067` Sculpting the Figure, `#648` Digital Illustration (TEENS), `#1168` /
  `#1760` Poppy's Preschool Paint Party, `#657` Painting with Pan Patels — all Eastern
  Shore Art Center classes on its NeonCRM portal, which wasn't reachable from this
  session; no way to confirm the 2027 class calendar. Worth checking esartcenter.org
  directly.
- `#1820` Roman Street (3 Performances), The People's Room of Mobile (Jan 8) — searched
  ticket aggregators; found only an Aug 2026 Roman Street date at this venue and a Dec
  2025 Saenger date, nothing for Jan 8 2027. Could be genuinely off; worth checking
  mobilecountyal.gov or the venue directly.
- `#1230` 'STEEL MAGNOLIAS' (Multiple Performances), Joe Jefferson Playhouse (Jan 16) — no
  2027 season listing found for this venue at all. Worth checking joejeffersonplayers.com.
- `#1824` Teen Girls Self-Esteem Forum, Ben May Main Library (Jan 23) — no independent
  confirmation found either way.
- `#1853` STEM Wonderland, Gulf Coast Exploreum (Jan 30) — no confirmation found; Exploreum
  runs similar-themed events periodically but nothing matched this title/date.
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Mobile Museum of Art (Feb
  13) — mobilemuseumofart.com wasn't reachable from this session; no independent
  confirmation found.

No ambiguous matches, uncertain dates, or source alerts in this issue.
