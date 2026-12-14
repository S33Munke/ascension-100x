# ASCENSION 100X — iPhone web app

## Files
- `index.html`: the app
- `manifest.json`: installable web-app metadata
- `sw.js`: offline cache
- `icon-192.png`, `icon-512.png`: app icons

## Free hosting with GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `ascension-100x`.
2. Upload all files from this folder to the repository root (not the ZIP itself).
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Your app URL will look like `https://YOUR-USERNAME.github.io/ascension-100x/`.

## Install on iPhone
1. Open the published URL in **Safari** (not an in-app browser).
2. Tap the Share button.
3. Scroll down and choose **Add to Home Screen**.
4. Name it ASCENSION and tap Add.

## Saving and backups
- App progress is saved in local browser storage on that iPhone/browser.
- It works offline after the first successful load and service-worker caching.
- Use the ↗ button or Analytics → Export my progress backup to download a JSON backup.
- Keep a backup before clearing Safari website data, deleting the app, or changing browsers.
- Data does not sync to another device. The app does not use an account or a server.

## Important
This is a static web app and can be hosted free on GitHub Pages. GitHub's hosting terms and limits apply. The app is not an App Store app and does not send push notifications.
