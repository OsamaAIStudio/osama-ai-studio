OSAMA AI STUDIO — prototype 0.1

What this prototype does:
- Responsive Arabic RTL dashboard for phone and desktop.
- Saves scripts, character descriptions/reference images, scene prompts, and voice text in this browser's local storage.
- Exports/imports a JSON backup.
- Includes a PWA manifest and service worker for installability after HTTPS hosting.

Important:
- This is the first working interface, NOT a full AI generator yet.
- No image/video/audio model is connected, and no generation credits are consumed.
- AI generation requires a connected provider/API or a separately hosted open-source model. Free usage may have quotas and is not guaranteed unlimited.

To test:
1. Open index.html in a browser (basic functions work; PWA install requires HTTPS hosting).
2. For installation on Android/desktop, publish the folder to an HTTPS static host such as GitHub Pages.
3. Open the published HTTPS URL in Chrome and choose Install app / Add to Home screen.

Next development step:
Connect a backend safely (never put private API keys in browser JavaScript), then add image generation, image-to-video/text-to-video, voice generation, and timeline export.
