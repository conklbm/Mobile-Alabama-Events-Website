# Review routine notes — issue #37 (2026-12-17), follow-up pass 2026-12-18

Issue #37 was already worked by this routine on 2026-12-17 (4 venues added, TrainTastic
reported out of scope, 22 cancellation checks reported unverifiable). This pass re-checked
the queue as it stands today and resolved one more item; everything else from that prior
report is still in the same state.

## Resolved automatically

- **Cancellation cleared — `#1768` Tab Benoit w/ Duane Betts, Southern Gentlemen Tour,
  Saenger Theatre, Feb 11 2027, 8:00 PM.** Primary source (Ticketmaster) missed it two
  runs running, but the show is independently confirmed still on sale across Ticketmaster's
  own venue page, Live Nation, AXS, JamBase and TicketSmarter — part of a nationally
  announced co-headlining tour (announced by JamBase 2026-10-27), Mobile date between
  Birmingham (Feb 10) and Dothan (Feb 12). Added `1768` to `not_cancelled:` in
  `data/overrides.yaml`. Source: [Ticketmaster venue listing](https://www.ticketmaster.com/saenger-theatre-mobile-boletos-mobile/venue/221713), [Live Nation](https://www.livenation.com/event/G5viZ_4hLHvcD/tab-benoit-w-duane-betts-the-southern-gentlemen-tour), [JamBase tour announcement](https://www.jambase.com/article/tab-benoit-duane-betts-tour-dates-2027).

No new unknown venues this pass — `TrainTastic Interactive Model Railroad Museum` (`#1802`,
`#1803`, `#1805`) is the only `venue_unknown` item left, and it's the same Gulfport, MS
museum reported out of scope last time (see "Needs Brooks" below; unchanged).

Ran `pytest` (69 passed), YAML validation, and `pipeline process` + `pipeline queue` after
the edit — `#1768` dropped off the queue, no new errors, no regressions. Queue went from
63 open to 60 open.

## Needs Brooks

**Still unresolved — `TrainTastic Interactive Model Railroad Museum` (`#1802`, `#1803`,
`#1805`), same as last week.** This is in Gulfport, Mississippi (615 Pass Road, Gulfport,
MS 39501) — outside Mobile/Baldwin County AL and the FL panhandle entirely.
`themobmom.com` is cross-posting a Gulfport, MS event; this is still the only MS item
that's shown up. Not added to `venues.yaml` (out of scope), and I can't touch
`pipeline/collect.py` to filter the source. Ready commands: `ignore 1802` `ignore 1803`
`ignore 1805`. If you want `themobmom` filtered to AL/FL Gulf Coast going forward, that's
a collector-code change someone will need to make by hand.

**Possibly cancelled — still can't verify, 29 items (22 carried over from last week + 7
new this week).** Same root cause as last week: mobilemuseumofart.com, mobilecountyal.gov,
business.eschamber.com, innovation-portal.com, esartcenter.app.neoncrm.com and
ussalabama.com are all outside this cloud session's network allowlist (confirmed again
today — direct fetch and WebFetch both refused with "not allowed for this session").
Web search turned up nothing conclusive for any of them this time either — mostly stale
listings from prior years, or (for the recurring Innovation Portal / Eastern Shore Art
Center classes) no independent coverage at all beyond the source itself. Recommend you
check each organizer's site directly; ready commands below (`not-cancelled <id>` if still
listed, `cancel <id>` if gone):

- `#567` / `#572` Tuesday Teen Art Club, Mobile Museum of Art, Dec 16 / Dec 23 — `not-cancelled 567` / `not-cancelled 572` or `cancel 567` / `cancel 572`
- `#1285` Adult Christmas Crafternoon, Eastern Shore Art Center, Dec 20 — `not-cancelled 1285` or `cancel 1285`
- `#645` Holiday Extravaganza, Eastern Shore Art Center, Dec 23 — `not-cancelled 645` or `cancel 645`
- `#2163` / `#391` / `#2164` / `#1343` / `#2165` LA-AI Meetup, Innovation Portal, Dec 18 / Dec 25 / Jan 15 / Jan 29 / Feb 19 — note Dec 25 is Christmas Day, so that occurrence may just be skipped rather than cancelled — `not-cancelled <id>` or `cancel <id>` for each
- `#1993` 2026 Gulf Coast Holiday HS Basketball Classic, Bishop State, Dec 28 — search only turned up the 2025 edition; no 2026 edition found yet — `not-cancelled 1993` or `cancel 1993`
- `#392` / `#1124` / `#1721` Prototyping Lab workshops, Innovation Portal, Dec 29 / Jan 14 / Feb 11 — `not-cancelled <id>` or `cancel <id>`
- `#646` / `#1067` Sculpting the Figure, Eastern Shore Art Center, Jan 1 / Jan 8 — share the same source URL (NeonCRM event 53403), so a check of that page only confirms the class series is alive, not this specific date — `not-cancelled <id>` or `cancel <id>`
- `#1532` Fairhope First Friday Art Walk, Jan 1 — falls on New Year's Day, may be skipped that month — `not-cancelled 1532` or `cancel 1532`
- `#657` Painting with Pan Patels, Jan 6 — listed venue "Downtown Fairhope" but the source link is an Eastern Shore Art Center NeonCRM page; may be a venue-mapping mismatch worth a look, separate from the cancellation question — `not-cancelled 657` or `cancel 657`
- `#1820` Roman Street (3 Performances), The People's Room of Mobile, Jan 8 — ticket aggregators (Songkick, Bandsintown, ConcertFix) show no Mobile date past Aug 1 2026 and no 2027 Roman Street dates anywhere yet; could mean not-yet-announced rather than cancelled — `not-cancelled 1820` or `cancel 1820`
- `#1125` Women Powered by AI, Innovation Portal, Jan 14 — `not-cancelled 1125` or `cancel 1125`
- `#1229` 9th Annual King Cake-Off, Mobile Convention Center, Jan 15 — prior editions (7th, 8th) were both at the Convention Center in late Jan/early Feb, so the pattern fits, but nothing confirms a 9th edition yet — `not-cancelled 1229` or `cancel 1229`
- `#1230` 'Steel Magnolias', Joe Jefferson Playhouse, Jan 16 — found no mention of this title on the Playhouse's own season listings; closest matches are productions at other theaters entirely — worth a second look at whether this is a source mis-match, not just a cancellation question — `not-cancelled 1230` or `cancel 1230`
- `#1168` / `#1760` Poppy's Preschool Paint Party, Eastern Shore Art Center, Jan 16 / Feb 13 — same shared-URL caveat as Sculpting the Figure above (NeonCRM event 61699) — `not-cancelled <id>` or `cancel <id>`
- `#1322` Semmes Camellia Festival 2027, Boys & Girls Clubs (Semmes), Jan 23 — 2026 edition was Feb 7, so a late-Jan 2027 date is earlier than the recent pattern — `not-cancelled 1322` or `cancel 1322`
- `#1824` Teen Girls Self-Esteem Forum, Ben May Main Library, Jan 23 — no record of this specific program found anywhere — `not-cancelled 1824` or `cancel 1824`
- `#1853` STEM Wonderland, Gulf Coast Exploreum, Jan 30 — no mention of this event name found anywhere, including on the Exploreum's own indexed pages — `not-cancelled 1853` or `cancel 1853`
- `#2191` Snowbird Lecture: Home Away from Home: The USO in WWII, USS Alabama, Feb 11 — the Snowbird series is real and runs Thursdays in Feb/Mar, but no lecture with this exact title turned up (closest matches were about homefront women and WWII kitchens) — `not-cancelled 2191` or `cancel 2191`
- `#1753` The Breakfast Club: Women of Abstract Expressionism, Mobile Museum of Art, Feb 13 — `not-cancelled 1753` or `cancel 1753`

**Source alerts (no action taken, per instructions not to touch collector code) — unchanged from last week:**
- 92ZEW returned 30 events, expected ≥40
- Eastern Shore Chamber of Commerce: pull failed, 403 Forbidden; no successful pull since 2026-11-26 (>3 weeks)
- City of Gulf Shores: returned 0 events, expected ≥2
- Mobile Chamber: pull failed, 403 Forbidden; no successful pull since 2026-10-22 (>7 weeks now)
- The Mob Mom: returned 8 events, expected ≥10

**Open issue backlog, still unaddressed:** as of this pass there are 19 open GitHub issues
labeled `review` going back to #8 (2026-10-08) that never closed, for the same reason noted
last week — each week's leftover "possibly cancelled" items (usually blocked by this same
network-allowlist limit) seem to keep the close-when-empty logic in
`apply-config`/`review-commands` from ever triggering. Worth deciding whether that's
intended or a bug; outside what this routine is allowed to touch.
