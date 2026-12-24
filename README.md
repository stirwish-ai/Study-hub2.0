# Study Hub 2.0

Offline-ready CAIE revision and mock exam Progressive Web App (PWA) ready for GitHub Pages and Android APK packaging (PWABuilder / Bubblewrap).

## Files
- `index.html` — Full Study Hub 2.0 application
- `manifest.json` — External PWA manifest (`start_url: "./"`, `scope: "./"`)
- `sw.js` — Service worker for offline caching
- `icon-192.png` / `icon-512.png` — App icons
- `study-hub-2.0-info.json` — App metadata
- `.nojekyll` — Disables Jekyll on GitHub Pages
- `.github/workflows/pages.yml` — Automated GitHub Pages deployment

## Deploy to GitHub Pages
1. Upload all files flat to the root of your `main` branch (keep `.github/workflows/pages.yml` inside `.github/workflows/`).
2. In **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Wait for the workflow under **Actions** to finish green.
4. Paste your live `https://<username>.github.io/<repo>/` URL into **PWABuilder** or run:
   ```bash
   bubblewrap init --manifest=https://<username>.github.io/<repo>/manifest.json
   bubblewrap build
   ```
