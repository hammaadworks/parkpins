# Target architecture: ParkPins as a venue platform

Status: **2026-12-14: §3.1 CDN venue bundles, §3.4 subdomains and §3.5 modules approved by Hammaad; §3.7 multi-level waits for cash flow.** Written from the code on branch `rebrand/parkpins`. Once approved, this file is the reference every roadmap task links to.

## 1. What is already right (keep it)
The routing core is sound and matches how Google/Apple handle offline navigation:
- The whole venue graph lives on the phone. A* runs in a Web Worker (`packages/ui/src/lib/routing.worker.ts`), snapping uses an R-tree (Flatbush), and curved paths are polyline edges, not breadcrumb nodes.
- Offline-first boot: the app shows the cached map first, then refreshes.
- One data model already scoped by `venue_key` (nodes, edges, events, sponsors, zones).

We do not rewrite this. The problems are around it.

## 2. What does not scale (verified in code)
| # | Problem | Where | Why it matters |
|---|---|---|---|
| P1 | Every visitor boot runs 6 paginated Supabase queries (`select *` with a category join) | `consumer/src/App.tsx` `loadData` | Cost and latency grow with visitors, not with venues. A crowded park on a holiday means thousands of identical DB reads, and those reads come over weak 4G at the gate. |
| P2 | Visitors read tables directly with the anon key | `packages/ui/src/lib/supabase.ts` + RLS | Every venue's data, including non-public venues and sponsor rows, is one RLS mistake away from leaking. Multi-tenant SaaS cannot rest on that. |
| P3 | The cache is `localStorage` (about 5 MB, synchronous JSON parse on the main thread) | `App.tsx` offline cache | Big parks or multi-floor venues will exceed it, and parsing blocks the first frame. |
| P4 | Map tiles come straight from `tile.openstreetmap.org` and ArcGIS imagery | `consumer/src/components/MapView.tsx:40, 70` | The OSM tile policy forbids heavy app use. No offline tiles, no venue branding. |
| P5 | Big first load: about 0.84 MB app JS, 0.97 MB maplibre, 0.25 MB CSS before gzip; AR, stamps and sponsors are all in the first load | `consumer/dist/assets` | The visitor scans a QR code at the gate and waits. Every second there costs users. |
| P6 | Lalbagh is hard-coded in about 10 places; the venue is chosen from `localStorage` | `docs/operations/new-venue.md` table | A second venue cannot launch. |
| P7 | Customisation is impossible without forking code | everywhere | Each venue wants its own look, copy and features. |
| P8 | No tests, no CI, manual deploys | repo | We cannot ship fast and safely. |

## 3. Target design
### 3.1 Split cold data from hot data (the key move)
- **Cold data** (map graph, POIs, categories, copy, theme) changes only when someone edits the map. When the producer clicks **Publish**, a server function builds one versioned, gzipped **venue bundle** (`<venue>/<version>.json`) and uploads it to object storage (Cloudflare R2) behind the CDN. Each version is cached forever because a new version gets a new URL.
- The visitor app fetches a tiny `<venue>/latest.json` pointer (a few bytes, short cache), then the bundle (CDN hit, often already cached on the phone). **Zero database reads per visitor.** Cost stays flat however many visitors come, it is fast at the gate, and it keeps working when the database is down.
- **Hot data** (wait times, closed rides, show times, crowd level, offers) is small and changes by the minute. It comes from a separate endpoint or a realtime channel with only public fields, so it is the only per-visitor traffic.
- Analytics events are batched and sent with `sendBeacon` to one write-only endpoint, never straight into tables.

This fixes P1, P2 and most of P3.

### 3.2 Storage on the phone
The venue bundle goes in IndexedDB (or Cache Storage through the service worker), parsed off the main thread. Map tiles for the venue's area are cached for offline use.

### 3.3 Our own venue map
Each venue gets vector tiles clipped to its bounds, stored as **PMTiles** on R2, with a **branded map style** per venue (its colours, a custom base map like a theme-park brochure map). This fixes P4, works offline, and becomes a selling point: "your park, your map".

### 3.4 Tenancy: venue resolved by hostname
- One deployment serves every venue. `wonderla.parkpins.in` → venue `wonderla`. The venue is resolved at the edge (Cloudflare Worker with static assets and a wildcard route `*.parkpins.in`). Cloudflare Pages does not support wildcard custom domains, so we move to Workers.
- The edge also serves a **per-venue PWA manifest** (name, icons, theme colour), so "Add to Home Screen" shows the venue's own app.
- Later, **custom domains** (`map.<venue>.com`) via Cloudflare for SaaS custom hostnames, as a premium add-on.
- Why subdomains over paths (`parkpins.in/wonderla`): each venue gets its own browser storage, PWA install, cookies and service-worker scope; it feels like the venue's own product; and custom domains slot in later without code changes. Paths are simpler only for the TLS certificate, and a wildcard certificate removes that difference.
- QR codes carry deep links (`wonderla.parkpins.in/p/<poi>?src=gate-3`), which also gives us attribution.

### 3.5 Customisation without forks: config + modules
- **Venue config** (in the database, published inside the bundle): name, bounds polygon, centre/zoom, levels, theme tokens (colours, fonts, logo), copy overrides per language, share hashtag, enabled modules, module settings.
- **Modules** are features behind a capability flag in the venue config: `stamps`, `sponsors`, `waitTimes`, `showTimes`, `offers`, `facilities`, `accessibility`, `indoor`, `findFriends`. Each module is lazy-loaded, so a venue that does not use AR never downloads it. That also fixes P5.
- **A truly unique feature** for one venue is still a module, written once and enabled only there. Nothing is ever forked per venue.
- Theme tokens map to CSS variables, so a venue's look is data, not code.

### 3.6 Security and roles
Supabase Auth for every non-visitor: `org` (the venue's company) → `venue` → `membership(role: owner | editor | staff | sponsor)`. RLS uses `venue_id in my memberships`. Visitors never touch tables (see 3.1). Sponsors log in through Auth (no `sponsors.password` column). Secrets never go in the client bundle.

### 3.7 Multi-level and indoor (metro stations, hospitals, malls)
Data model, cheap to add now:
- `level` on nodes and on each edge geometry point (integer, 0 = ground, negative = underground), plus a `levels` list in the venue config (name, order, optional floor-plan image or vector layer).
- **Connector edges**: `stairs | lift | escalator | ramp | travelator`, with `accessible`, `direction` (up-only escalators) and opening hours.
- Routing cost includes level changes. An **accessibility profile** (wheelchair, stroller, elderly) avoids stairs, which is a real differentiator for hospitals and metro.
- The UI gets a floor switcher, the route is shown floor by floor ("take lift B to level 2"), and the map follows the user's floor.

Indoor positioning (GPS does not work underground or deep inside buildings), cheapest first:
1. **"You are here" anchors**: a QR code or NFC tag at each entrance, lift and junction. Scanning it sets position and floor exactly. Near-zero hardware cost, and venues already print signage. Ship this first.
2. **Step and heading tracking** (pedestrian dead reckoning from the motion sensors) between anchors.
3. **BLE beacons or Wi-Fi RTT**, only where the venue pays for hardware.
4. Visual positioning (camera) later.

Both target customers are public bodies, so procurement is slow. A sponsor/CSR model like Lalbagh's can work there. Decision (Hammaad, 2026-12-14): multi-level waits until there is cash flow. The design stays here so E1 does not block it.

### 3.8 Delivery: CI/CD
GitHub Actions on every PR: oxlint, typecheck, unit tests (routing, bundle builder), a Playwright smoke test on a phone viewport, and a preview deploy per PR. Merging to `master` deploys to production. Performance budget in CI: first-load JS (gzip) and time to first map frame on a throttled 4G profile.

## 4. What we deliberately do not do
- No native app (the QR-to-web flow wins at the gate; Capacitor stays possible later).
- No PostGIS routing on the server (offline resilience; see v1 performance plan §9).
- No microservices: one web app, one producer, edge functions, Supabase.
- No forks per venue.
