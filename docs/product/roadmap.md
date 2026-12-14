# ParkPins roadmap

Status: **2026-12-14: direction approved by Hammaad (CDN venue bundles, subdomains, modules); sprint detail still a draft.** Architecture: `docs/architecture/target-architecture.md` (§ refs below). Prospect names and pricing live in `docs/business/private/` (gitignored; this repo is public).

## How we work (agile, agent-friendly)
- **Epic** = one outcome. **Story** = one task file in `tasks/` (gitignored), with a brief any agent or developer can pick up cold (format in `tasks/README.md`).
- **Sprint** = one shippable increment that ends in something a real user can touch. No fixed dates; one hard gate per sprint (a demo, a pilot).
- Every story: branch → PR → CI green → Hammaad reviews → merge → auto-deploy. A preview URL on every PR is used for phone testing.
- After each sprint: measure (analytics + talking to visitors and venue staff), then re-rank the next sprint.

## Principles
- **Frugal and fast together:** pick the option that cuts both running cost and latency (static CDN files over DB reads, free tiers, lazy loading). Every new paid service needs a written why.
- **Open source first** while we plan and pilot; check each licence before we sell (map data attribution, tile terms).
- **Custom per venue = a module switched on**, never a fork. Menu for organiser meetings: `feature-catalogue.md`.

## Epics
| Epic | Outcome | Arch |
|---|---|---|
| E0 Foundation | CI/CD, tests, security holes closed, clean repo | §3.6, §3.8 |
| E1 Venue as tenant | Any venue launches by config on its own subdomain; nothing hard-coded | §3.4, §3.5 |
| E2 Fast and offline | Published venue bundles on the CDN, IndexedDB cache, own vector map, split bundle; opens in under 2 s at the gate | §3.1-3.3 |
| E3 Park pack (what venues pay for) | Facilities, show times, wait times + staff panel, offers, closures | §3.1 hot data, §3.5 modules |
| E4 Venue insights | Venue dashboard + monthly report (visits, heatmap, top POIs, sponsor impressions) | §3.1 analytics |
| E5 Pilots and sales | First park pilot live, case study, flagship park demo | business |
| E6 Multi-level and indoor (**after cash flow**, his call 2026-12-14) | Floors, connectors, accessible routing, QR/NFC anchors | §3.7 |
| E7 Engagement | Stamps 2.0, find friends, reminders | §3.5 modules |

## Sprints (order, not dates)
| Sprint | Ships | Epics | Gate |
|---|---|---|---|
| S0 Foundation | Rebrand committed; CI (lint, typecheck, build, tests) + preview deploys; RLS fixed; routing unit tests | E0 | CI green on a PR; anon can no longer read private venues or sponsor rows |
| S1 Second venue | Venue config schema; hostname resolution on `*.parkpins.in`; all Lalbagh hard-codes gone; theme tokens; per-venue manifest | E1 | Lalbagh and a test venue run side by side on two subdomains from one deploy |
| S2 Instant | Publish pipeline → venue bundle on R2/CDN; visitor app stops reading tables; IndexedDB; PMTiles + branded style; lazy modules; perf budget in CI | E2 | QR scan → map in < 2 s on throttled 4G; zero DB reads per visitor |
| S3 Park pack v1 | Facilities filter, show times, staff panel (wait time, closed, alerts), offers, ride eligibility | E3 | A venue staff member updates a wait time from their phone; a visitor sees it within a minute |
| S4 First pilot | Map the first park on site; QR standees; launch; daily metrics | E5, E4 (basic dashboard) | Real visitors using it inside a paying (or pilot) park |
| S5 Flagship demo | Map the flagship park as a visitor; demo on its own subdomain with its brand; pitch with pilot numbers | E5 | Demo meeting booked |
| S6+ | Insights report, indoor (E6), engagement (E7): ranked again after S4 data | E4, E6, E7 | Decided after S4 |

## Definition of done (every story)
CI green · tested on a real phone where it touches the visitor app (preview URL) · docs updated in the same PR · nothing private in tracked files · Hammaad reviewed.
