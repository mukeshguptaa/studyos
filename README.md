# StudyOS

A minimal, offline-capable study session tracker. Mobile-first, dark theme, WCAG AA compliant.

## Features

- **Untimed sessions** — start, pause, resume, end
- **Timed sessions** — 15m / 30m / 1h / custom countdown with progress bar
- **Session history** — all sessions logged with date, time, type, duration
- **Study metrics** — total study time for Today, Yesterday, This Week, This Month, All Time
- **Delete sessions** — remove any session from history
- **Offline support** — works without internet after first load (service worker)
- **Installable PWA** — add to home screen on iOS and Android

## Files

| File | Purpose |
|---|---|
| `index.html` | Main application (self-contained) |
| `manifest.json` | PWA manifest for install prompt |
| `sw.js` | Service worker — offline caching |
| `icon-192.png` | App icon (Android, manifest) |
| `icon-512.png` | App icon (splash screen, manifest) |
| `favicon.png` | Browser tab icon |

## Deployment

Drop all files into any static host root:

```
Netlify / Vercel / GitHub Pages / any web server
```

No build step. No dependencies. No server-side code.

### Serve locally

```bash
npx serve .
# or
python3 -m http.server 8080
```

> Note: Service worker requires HTTPS in production (localhost is exempt).

## Data

All session data is stored in `localStorage` under the key `sos5`.
Data is private to the device and never leaves it.

## Browser support

All modern browsers. iOS Safari 14+, Chrome 90+, Firefox 90+.
