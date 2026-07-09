# TimeFlow — Personal Time Management PWA

A single, installable Progressive Web App with three tools:

- **Tasks** — to-do list with priority (High/Med/Low), due dates, filters (All / Today / Active / Done).
- **Schedule** — day-by-day time-blocking with a full **24-hour timeline** (see planned vs. free hours and a live "now" line), plus a List view. Blocks can **repeat weekly** on chosen weekdays (same time every Mon/Wed, weekdays, or every day).
- **Habits** — daily habit tracker with a weekly grid and streak counter (🔥).
- **Tracker** — monthly hourly log: a grid of 24 hour-rows × day-columns, one page per month. Tap any cell to type what you did that hour. Sticky headers, today/current-hour highlight, horizontal scroll for all days.

Modern dark theme, responsive for phone and desktop. All data is stored **on your device** (browser `localStorage`) — no account, no server, works offline.

## Files
```
timeflow/
├── index.html              # the whole app (HTML + CSS + JS)
├── manifest.webmanifest    # PWA metadata
├── sw.js                   # service worker (offline caching)
├── icon-192.png
├── icon-512.png
├── icon-512-maskable.png
└── .nojekyll               # tells GitHub Pages to serve files as-is
```

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `timeflow`).
2. Upload all files from this `timeflow/` folder to the repo root (drag-and-drop in the GitHub web UI works fine).
3. Repo **Settings → Pages** → under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main` / `root`** → Save.
4. Wait ~1 minute. Your app will be live at:
   `https://<your-username>.github.io/timeflow/`

All paths are relative, so it works whether it's at the domain root or under a `/timeflow/` subpath.

## Install as an app
Open the live URL, then:
- **Phone (Android/Chrome):** menu → *Add to Home screen*.
- **iPhone (Safari):** Share → *Add to Home Screen*.
- **Desktop (Chrome/Edge):** click the install icon in the address bar.

## Notes
- Data lives in the browser it's used in; it does not sync across devices (that was your choice — on-device only).
- To bump cached assets after an update, change `CACHE = "timeflow-v1"` in `sw.js` to `v2`, etc.
