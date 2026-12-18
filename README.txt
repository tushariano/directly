DIRECTLY — Mobile PWA Prototype 0.1

WHAT THIS IS
- A mobile-first, installable web app prototype.
- Full-screen vertical video feed with swipe scrolling.
- Tap video to pause/resume.
- Like, save, share and sound controls.
- Stores basic like/save/view signals in this browser on this device.
- A simple local demo only — NOT a trained AI recommendation system.
- Sample videos load from public demo-video URLs and need internet access.

FILES
- index.html                 Main app
- manifest.webmanifest       Installable app details
- service-worker.js          Caches the app shell for repeat visits
- icons/                     App icons

IMPORTANT
- The app shell can be cached, but remote sample videos are not downloaded/offline-cached.
- Service workers and PWA installation require HTTPS (or localhost).
- This is a PWA, not an Android APK and not yet a Play Store app.
- Replace sample videos with content you have permission to use before public launch.
- No user accounts, backend, analytics server, or real AI are included yet.

NEXT
1. Open https://stackblitz.com/edit/web-platform in a browser.
2. Create/open a Static HTML / Web Platform project.
3. Upload or replace the project files with the files in this ZIP, keeping the folder structure.
4. Open the preview in its own browser tab (not only inside the editor).
5. Open the HTTPS preview link on your Android phone in Chrome.
6. From Chrome's menu, choose Install app or Add to Home screen if offered.

For a public installable link, deploy the same files to an HTTPS static host such as GitHub Pages.
