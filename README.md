# POCKET//CHIP

A retro handheld-style 8-bit chiptune synth that runs in one HTML file.

**This is my first project made with Freebuff.** I used Freebuff to build, fix, and test this synth. It was a learning project for me, and Freebuff helped me ship it.

https://patricksheawebdev.github.io/pocket-chip/

## Run it

No install, no build step, no dependencies.

1. Open `chiptune.html` in a modern desktop browser (Chrome, Edge, Firefox, or Safari).
2. Click **SOUND** to turn on audio. Browsers block audio until you interact with the page.

`index.html` is an identical copy of `chiptune.html`, so the project can also be served with GitHub Pages.

## Features

- **4 oscillator waveforms:** pulse (12.5%, 25%, 50%, and PWM with adjustable rate), triangle, sawtooth, and LFSR noise.
- **ADSR envelope** with velocity sensitivity control.
- **Arpeggiator:** off, up, down, up-down, down-up, converge, diverge, random, as played. Synced to BPM with 1/2 to 1/32 rates, normal/triplet/dotted timing, 1 to 3 octave range, and gate control.
- **16-step sequencer:** 16th-note steps synced to BPM. Drag a note cell up or down to change pitch, use the mouse wheel over a cell, or click to hear a preview. Each step has a gate and accent toggle.
- **Effects:** low-pass filter (cutoff and resonance), chorus, stereo delay (echo time and feedback), and an 8-bit crush (8 kHz sample-hold, 6-bit depth).
- **Presets:** save and delete presets in the browser with `localStorage`.
- **Web MIDI input:** play with a MIDI controller, with device select and pitch bend support.
- **Mini keyboard:** 2 octaves on screen, plus QWERTY keys (`Z S X D C V G B H N J M` and `Q 2 W 3 E R 5 T 6 Y 7 U I`). Octave shift covers C1 to C7.
- **Display:** LED-style screen with a sequencer view and an FX view, a live mini oscilloscope, and an animated pixel character.

## Controls

| Action | Control |
| --- | --- |
| Play or stop sequencer | **SEQ** button or **Space** |
| Change step pitch | Drag the note cell up/down, mouse wheel, `ArrowUp`/`ArrowDown`, or right-click to lower by 1 |
| Preview a step note | Click the note cell |
| Toggle gate | Click the thin bar below the note label |
| Toggle accent | Click **ACC** below the gate bar |
| Switch LCD panel | **SEQ** / **FX** tabs |

## Tech

- One file: HTML, CSS, and JavaScript are inline in `chiptune.html`.
- Audio: Web Audio API with an `AudioWorklet` synthesis core. Falls back to a ScriptProcessor path if `AudioWorklet` is not available.
- No libraries, no frameworks, no network requests.

## Notes

- The note labels in the step cells were recently made larger and higher contrast for readability.
- The layout targets a 1080p viewport with no scrolling and adapts to smaller screens.
- Web MIDI needs a browser that supports it and a secure context (HTTPS or `localhost`).
