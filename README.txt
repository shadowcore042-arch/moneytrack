MoneyTrack PWA package

Files:
- index.html: your original MoneyTrack page with PWA metadata and service-worker registration
- manifest.webmanifest: installable web-app metadata
- sw.js: basic offline cache
- icon-192.png and icon-512.png: app icons

To publish, upload the CONTENTS of this folder to a static HTTPS host.
On iPhone, open the HTTPS site in Safari, tap Share, choose Add to Home Screen,
enable Open as Web App if shown, then tap Add.

Important:
- The current app stores records in the browser's localStorage. Data stays in that browser profile/device and is not automatically synced or backed up.
- Do not enter real sensitive financial details until you have reviewed the app's privacy and backup behavior.
- This package is a web app (PWA), not an iOS .ipa.
