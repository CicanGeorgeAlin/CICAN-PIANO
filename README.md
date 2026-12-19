# CICAN PIANO

**One note at a time.** A free, browser-based piano learning experience designed for complete beginners.

## First release
- Responsive, playable two-octave keyboard with browser-generated tones (Web Audio API).
- Note names and note/frequency feedback.
- Seven guided beginner lessons.
- Note-finding practice exercise and a first five-note melody.
- Local progress tracking; no account, subscription, API key, or backend required.
- Touchscreen and computer keyboard support.

## Install on a phone

Open the published site in Chrome on Android and use the browser menu → **Add to Home screen** (or **Install app**, when offered). The app manifest requests a standalone app window; its shell can be cached for repeat visits. Full-screen mode is also available inside the app.

## Run locally
Open index.html in a modern browser. Audio begins after a user interaction because browsers restrict autoplay.

## Publish with GitHub Pages
Open repository Settings → Pages, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

Expected site: https://cicangeorgealin.github.io/CICAN-PIANO/

## Next development stages
Add note-reading and staff notation, rhythm and metronome training, scales and chords, expanded song lessons, MIDI keyboard input, accessibility refinements, and automated browser tests.

The initial keyboard uses synthesized tones rather than sampled concert-grand recordings.