# SLGaraj — Roadside Garage Finder (Sri Lanka)

A trilingual (Sinhala / English / Tamil) progressive web app (PWA) that helps drivers quickly locate nearby trusted garages during breakdowns, check real road distances, and submit new garages for admin approval.

## Live Demo
- **Web App:** (https://slgarage.webapp-official.workers.dev)

## Key Features
- **Trilingual UI:** Instant switching between Sinhala, English, and Tamil.
- **Smart Location & Distance:** GPS nearby sorting with real driving distance/ETA via OSRM (automatic Haversine fallback).
- **Distance Range & Filters:** Custom radius filtering plus vehicle type, 24/7, and recovery/towing filters.
- **Interactive Map Picker:** PickMe/Uber-style center-pin Leaflet + OpenStreetMap picker for accurate submissions.
- **Automated Admin Workflow:** User submissions go directly to Google Sheets via Google Apps Script (`PENDING` → `APPROVED`) and sync live without redeploying the site.

## Tech Stack
- HTML5, CSS3, Vanilla JavaScript
- Leaflet.js & OpenStreetMap (interactive map picker)
- OSRM Table API (driving distance & duration)
- Google Apps Script & Google Sheets (serverless backend)
- Cloudflare Pages (CI/CD via GitHub)

## Architecture Flow
1. Users submit a garage with GPS/pin coordinates via the web form.
2. Google Apps Script validates and stores the entry in Google Sheets as `PENDING`.
3. Admin reviews the location link and switches the status to `APPROVED`.
4. Approved entries load automatically in the app on refresh with XSS-safe rendering.
