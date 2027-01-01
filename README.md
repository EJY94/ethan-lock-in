# ETHAN LOCK IN — PWA starter

## Run locally
Open `index.html` in a browser to preview. For installability/offline caching, serve the folder over HTTPS or localhost (a service worker will not work from `file://`).

## Free hosting (GitHub Pages)
1. Create/sign into GitHub and make a new repository (e.g. `ethan-lock-in`).
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In repository Settings → Pages, deploy from the `main` branch / root.
4. Open the published HTTPS URL on each device.
5. Android Chrome: menu ⋮ → Install app / Add to Home screen.
   Mac Chrome/Edge: install icon in address bar or menu → Install page as app.
   Safari on Mac: use Add to Dock if available, or bookmark it.

## Notifications and Google Calendar
- Open Settings → Enable notifications, then allow permission.
- The in-app timer can notify when a focus session completes while the page is running.
- Browser notifications and background alarms are not guaranteed when the app is closed, especially on mobile. Use Android Clock for wake-up alarms and Google Calendar for dependable reminders.
- Settings → Download routine calendar (.ics), then import the file into Google Calendar (Settings → Import & export). It exports a 3-month routine template. Review/edit times before relying on it. It is a static calendar export, not live two-way sync.

## Cloud sync (Firebase — optional setup required)
The included app saves progress locally in the current browser. Cloud sync is NOT active until you create and configure Firebase. To add real cross-device sync:
1. Create a Firebase project at https://console.firebase.google.com/
2. Add a Web app and copy its config object.
3. Enable Firestore Database and Authentication (Anonymous sign-in or email/password).
4. Set Firestore rules so only the signed-in user can read/write their own document. Do not use open public rules.
5. This starter currently stores the config fields only; it does not yet implement Firebase SDK sync. A developer step is needed to wire authentication + Firestore reads/writes. Do not paste private service-account keys into the app. Firebase web config is not a password, but security rules and auth are essential.

## Important
- The app is a functional local-first starter: daily checklist, weekly routine, football plan/log, IGCSE subjects/tasks, faith checklist/reflection, focus timer, backup/restore, and calendar export.
- It does not claim cloud sync is already working. Export/import JSON backup to move progress between devices until cloud sync is implemented.
- Edit routine times in `index.html` if your real school/training schedule changes.
