STUDYSPACE — Your College Life, Organized.

FILES
- index.html: app interface and styles
- app.js: app behavior and local data
- manifest.json: installable PWA settings
- sw.js: offline app shell
- icon-192.png / icon-512.png: app icons

GITHUB PAGES
1. Upload all files into the ROOT of the Study repository (same level as README.md).
2. Commit changes.
3. Open Settings > Pages.
4. Choose Deploy from a branch, main, /(root), then Save.
5. Wait for the published URL.

IMPORTANT LIMITATIONS IN THIS FIRST WEB BUILD
- Subjects, assignments, activities and grades are stored in this browser's local storage.
- Uploaded files are stored in this browser's IndexedDB and are not included in the JSON backup.
- Browser notifications are permission-based and best-effort while the app/browser is running. Reliable reminders when fully closed require native Android scheduling or a push-notification backend. This must be added and tested before relying on reminders.
- No cloud sync between devices yet.
- File preview/download behavior varies by file type and Android browser.

Do not delete your existing README if you want to keep it; add the app files beside it.
