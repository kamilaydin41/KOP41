# ♻️ KOP41 v0.3.0 — HTML5 / PWA

**COP31'den KOP41'e. Küresel düşün. Yerel harekete geç. Atığı dönüştür.**

Mobile-first waste sorting and community reporting prototype.

## v0.3.0 changes
- Improved local reporting form with photo preview
- JSON export/backup for locally stored reports and demo contribution data
- One-time rewards for core demo tasks (scan/report/map research) to prevent repeat reward farming
- Keeps local demo storage and PWA capabilities

## Features
- Responsive mobile-first interface with five navigation sections
- Waste sorting guide with category selection, camera preview, and photo picker (not AI image classification)
- OpenStreetMap-powered map view/search links and geolocation
- Environmental issue reporting form, photo selection, GPS location, and local history
- Local demo points, tasks, badges, stats, and report history
- PWA manifest and service worker

## Run locally
Serve this directory using a local web server. Camera and geolocation generally require HTTPS or localhost.

## Deploy to GitHub + Vercel
Upload the contents of this folder to your GitHub repository root. In Vercel, import the repository and deploy as a static project (Framework Preset: Other; Output Directory: `.`; no build/install commands).

## Prototype limitations
- No real AI image classification, backend, accounts, or municipal notification integration yet.
- Demo points and reports are stored locally in the browser; exported JSON is a local backup.
- Map/search results rely on external OpenStreetMap services and are not a verified KOP41 recycling-point database.
