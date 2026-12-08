# Kora Live – Diaa Edition

A mobile-friendly football scores web app created by **Diaa Eddin Qasim**.

## Publish on GitHub Pages

1. Create a new GitHub repository (for example `kora-live-diaa`).
2. Upload **all files and folders in this ZIP** to the repository root. Keep `index.html`, `manifest.webmanifest`, `sw.js`, `favicon.png`, and the `icons/` folder together.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish, then open the HTTPS URL it provides.
7. On Android Chrome, open the site and choose **Install app** / **Add to Home screen** from the browser menu.

## Features

- Arabic, English and German interface.
- Live and upcoming match listings, standings, clubs/players, calendar and favorites.
- ESPN scoreboard endpoints with a secondary ESPN host fallback.
- Periodic score refresh (60 seconds), goal-change sound and optional browser notifications.
- PWA manifest, app icons and a service worker for caching the app shell.

## Important technical notes

- Match data is fetched from third-party ESPN endpoints. They are not an official guaranteed developer API; availability, coverage and response formats can change independently of this project.
- The service worker caches the app shell only. Live scores and other third-party API responses are not cached as if they were live data.
- Notifications and automatic score checks work while the app page is running. This package does not include a server-side push service, so it cannot guarantee background notifications after the app is closed.
- Installability requires HTTPS (GitHub Pages provides HTTPS) or localhost. Opening `index.html` directly as a local file does not enable service workers.
- Some competitions may have no events or standings available from the data provider at a given time.

## Local smoke test

Serve the folder over HTTP (not `file://`), for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
