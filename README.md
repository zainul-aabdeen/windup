# Windup

A calm, tactile Pomodoro timer inspired by mechanical twist-up kitchen timers.

**Live app:** https://zainul-aabdeen.github.io/windup/

## Features
- **Wind-up drum dial:** Drag or use arrow keys to wind between 1 and 60 minutes, rolling smoothly back to `0` as time passes.
- **Reliable timing:** Driven by `endsAt - Date.now()` and an inline Web Worker so background tabs and refreshes stay accurate.
- **Focus cycle:** 25 min Focus, 5 min Short break, 15 min Long break after every 4 focus sessions (all customizable from 1 to 60 min).
- **Tasks & stats:** Track sessions per task, today's focus minutes, and a 7-day bar chart.
- **Custom wallpaper:** Local IndexedDB photo or animated GIF upload with resize (2560px max for static photos), dim, blur, transparent backdrop, and transparent dial options.
- **Ambient mixer & local music:** Gapless looping ambient tracks (`sounds/*.mp3` + built-in white/brown noise) and local MP3/M4A/WAV playback stored in IndexedDB with shuffle and `Off / All ∞ / 1× / 2× / One ∞` loop modes.
- **Installable PWA:** Works offline and can be installed to your desktop or phone home screen (`manifest.webmanifest` + `sw.js`).

## Testing fast mode
Open `index.html?fast=1` so each minute lasts 1 second (test data is saved separately).

## Credits
- Ambient sound recordings (`sounds/rain.mp3`, `sounds/forest.mp3`, `sounds/waves.mp3`, `sounds/fire.mp3`, `sounds/cafe.mp3`, `sounds/night.mp3`) are from [Pixabay](https://pixabay.com/).
