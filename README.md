# FleetPulse

A live delivery fleet dashboard by **Vinoraj Sinnarasa**, built for real dispatch and customer-tracking workflows.

**Live app:** https://vinoraj93.github.io/fleetpulse/  
**Portfolio:** https://vinoraj.co.uk

## Features

- Live fleet dashboard with simulated moving vans on a stylised SVG map (no API key needed)
- Vehicle list with driver, status, route area, parcels, fuel, progress and ETA
- Delivery jobs board: Pending → In transit → Delivered
- Assign a pending job to a driver and start the delivery
- Customer tracking view with ETA and delivery timeline
- Alerts for traffic delays, maintenance and fuel checks
- KPI cards: active vehicles, jobs in transit, delivered today, on-time rate
- Search and status filtering for the fleet
- Simulation play/pause and 1×/2×/4× speed controls
- Create new delivery jobs and reset demo data
- localStorage persistence, toast notifications, mobile-responsive and accessible UI

## Tech

Single-file HTML/CSS/JavaScript app designed for GitHub Pages hosting, with GitHub Actions CI. The data model is ready to connect to a Node.js API and PostgreSQL database, and the simulated map can later be swapped for a live maps provider.

## Run locally

Open `index.html` in a browser, or serve the folder with any static file server.
