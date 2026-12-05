REP — iPhone-first workout tracker PWA

WHAT'S INCLUDED
- index.html: the workout tracker
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell cache
- icons/: home-screen icons

IMPORTANT
A Progressive Web App must be served from HTTPS (or localhost) for iPhone installation and offline service-worker support. Opening index.html as a file:// URL will not enable PWA installation.

DEPLOY
1. Upload the contents of this folder to a static HTTPS host (for example, GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the resulting HTTPS URL in Safari on your iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch REP from the new home-screen icon.

DATA
Workout records are stored locally in the browser/PWA on the iPhone. They do not sync to your Mac. Use LOG → EXPORT CSV to move a spreadsheet copy to your Mac (AirDrop, iCloud Drive, or Files). Use BACKUP JSON for a full-fidelity backup and RESTORE JSON to restore it.

The standalone home-screen app has its own storage context on iOS, so export a backup after important sessions and before deleting/reinstalling the app.
