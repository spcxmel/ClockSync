# ClockSync PWA — Neon Edition

This package turns the ClockSync web prototype into an installable Progressive Web App (PWA).

## Features
- Personal schedule: add, complete, and delete tasks
- Time tracking / focus timer
- Focus Mode timer
- XP, levels, achievements, and rewards
- Saves progress in the browser on the device
- App icon, standalone display, and offline caching after first visit

## Install on Android
1. Upload the contents of this folder to a static HTTPS host (for example GitHub Pages or Netlify). Keep `index.html`, `manifest.webmanifest`, `service-worker.js`, and the `icons` folder together.
2. Open the published HTTPS address in Chrome on your Android phone.
3. Tap Chrome's menu (⋮) and choose **Install app** or **Add to Home screen**.
4. Launch ClockSync from the new home-screen icon.

## Important limitations
This is a PWA, not a signed native Android APK. A PWA can be installed from a supported browser, but native notification blocking for other apps and guaranteed alarms while the app is closed are not included. Focus Mode is an in-app timer.
