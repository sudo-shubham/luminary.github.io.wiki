# 🛠️ Development, Testing & Releases

## Tech Stack
- **Frontend**: Svelte 5 (Runes), Vite 8, Tailwind CSS v4 (100% local fonts & icons, zero external CDNs).
- **Offline / PWA**: Service Worker (`sw.js`) + `manifest.json` + Digital Asset Links (`.well-known/assetlinks.json`).
- **Android TWA**: Bubblewrap CLI (`twa-manifest.json`) building signed `.apk` and `.aab` artifacts.

## Commands
```bash
npm install
npm run dev       # Dev server
npm run build     # Production build -> dist/
npm run preview   # Preview dist/ on http://localhost:4173
npm run validate  # PWABuilder manifest, icon, screenshot & SW checks
npm test          # Run Playwright E2E tests (Desktop & Mobile Chrome)
```

## CI/CD Workflows
- **`.github/workflows/deploy-pages.yml`**: Validates PWA criteria, builds Vite bundle, and deploys to GitHub Pages on pushes to `main`.
- **`.github/workflows/pwabuilder-android.yml`**: Builds and signs Android APK/AAB and publishes GitHub Releases on `v*` tags.
