# Interval Timer

A minimalist interval timer for workouts. One HTML file, zero dependencies, works offline once loaded. Designed mobile-first for in-gym use.

## Features

- ⏱️ Configurable work / rest / reps for any interval workout (HIIT, Tabata, EMOM, circuits)
- 💾 Save, name, edit and delete your timer presets (full CRUD)
- 📱 Mobile-first UI — large tap targets, full-screen runner, safe-area aware
- 🔋 Screen stays awake during a session (Wake Lock API)
- 🔊 Audio cues — countdown beeps on the last 3 seconds, phase transition tones
- 📳 Haptic feedback on phase transitions
- 🎨 Color-coded phases — green for work, blue for rest, readable from across the room
- 💿 Local persistence via `localStorage` — your timers survive reloads
- 🚫 No accounts, no tracking, no network calls

## Install

There's nothing to install. Download `index.html` and open it in any modern browser.

### On mobile (recommended)

1. Open `index.html` in Safari (iOS) or Chrome (Android)
2. Tap the share menu → **Add to Home Screen**
3. Launch it like a native app — full-screen, no browser chrome

### Host it yourself

Drop the file on any static host:
- GitHub Pages
- Netlify drop
- Vercel
- Your own server

Or just open the file directly — `file://` works fine, but Wake Lock and some browser APIs require `https://` or `localhost`.

## Usage

1. Tap **+** to create a timer
2. Set work duration, rest duration, and number of reps
3. Tap the timer in the list to run it
4. Tap **Démarrer** — the screen takes over

The runner shows the current phase (work / rest), remaining seconds, current rep, and a progress bar. Beeps and vibrations alert you on transitions.

## Tech

Vanilla HTML / CSS / JavaScript. No build step, no framework, no package manager. Single file, ~20 KB.

Browser APIs used:
- [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) — phase transition tones
- [Screen Wake Lock API](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API) — keep the display on during a session
- [Vibration API](https://developer.mozilla.org/en-US/docs/Web/API/Vibration_API) — haptic feedback
- `localStorage` — persistence

## Roadmap (ideas, not promises)

- [ ] English locale (currently French only)
- [ ] Export / import timer presets as JSON
- [ ] Warmup countdown before the first rep
- [ ] Custom sounds
- [ ] Sequence multiple timers as a single workout
- [ ] Real PWA with offline-first service worker

PRs welcome.

## Contributing

This is a side-project. Keep it simple:

1. Open an issue first if it's a significant change
2. One feature per PR
3. No dependencies — vanilla JS only, that's the whole point
4. Keep it a single file

## License

MIT — see [LICENSE](./LICENSE).
