# Project 70.3 — starter app

A beginner-friendly, mobile-first Progressive Web App prototype for manually tracking:
- Swim, bike, run and gym sessions
- Protein, calories (optional), carbohydrates and water
- Sleep, energy, fatigue, work readiness and soreness

## First run (computer)
1. Unzip this folder.
2. Open `index.html` in Chrome, Edge or Safari.
3. Add a test workout and a recovery check-in.
4. Refresh the page. Your entries should still be there.

This first prototype stores data in the browser's `localStorage`. It does not sync between devices. Clearing browser data can delete the records, so use the Export backup button in the Recovery tab regularly. You can restore a JSON backup with Import backup.

## Put it on your iPhone
A PWA must be hosted over HTTPS to be installable and use its service worker. The low-cost route is GitHub Pages:
1. Create a GitHub account and a new **public** repository named `project-703`.
2. Upload the contents of this folder (not the outer folder) to the repository root.
3. In repository Settings → Pages, select deploy from branch `main`, folder `/ (root)`.
4. Wait for GitHub Pages to publish. Your URL will look like `https://YOUR-USERNAME.github.io/project-703/`.
5. Open that URL in Safari on your iPhone.
6. Tap Share → Add to Home Screen → Add.

The repository is public, so do not put personal training records, passwords, API keys or private information in the repository. The app's records are stored in the browser, not in GitHub.

## Current limitations
- No cloud account or cross-device sync yet.
- No Garmin/Apple Health integration.
- No AI-generated coaching.
- No race countdown or adaptive plan yet.
- Data is stored locally in the browser on the device.

## Learning map
- HTML: page structure and forms.
- CSS: dark theme, responsive layout and navigation.
- JavaScript: form events, calculations and rendering.
- `localStorage`: browser-based persistence.
- PWA manifest + service worker: home-screen installation and offline caching.
- Next: GitHub deployment, then Supabase for secure cross-device sync.

## Important
This is a personal tracking tool, not medical advice or a substitute for a qualified coach. Training decisions should consider symptoms, injury, sleep and overall wellbeing rather than a single score.


## Version 0.2 additions
- Sport-specific session types and entry fields for running, cycling, swimming and gym.
- Weekly training-volume chart and a weekly campaign recap.
- Recovery charts for sleep, energy, work readiness, fatigue and soreness.
- Roman-inspired dark, bronze and parchment visual theme, Corinthian column details and a rotating classical quote bar.
- Existing v0.1 browser records remain compatible because the local storage key is preserved.

When updating an existing GitHub Pages repository, upload and commit the five files from this folder, replacing the previous versions. Keep the same repository and Pages settings.
