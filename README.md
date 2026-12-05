# NumberTrack

Luxury dark-navy and champagne-gold responsive web app starter.

## Included in this ZIP
- `index.html` — complete responsive website
- `styles.css` — premium visual design
- `app.js` — number-format check and browser-consent GPS demo
- `manifest.webmanifest` and `service-worker.js` — installable PWA foundation
- `assets/icon.svg` — app icon
- `supabase/schema.sql` — starter database schema for a later secure backend

## Publish with GitHub Pages (Android phone)
1. Extract this ZIP on your phone.
2. Open your `numbertrack` GitHub repository in Chrome.
3. Choose **Add file → Upload files**.
4. Upload the contents of this folder (upload `index.html`, `styles.css`, `app.js`, the manifest, service worker, README, and the `assets` and `supabase` folders).
5. Commit the files to the `main` branch.
6. Open **Settings → Pages**. Select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
7. Wait for deployment and open the Pages URL.

## Important current limitations
- Number lookup currently performs basic format validation and a small calling-code hint. It does not query a carrier database or verify a subscriber.
- GPS demo asks the current device user for browser permission. It displays coordinates locally in that browser tab; it does not yet send or share them with another account.
- Do not use this app to locate someone without their informed permission.
- The app needs HTTPS for browser geolocation; GitHub Pages provides HTTPS.
- This folder is a PWA website foundation, not yet a signed native Android APK. APK packaging comes after website testing. A PWA can be installed from a supported browser; a distributable APK needs a packaging/signing step.
- Before enabling accounts or remote live sharing, configure Supabase and apply the SQL policies. Never put a service-role key in frontend JavaScript.
