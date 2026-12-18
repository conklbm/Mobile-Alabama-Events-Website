# Review routine notes — 2026-12-18 (issue #38)

## Resolved automatically

- **#1285 Adult Christmas Crafternoon** (Eastern Shore Art Center, Dec 20) marked `not_cancelled`: still
  happening, confirmed via [Fox10 News, 2026-12-09](https://www.fox10tv.com/2026/12/09/christmas-crafternoon-eastern-shore-art-center/),
  which matches the listed date/time/price.

That's the only item I could resolve with confidence this run. Everything else below needs Brooks.

## Needs Brooks

### Unknown venue — scope question, not a confirmation question

**`TrainTastic Interactive Model Railroad Museum`** (#1802, #1803, #1805 — "The Polar Experience at
TrainTastic", "Holiday Lights at TrainTastic in Gulfport")

This is a real, well-documented attraction — formerly the Mississippi Coast Model Railroad Museum,
reopened under this name in 2023 — at **615 Pass Road, Gulfport, MS 39501**
([coastalmississippi.com listing](https://www.coastalmississippi.com/listings/traintastic/6379);
corroborated by local press: [WLOX](https://www.wlox.com/2023/06/16/worlds-largest-model-railroad-museum-opens-gulfport/?outputType=amp),
[Fox10](https://www.fox10tv.com/2023/07/12/traintastic-gulfport/)).

The problem: **Gulfport is in Mississippi**, roughly 70 miles west of Mobile, and doesn't fit any of
the site's defined regions. It's not in the core ring (Mobile/Eastern Shore), and it's not in the
outer ring either (`baldwin-coast` and `pensacola` in `data/settings.yaml` only cover the coast *east*
of Mobile — Gulfport is the opposite direction, in a different state, and farther than Pensacola). The
source is `themobmom`, a Mobile-area mom-blog calendar, which apparently treats it as a worthwhile
drive, similar in spirit to the outer-ring "draws" rule — but there's no region bucket for it right now.

This reads like the kind of "big question mark" the cloud routine is supposed to kick to you rather
than decide on its own (scope, not fact-confirmation). Recommendation:

- If you want it included: `venue traintastic "TrainTastic Interactive Model Railroad Museum" Gulfport`
  — but first decide whether it needs a new region/area (e.g. a `mississippi-coast` outer-ring area, or
  just tag it `coastal` and accept it'll show alongside Gulf Shores/Pensacola) — I didn't want to
  invent a regions value that isn't in the PRD's list.
- If you want it excluded: no action needed; it'll just stay queued and republish weekly without me
  re-flagging it as long as it's still in `venues.yaml`-less limbo (actually: it'll keep appearing in
  every week's review queue until it's either aliased or the source stops offering it — if you want it
  permanently ignored, `ignore 1802` / `ignore 1803` / `ignore 1805` each week, or ask me to add a
  standing suppression next run).

### Possibly cancelled — 27 items, mostly blocked by network policy

I could only clear one of the 27 "possibly cancelled" items (#1285, above). For the rest, this
session's network policy blocks direct requests to the relevant domains (`innovation-portal.com`,
`esartcenter.app.neoncrm.com`, `mobilemuseumofart.com`, `business.eschamber.com`, `mobilecountyal.gov`,
`mobile.org`, `ussalabama.com`, `exploreum.com` all returned 403 from the session's egress proxy —
"host not allowed for this session," not a site-side problem). WebSearch found press/aggregator
confirmation for only the one item above; for the rest it mostly surfaced *prior years'* editions of
recurring events, which doesn't confirm or deny the specific upcoming date. Per the routine's rules,
I'm leaving all of these alone rather than guessing. Ready-to-send commands once you (or an
unblocked session) check the actual source:

- `not-cancelled <id>` if still listed, `cancel <id>` if gone. IDs: 2163, 572, 645, 391, 1993, 392,
  646, 1532, 657, 1820, 1067, 1124, 1125, 2164, 1229, 1230, 1168, 1322, 1824, 1343, 1853, 2191, 1721,
  1753, 1760, 2165.

A couple of these are worth a second look beyond the cancel/not-cancel question:

- **#1229 "9th Annual King Cake-Off"** (Mobile Convention Center, listed Jan 15 2027): the source
  listing's own URL slug ends in `-2026-10-04`, which doesn't match the Jan 15 2027 date it's showing
  under. Past editions have run late Jan/early Feb, so Jan 15 is plausible, but the date mismatch in
  the source smells like an upstream parser issue on mobilecountyal.gov's side, not a cancellation —
  flagging in case it recurs across other mobile-county listings.
- **#2164 LA-AI Meetup (Jan 15 2027)** and **#2165 (Feb 19 2027)**: this meetup's own page describes
  its cadence as "last Friday of the month." Jan 15 and Feb 19 aren't last Fridays (Jan 29 and Feb 26
  are) — #1343 (Jan 29) does fit the stated pattern. Possibly scheduling drift at the source, not
  worth a cancel/not-cancel guess from me.
- **#1853 "STEM Wonderland"** (Gulf Coast Exploreum, Jan 30 2027): I couldn't find this event name
  anywhere — not on the Exploreum's own site, not in press. Worth a direct look; it may be a mislabeled
  or one-off listing from the source rather than a real named program.

### No ambiguous matches or uncertain dates this run.

### Source alert (not fixed, just flagged per routine rules)
- **92ZEW Weekend Rundown** pull failed (read timeout) this run and at the time I re-ran `process`.
  Could be transient; if it keeps happening, the parser may need a look.
