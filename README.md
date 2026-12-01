# ♻️ KOP41 v0.2.0 — HTML5 / PWA

**COP31'den KOP41'e. Küresel düşün. Yerel harekete geç. Atığı dönüştür.**

Mobile-first waste sorting and community reporting prototype.

## Features
- Responsive mobile-first interface with five navigation sections
- Waste sorting guide with category selection, camera preview, and photo picker (not real AI image classification)
- OpenStreetMap-powered map view/search links and geolocation
- Environmental issue reporting form, photo selection, and GPS location
- Local demo points, tasks, badges, stats, and report history
- PWA manifest and service worker

## Run locally
Serve this directory using a local web server. Camera and geolocation generally require HTTPS or localhost.

## Deploy to GitHub + Vercel
1. Create a GitHub repository named `KOP41` (or another name you prefer).
2. Upload the **contents** of this folder to the repository root (not the enclosing folder).
3. In Vercel, select **Add New → Project**, import the GitHub repository.
4. Framework Preset: **Other**. Leave Build Command empty. Set Output Directory to `.`.
5. Deploy. Future pushes to the connected GitHub branch will trigger deployments.

`vercel.json` is included for simple static deployment.

## Prototype limitations
- No real AI image classification, backend, accounts, or municipal notification integration yet.
- Demo points and reports are stored locally in the browser.
- Map/search results rely on external OpenStreetMap services and are not a verified KOP41 recycling-point database.
