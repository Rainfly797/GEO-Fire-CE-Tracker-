# GEO Fire CE Tracker

Continuing-education tracker for Georgetown Fire personnel. Plain HTML, CSS and JavaScript with no build step, installable on phones and desktops as a web app (PWA).

## Features
- Log training: subject, date, time, hours, category, location and instructor (editable dropdowns)
- Hours-remaining countdown toward your renewal goal and date
- Card expiration date with selectable reminders (shown when the app opens)
- Scan storage: choose files or take a photo with the phone camera
- Backup to a JSON file (includes scans) and restore from file
- Name and optional PIN lock (protects this device only)
- Works offline after the first visit

## Deploy with GitHub Pages
1. Create a repository and push these files to the `main` branch.
2. In the repo, open **Settings > Pages** and set **Source** to **GitHub Actions**.
3. The included workflow publishes the site on every push. Your URL is `https://<user>.github.io/<repo>/`.

## Install on a phone or computer
Open the site, then use **Add to Home Screen** (iOS Safari, Android Chrome) or the install icon in the address bar (desktop Chrome and Edge).

## Run locally
```
python3 -m http.server 8000
```
Open http://localhost:8000. Camera capture and the service worker need HTTPS or localhost.

## Data and privacy
All data stays in the browser (localStorage for records, IndexedDB for scans). Nothing is sent to a server. Clearing browser data erases it, so use **Backup to file** regularly.
