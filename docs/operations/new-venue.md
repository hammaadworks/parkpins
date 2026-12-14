# Adding a new venue

Status: 2026-12-03. Read from the code, with file:line references. Update this file whenever venue onboarding changes.

## What works today
1. **Create the venue** in the producer: `producer/src/components/VenueSelector.tsx` writes `name`, `key`, `lat`, `lng` and `passkey` to the `venues` table.
2. **Map it on site** in the producer: walk the venue and place nodes (POIs, gates, facilities, stamps) and edges (paths). Data goes to `nodes` / `edges`, scoped by `venue_key`.
3. **Publish it**: set `venues.public = true`. The consumer lists public venues in its venue switcher (`consumer/src/App.tsx:695`, behind the `enable_venue_switcher` flag).

## Why a second venue does not work yet
The consumer is hard-wired to Lalbagh. A visitor at Area83 would be told "You're not in Lalbagh" and could not route.

| Area | Hard-coded Lalbagh | Where |
|---|---|---|
| Routing | Blocks routing more than ~2 km from Lalbagh's centre | `consumer/src/components/NavigationSheet.tsx:195-199`, `consumer/src/App.tsx:215` (auto-reroute) |
| Map | Start centre, recenter, geofence, style names | `consumer/src/components/MapView.tsx:20, 35, 65, 290, 455-490`; `packages/ui/src/lib/constants.ts:14` |
| Default venue | `INITIAL_VENUE = 'lalbagh'` | `consumer/src/lib/constants.ts:1` |
| Copy | Title, load error, permission text, camera fallback, report placeholder | `App.tsx:437, 837`; `packages/ui/src/components/PermissionGate.tsx:413-414, 518`; `CameraFeed.tsx:93`; `ReportModal.tsx:125` |
| Brand | Splash "LALBAGH.TOP", landing page, PWA name and icons | `SplashScreen.tsx:5, 69`; `pages/LandingPage.tsx`; `consumer/vite.config.ts:24-26` |
| Sharing | Texts, hashtag `#LalbaghFlowerShow`, URL, file names, route card background | `consumer/src/lib/sharing.ts`; `RouteSummary.tsx:99-107, 194` |
| Sponsors | Default slide, portal, dashboard query `'lalbagh'` | `SponsorMarquee.tsx:17-18, 120`; `pages/SponsorsPortal.tsx`; `pages/SponsorsDashboard.tsx:18, 82-83` |
| Analytics | Every event tagged `lalbagh` (`parkpins_venue_key` is read but never written) | `consumer/src/lib/analytics.ts:18, 59` |
| Dev mock | Fake GPS fix inside Lalbagh | `consumer/src/hooks/useLocation.ts:68, 163` |
| Data model | `venues` has no bounds, branding or domain; the consumer selects only `key`; `node_categories` is shared by all venues | `docs/architecture/schema-dump.sql` (venues); `App.tsx:695` |

## Target: one platform, each venue a tenant
- **Venue config in the database**: name, centre, zoom, bounds (polygon or radius), branding (logo, colours), display copy, share hashtag, subdomain.
- **Venue chosen by hostname** (decided 2026-12-03): `area83.parkpins.in` loads `area83`. No switcher for visitors.
- **All copy reads `venue.name`**. No venue name in code.
- **Per-venue PWA name and icons**: a dynamic manifest, or one build per venue. Decide when we build it.
- **Venue staff panel** (wait times, ride closed, show times) and a **monthly report**. This is what the licence pays for.
- **Security first**: real auth for producer, staff and sponsors; RLS by role. See the local audit brief in `tasks/`.

## Checklist for onboarding a venue (once the target is built)
1. Signed agreement + setup fee received.
2. Create the venue with config and branding.
3. Map on site; test routing end to end on a real phone at the venue.
4. Staff panel login for the venue; 15-minute staff walkthrough.
5. Print QR standees; launch reel for their Instagram.
6. Day 30: usage report against the guarantee number.
