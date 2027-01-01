# FleetPulse — UK Fleet Platform

A live delivery fleet platform by **Vinoraj Sinnarasa**, built for UK SMEs and real dispatch / customer-tracking workflows.

**Live app:** https://vinoraj93.github.io/fleetpulse/
**Portfolio:** https://vinoraj.co.uk

> Front-end demo: telematics, dashcam, DVLA-style and AI data are simulated in the browser (labelled in-app) and saved only in localStorage. Production would connect vehicle trackers/dashcams, DVLA/DVSA data, maps/traffic APIs, SMS and a Node.js + PostgreSQL backend.

## Core features

- Live fleet dashboard with simulated moving vans on a stylised SVG map (no API key needed)
- Vehicle list with driver, status, route area, parcels, fuel, progress and ETA
- Delivery jobs board: Pending → In transit → Delivered, driver assignment
- Customer tracking view with ETA and delivery timeline
- Alerts, KPIs, search/filter, simulation play/pause + speed, new jobs, reset

## UK-market upgrade

- **🇬🇧 UK Compliance Centre** — ULEZ/Clean Air Zone checker per vehicle (£12.50 London daily charge warning for non-compliant vans), MOT/tax/insurance expiry countdowns, driver licence points, tachograph/driver-hours, FORS-style walkaround checks
- **🔋 EV Transition Planner** — battery SoC, range-aware routes, depot charging schedule with off-peak tariff savings, CO₂ saved vs diesel, ZEV mandate readiness score
- **🤖 AI Safety Coach** — fleet/driver scores, AI dashcam event feed (harsh braking, speeding, phone use), coaching tips, driver league table
- **🧠 AI Dispatch** — one-click route optimisation showing miles/time/CO₂ saved, dynamic re-route on traffic, failed-delivery reattempt planner
- **🔧 Predictive Maintenance** — health score per vehicle, next-service prediction, defect reporting
- **🌍 Carbon / SECR & cost report** — CO₂e, cost per delivery, fuel + charging cost, downloadable SECR summary
- **⚖️ In-app market comparison** — FleetPulse vs Samsara vs Webfleet vs Quartix vs RAM Tracking

## Why FleetPulse is different

1. **Built for UK SMEs first** — ULEZ/CAZ, MOT/tax/insurance, FORS-style checks and SECR carbon in the core product, not an add-on.
2. **All-in-one, no module maze** — tracking + AI safety + AI dispatch + EV planner + customer tracking in one dashboard and one bill.
3. **No long contract concept** — start small, scale vehicle by vehicle; earn renewal with results, not lock-in.
4. **Customer tracking included** — branded live ETA page for every delivery, fewer "where is my parcel?" calls.

## Market comparison (summary)

| Platform | Best for | AI safety | UK compliance | EV | Pricing style | Contract |
|---|---|---|---|---|---|---|
| **FleetPulse** | UK SMEs, all-in-one | ✅ Included concept | ✅ Built-in | ✅ Planner + charging | Transparent, SME-friendly concept | No long contract concept |
| Samsara | Large/enterprise fleets | ✅ Strong AI dashcams | Partial/integrations | ✅ EV tools | Quote-based, premium | Typically multi-year |
| Webfleet (Bridgestone) | Mid-size fleets | ✅ Camera options | Partial | ✅ EV reporting | Quote/reseller | Varies |
| Quartix | Simple GPS, small fleets | Limited/add-ons | Limited | Limited | Published from about £9.99/vehicle/month* | Shorter terms advertised* |
| RAM Tracking | UK SME tracking + cameras | ✅ Camera options | Partial | Some EV support | Quote-based | Varies |

\*Quartix entry pricing is commonly advertised around £9.99 per vehicle per month; confirm current price, hardware and term at quartix.com. Samsara/Webfleet/RAM are typically quote-based. Competitor summary from public positioning, Jan 2027 — confirm before buying.

## Design

Clean professional operations-console UI (inspired by modern fleet platforms such as Samsara, with FleetPulse's own branding, wording and layout — no copied logo, name or text):

- **Palette:** light grey background `#F6F7F9`, white cards, navy text/headings `#0F263E`, primary blue actions `#0369EA`, subtle borders `#DDE2E9`; green/amber/red used only for status. No colourful gradients.
- **Navigation:** 240px left sidebar (unique pulse logo mark, fleet search, Overview / Live map / Assets-Fleet / Jobs / Drivers / Safety / Compliance / Maintenance / Dispatch / Fuel & Energy-EV / Reports-Carbon / Compare, plus Customer tracking and Alerts) with scroll-spy active states; top bar with page title, alerts bell with live count, and user/org card.
- **Mobile:** sidebar collapses to a hamburger drawer plus a horizontal-scroll nav under the top bar; cards, tables and KPI grids stack.
- Minimal KPI cards with navy numbers, clean tables, light map, small (6–8px) radii and subtle shadows, Inter-like system font.
- **Day / Night themes, same navigation and layout** — prominent Day/Night toggle in the top bar and sidebar; choice remembered in `localStorage` (`fleetpulse-theme`), first visit follows the device `prefers-color-scheme`, smooth colour transition, everything themed via CSS variables (cards, tables, sidebar, top bar, buttons, badges and the map):
  - **Day:** clean professional white/light-grey `#F6F7F9`, navy `#0F263E`, blue `#0369EA`.
  - **Night:** Vinoraj's portfolio palette — dark navy `#070812` / `#0b0d17`, violet `#a855f7`, pink `#ec4899`, teal `#2dd4bf`, off-white text, violet/pink gradient buttons and hero heading.

## Real-time behaviour

- Live UK clock in the top bar (Europe/London, date + time with seconds, updating every second) with a **“Live • updated Xs ago”** indicator (shows “Paused” when the simulation is paused).
- Simulated telematics tick in real time: vans move on the map, ETAs and route progress count down, fuel and EV battery/range drain, KPI numbers (active vehicles, jobs in transit, delivered, on-time rate) update as the simulation moves, and a new live event lands in Alerts periodically.
- Alerts and AI dashcam events carry relative timestamps (“just now”, “6 min ago”) that refresh every second.
- Clearly labelled as simulated live data in-app; production would stream real tracker/dashcam telemetry over WebSockets.

## Tech

Single-file HTML/CSS/JavaScript app for GitHub Pages with GitHub Actions CI. Data model ready for Node.js API + PostgreSQL; simulated map/telematics can be swapped for live maps, tracker and dashcam providers.

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server.
