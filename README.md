# Free Speech-to-Text PWA (No billing)

This is a simple installable PWA that uses your browser's Speech Recognition (often backed by Google on Chrome) to transcribe **microphone audio**.

## Important limitation
Web Speech API transcribes what the mic hears. It cannot directly transcribe an uploaded file or URL audio silently.
You *can* play audio out loud and let the mic pick it up (best in a quiet room). Many streaming sites are DRM-protected and won't allow direct playback in this page.

## Deploy to GitHub Pages (free)
1. Create a GitHub repo (public is simplest).
2. Upload these files to the repo root.
3. Repo Settings -> Pages -> Deploy from branch -> main / root.
4. Open the URL GitHub gives you.
5. On Android Chrome: ⋮ -> Add to Home screen.

## Files
- index.html
- manifest.json
- service-worker.js
- icon-192.png
- icon-512.png
