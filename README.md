# Payday

A pay-period money planner. Single self-contained page, no build step, no server,
no accounts. All data stays in your browser's local storage on your own device.

## Deploy to GitHub Pages

1. Create a new repository named `payday`.
2. Upload every file in this folder to the root of that repo.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. Wait about a minute. Your app is at `https://YOUR-USERNAME.github.io/payday/`.

## Install on iPhone

Open that URL in Safari, tap Share, tap "Add to Home Screen".
It launches full screen with its own icon and works offline.

## Files

- `index.html` — the whole app, React compiled and inlined
- `manifest.webmanifest` — makes it installable
- `sw.js` — service worker, caches the app for offline use
- `.nojekyll` — stops GitHub Pages from mangling the files
- icons

## Note on privacy

A public GitHub repo means anyone can read `index.html`, and your starting numbers
(pay, rent, debts, goals) are written into it as defaults. Anything you type into
the running app is NOT in the repo, it lives only in your browser. If you would
rather nothing be readable, edit the DEF_CFG and DEF_ITEMS values in `index.html`
to zeros before uploading, then enter your real numbers once in the app.
