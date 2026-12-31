# Mini Quiz Studio

Link-based, offline-ready client-side quiz builder and player with 10-minute Web Audio API synthesized background music. All quiz data stays inside the URL fragment (`#quiz=...`) with no server, database, login, or tracking.

- **Repository:** https://github.com/Dev-afk235/Mini-Shareable-quiz

## Features
- **MCQ Mode:** Up to **5 questions**, **450 characters** max per question (with live counter and bounded card height), **50 characters** max per option, and a custom glossy glass dropdown for selecting the correct answer.
- **One-Line Questions Mode:** Up to **3 questions**, **450 characters** max per question, and **450 characters** max per answer, with answer checking and reveal in play mode.
- **Synced Squircle Icon & Music Bar:** `./icon.png` is synced across `index.html`, `manifest.webmanifest`, and `sw.js`; tapping the squircle music icon or first interaction starts the 10-minute Web Audio synth (with `Play`/`Pause` control and no extra `App` button in the bar).
- **Smart Install Prompt:** Hidden when already installed (`standalone` / `getInstalledRelatedApps()`).
- **PWA / Offline Support:** Uses `manifest.webmanifest`, `sw.js`, and `icon.png`.

## Repository Files
- `index.html` — Standalone quiz builder, URL encoder/decoder, audio engine, and player.
- `manifest.webmanifest` — PWA metadata and synced squircle icon definition.
- `sw.js` — Service worker for offline caching (`./icon.png`).
- `icon.png` — 512×512 app icon in the repository root.
- `README.md` — Project documentation.

## Disclaimer
AI-generated client-side code. No backend, credentials, or tracking. Provided **"as is"** without warranty; use at your own risk.

## License
Licensed under the **MIT License**. See [LICENSE](./LICENSE) for details.
