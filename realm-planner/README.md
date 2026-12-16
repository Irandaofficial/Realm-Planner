# Realm Planner

A static Progressive Web App (PWA) for the Realm Planner gaming-events calendar.

## Files

- `index.html` — the app itself.
- `manifest.webmanifest` — install name, launch mode, colours and icon declarations.
- `sw.js` — service worker for offline app-shell caching.
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — install icons.
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `realm-planner`).
2. Upload **all files in this folder** to the repository's root. Keep the filenames unchanged.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish. Your app address will look like:
   `https://YOUR-USERNAME.github.io/realm-planner/`
7. Open that HTTPS address on your phone. Use your browser's **Install app** / **Add to Home Screen** option.

## Important notes

- This is a static app; no Node.js, package.json, server, or build step is required.
- The app currently saves profiles and settings in the browser's local storage. That means data is local to each browser/device; GitHub Pages does not automatically sync data between users or devices.
- The Google Sheets feed and Google Calendar features already present in `index.html` are optional integrations and need their own setup as described inside the app.
- The service worker caches the app shell for offline opening. Live Sheet updates and Google sign-in still require an internet connection.
- If you update the app later, change the cache name in `sw.js` (for example, `realm-planner-v2`) so installed copies fetch the new files.
- The sample events and profile names currently embedded in `index.html` are included as-is. Review them before publishing publicly.
