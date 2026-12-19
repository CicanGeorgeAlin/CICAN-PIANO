# CICAN PIANO

**One note at a time.** A free, browser-based piano learning experience designed for complete beginners.

## First release
- Responsive, playable two-octave keyboard with browser-generated tones (Web Audio API).
- Note names and note/frequency feedback.
- 14 sequenced beginner lessons, each with a guided keyboard exercise and automatic pitch checking.
- Interactive note-finding and treble-staff reading exercises.
- Two first-repertoire melodies: Mary Had a Little Lamb and Ode to Joy.
- Local progress tracking; no account, subscription, API key, or backend required.
- Touchscreen and computer keyboard support.

## Install on a phone

Open the published site in Chrome on Android and use the browser menu → **Add to Home screen** (or **Install app**, when offered). The app manifest requests a standalone app window; its shell can be cached for repeat visits. Full-screen mode is also available inside the app.

## Run locally
Open index.html in a modern browser. Audio begins after a user interaction because browsers restrict autoplay.

## Publish with GitHub Pages
Open repository Settings → Pages, select **Deploy from a branch**, choose **main** and **/(root)**, then save.

Expected site: https://cicangeorgealin.github.io/CICAN-PIANO/

## Learning design

The 14-lesson beginner pathway introduces posture and relaxed movement, keyboard geography, middle C, the seven note names, black-key naming, finger numbers, first patterns, treble-clef lines and spaces, ledger-line middle C, and basic note values. Each lesson includes a tailored keyboard challenge that checks the exact requested pitch and gives immediate feedback. Interactive staff-reading practice and two beginner melodies are included as early practice tools. The course is designed to grow in carefully sequenced stages; it is not an accredited university qualification.

## Next development stages
Next stages: add visual demonstrations, bass clef and grand staff, timed rhythm and metronome training, scales and chords, richer song lessons, MIDI keyboard input, accessibility refinements, and automated browser tests.

The initial keyboard uses synthesized tones rather than sampled concert-grand recordings.