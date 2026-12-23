# Phone tempo stick

A putting tempo trainer that runs on the phone, no stick needed. Lay the phone beside the putter, long side along the line, and a stripe moves at real size in your tempo, with the TempoStick's sound.

## Install on iPhone

1. Open the app's GitHub Pages link in **Safari**.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open it from the home-screen icon. It runs full screen and works offline.
4. First time: tap **Calibrate** and match the outline to a bank card, so sizes are true.

Before practising, turn the silent switch off and set Auto-Lock to Never.

## What's in it

- `index.html` – the whole app (motion curves fitted to the original TempoStik at 90 bpm / rhythm 2.0, the stick's cue sound embedded).
- `manifest.webmanifest`, `icon-*.png` – home-screen name and icon.
- `sw.js` – offline cache. Bump `VERSION` in it whenever `index.html` changes.
