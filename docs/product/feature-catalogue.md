# Feature catalogue (menu for venue conversations)

Status: DRAFT 2026-12-14. Each feature is a **module** (target-architecture §3.5): built once, switched on per venue. Use this list in organiser meetings: ask which pain they feel, then switch on or build only that. Cost = our build and running cost, frugal first.

Legend: ✅ exists · 🟡 partly · ⬜ new. Cost: S/M/L (build), and running cost note.

## Core (every venue)
| Feature | Visitor value | Venue value | State | Cost |
|---|---|---|---|---|
| QR at the gate → map in < 2 s, no install, works offline | No app store, no signal needed | Adoption without marketing spend | 🟡 (S2 makes it instant) | M, CDN only |
| AR arrows + map routing to any POI | Never lost | Fewer "where is…" questions to staff | ✅ | — |
| Facilities filter: washrooms, water, first aid, lockers, ATM, baby care | Finds essentials fast | Fewer complaints | 🟡 categories exist | S |
| Multilingual (English, Kannada, Hindi, Tamil, Telugu) | Comfort | Reach | 🟡 i18n exists | S per language |
| Venue branding + own subdomain | Feels official | Their brand, not ours | ⬜ S1 | S |

## Park pack (what the licence pays for)
| Feature | Visitor value | Venue value | State | Cost |
|---|---|---|---|---|
| Live wait times, staff update from phone in 2 taps | Skips long queues | Spreads crowds → more rides per guest per day | ⬜ S3 | M, hot data endpoint |
| "Shortest queue near me" suggestion | Better day | Load balancing across rides | ⬜ | S after wait times |
| Show and event times + reminder before start | Never misses a show | Fuller shows | ⬜ S3 | S |
| Closures and alerts broadcast (rain, ride down, wave pool closed) | Not walking to a closed ride | One message reaches every visitor | ⬜ S3 | S |
| Ride eligibility filter (height, age, health warnings) | Parents plan for kids | Fewer disappointed guests at the gate | ⬜ | S |
| Day planner: pick rides and shows, app orders them by walking distance and waits | Plans the whole day | Longer stays, more spend | ⬜ | M |
| Offers near me (food court, merch), time-based ("20% off at the quiet counter now") | Saves money | Fills idle counters: direct F&B revenue | ⬜ | S |

## Safety and care (strong differentiator for family venues)
| Feature | Visitor value | Venue value | State | Cost |
|---|---|---|---|---|
| Lost-child wristband QR: staff scan → call parent, no data stored in the band | Peace of mind | Faster reunions, safety story for marketing | ⬜ | S + printed bands |
| Family meet-up: share a live "come to me" pin with your group via link (consent, expires in hours) | Groups don't scatter | — | ⬜ | M |
| Accessible routes (ramps, avoid stairs) | Wheelchair, stroller, elderly | Inclusion, CSR | ⬜ (shares E6 work) | M |
| Report an issue with location (dirty washroom, broken bench) | Heard | Ops gets exact spot | ✅ ReportModal | — |

## Engagement and marketing
| Feature | Visitor value | Venue value | State | Cost |
|---|---|---|---|---|
| Stamp trail / treasure hunt with reward at exit | Fun for kids | Dwell time, footfall to quiet zones | ✅ stamps | S to add rewards |
| Photo spots + branded share card with venue hashtag | Memories | Free social reach | 🟡 sharing exists | S |
| Exit feedback (1 tap rating + comment) | Voice | NPS every day | ⬜ | S |
| Sponsor zones + marquee | — | Extra revenue line | ✅ | — |

## Insights (sold as part of the licence or an add-on)
| Feature | Venue value | State | Cost |
|---|---|---|---|
| Live dashboard: visitors now, top POIs, search terms (what people look for and can't find) | Ops decisions | ⬜ S4 basic | M |
| Crowd heatmap by hour | Staffing, layout | ⬜ | M |
| Monthly report PDF | Proof of value at renewal | ⬜ | S |

## Later (after cash flow)
Multi-level and indoor (E6: metro, hospitals, malls) · find friends live · native app shell · custom domains.
