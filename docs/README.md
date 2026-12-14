# ParkPins docs: start here

ParkPins is an indoor/enclosed-venue map platform ("Google Maps inside the gate") for wide, single-floor venues: amusement parks and resorts first, public spaces too. Lalbagh (lalbagh.top) is the public pilot. Official domain: parkpins.in.

**Code is the source of truth.** Several older docs describe the Lalbagh prototype (Aug 2026) and include features that were never built. Each doc says when it is out of date; fix or delete it when you touch that area.

| Folder | What it holds |
|---|---|
| `business/` | Offer, pricing, visitor interviews, Lalbagh sponsors, `pitch/` (BWMI hackathon pitch, PINS summary, narrative, video script) |
| `product/` | Lalbagh PRD, user stories, features deferred to v2 |
| `architecture/` | Schema dump, save logic, feature flags, localization, permissions, node taxonomy proposal, v1 performance plan, producer v1 migration |
| `design/` | Design system, map style |
| `operations/` | Adding a new venue, Cloudflare deployment, scaling SOP |

Start with: `product/roadmap.md` (epics and sprints) and `architecture/target-architecture.md` (where the platform is going; both DRAFT 2026-12-14), then `operations/new-venue.md` (what it takes to onboard a venue), then `business/visitor-interviews.md`. Pricing and offer drafts live in `business/private/` (gitignored: the repo is public).

Known stale (2026-12-03; checked in code except save logic, which comes from the audit): `architecture/schema-dump.sql` is missing `global_settings`, `sponsor_zones`, `sponsors.venue_key`, `nodes.extra_info`; `architecture/save-logic.md` describes the old blob save; `architecture/feature-flags.md` says the default is false (code: true); `operations/deployment-cloudflare.md` routes (`/sponsor`, `/guide`) differ from code (`/sponsors`, `/what`); Golden Stamp / 3D stamps in the PRD and READMEs were never built.
