# PIXEL//RESET — GitHub Pages PWA

This package turns the existing tracker into an installable Progressive Web App (PWA).

## Files
- `index.html` — your tracker (daily check-ins, mood, urges, journal, calendar, milestones)
- `manifest.webmanifest` — app name, icon, and install settings
- `sw.js` — offline app-shell caching
- `icons/` — Android/desktop app icons

## Publish with GitHub Pages (beginner steps)

1. Sign in to GitHub and create a **new public repository** named `pixel-reset`.
2. On the repository page choose **Add file → Upload files**.
3. Upload the contents of this folder so `index.html`, `manifest.webmanifest`, and `sw.js` are at the repository root, and the `icons` folder is present.
   - Important: upload the files inside `pixel-reset-pwa`, not the outer ZIP file.
4. Scroll down and click **Commit changes**.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**.
7. Choose branch **main** and folder **/(root)**, then click **Save**.
8. Wait for GitHub Pages to publish. Your site address will look like:
   `https://YOUR-USERNAME.github.io/pixel-reset/`
9. Open that HTTPS address in Chrome. Wait for it to finish loading once while online.

## Install on Android (Chrome)

1. Open the published HTTPS site in Chrome (not the downloaded HTML file and not the GitHub code page).
2. Tap Chrome's ⋮ menu.
3. Choose **Install app** or **Add to Home screen**.
4. Confirm **Install** / **Add**. The PIXEL RESET icon should appear on your home screen/app list.

If the install option is missing: update Chrome, open the actual `github.io` website, reload it, and check again. It may take a minute after Pages first publishes. The app must be served over HTTPS.

## Install on Windows (Chrome or Edge)

- **Chrome:** open the published site → click the install icon at the right end of the address bar if shown, or open ⋮ → **Cast, save, and share** / **Save and share** → **Install page as app** (menu wording varies).
- **Edge:** open the published site → Settings and more (…) → **Apps** → **Install this site as an app**.
- Confirm installation. You can pin the app to Start or taskbar when prompted.

## IMPORTANT: preserve your existing tracker data

The old downloaded HTML file and the new GitHub Pages site are different browser origins. Browser local storage does **not** automatically move between them.

Before switching:
1. Open your old tracker in the same browser/device where you entered data.
2. Click **EXPORT BACKUP** and save the JSON backup file.
3. Open your newly published GitHub Pages app.
4. Click **IMPORT BACKUP** and select that JSON file.
5. Confirm your previous check-ins, feelings, urge ratings, and journal entries appear.

Do this separately on each device if each device has its own existing data. The app stores data locally per browser/device; it does not sync between Android and Windows. Export backups regularly.

## Notes
- The app can open offline after its first successful online load, using the service worker cache.
- Local data remains in that browser profile unless site data is cleared.
- If you update the app files later, the service worker cache version can be changed in `sw.js` (`pixel-reset-v1` → `pixel-reset-v2`) to force a fresh cache.
- This is a self-reflection and habit-tracking tool, not a medical treatment or a claim that masturbation itself is inherently harmful.
