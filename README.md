# 🎹 KeyForge Piano

A localhost virtual piano with first-class keyboard mapping customization.

## Why

Every virtual piano on the web either locks you into a fixed keyboard layout or buries remapping behind unusable UX. KeyForge treats the keyboard layout as a core feature — not an afterthought.

## What it is

A single-file (or minimal-asset) browser app you run locally. No accounts, no cloud, no frameworks you didn't ask for. Just open it and play.

## Goals

- Play piano using your computer keyboard
- Remap any piano key to any keyboard key with a dead-simple "click → press" flow
- Save and load layout presets (JSON)
- Feel responsive and low-latency enough to actually be playable

## Non-goals

- MIDI device support (out of scope for v1)
- Mobile touch support (out of scope for v1)
- Recording / playback
- Sheet music rendering
- Any backend whatsoever

## Stack

- Vanilla HTML + CSS + JavaScript (no build step)
- Web Audio API for sound
- `localStorage` for persisting layout presets
- Optional: sampled audio via freely licensed piano samples (Salamander Grand Piano)

## Running it

```bash
# Just open index.html in a browser, or serve locally to avoid audio file CORS issues:
npx serve .
# or
python3 -m http.server 8080
```

## Project Structure

```
keyforge-piano/
├── index.html          # Entry point, all UI
├── style.css           # Layout and theming
├── piano.js            # Core piano logic (keys, octaves, state)
├── audio.js            # Web Audio engine (synth or sample-based)
├── mapping.js          # Keyboard mapping engine + preset management
├── ui.js               # UI interactions, remap modal, keyboard diagram
├── presets/
│   └── default.json    # Default QWERTY layout preset
├── samples/            # (Optional) .ogg piano samples, one per note
│   └── ...
└── docs/
    ├── SPEC.md
    └── DECISIONS.md    # Architectural decisions log (fill in as you go)
```

## Roadmap

See `SPEC.md` for v1 scope. Rough phase plan:

| Phase | Focus |
|-------|-------|
| v0.1 | Render piano, play notes via hardcoded keys, Web Audio synth |
| v0.2 | Keyboard mapping engine + "click → press" remap UX |
| v0.3 | Presets (save / load / import / export JSON) |
| v0.4 | Sample-based audio (Salamander or equivalent) |
| v1.0 | Polish: sustain pedal (spacebar), octave shift, visual feedback |
