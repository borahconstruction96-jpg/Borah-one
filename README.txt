BORAH ONE — MVP prototype

Contents:
- index.html: offline-first accounting app
- manifest.webmanifest: Android install metadata
- sw.js: service worker cache

Important:
1. This is a prototype, not a finished production app or signed APK.
2. To install as a PWA, host the folder on an HTTPS website, open it in Android Chrome, then choose Install app / Add to Home screen.
3. PIN encryption uses Web Crypto AES-GCM with a PBKDF2-derived key. If the PIN is forgotten and no backup exists, records cannot be recovered.
4. Backups are encrypted. Keep the PIN safe. The app does not automatically sync to Google Drive yet; download the backup and upload it to Drive manually.
5. Before public release, the app needs extensive security review, privacy policy, data export/deletion controls, accessibility and multi-user/cloud backend, account isolation, testing, and APK/Play Store packaging.
