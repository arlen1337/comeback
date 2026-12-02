# Comeback

A small installable web app (PWA) for a daily recovery routine. Works on iPhone and Android, keeps working offline once installed, and saves progress only on the phone it's used on.

The app's content is encrypted in `index.html` and only opens with the access code.

| File | What it is |
|---|---|
| `index.html` | The whole app, encrypted behind the access code |
| `sw.js` | Keeps the app on the phone so it opens without internet |
| `manifest.webmanifest` | App name, icon and colors for "Add to Home Screen" / "Install" |
| `icons/`, `fonts/` | App icons and the Inter typeface, stored locally |

Hosting: GitHub Pages → Settings → Pages → Deploy from a branch → `main` / `(root)`.
