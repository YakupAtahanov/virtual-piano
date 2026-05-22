# KeyForge Piano — Technical & UX Spec

## 1. Feature Scope (v1)

### Must Have
- Rendered piano keyboard (2+ octaves visible, scrollable to more)
- Playable via computer keyboard using a customizable mapping
- "Click → press" key remapping UX
- Visual indicator on each piano key showing its assigned keyboard key
- Sustain pedal via a designated key (default: `Space`)
- Octave shift up/down (default: `Shift+Up` / `Shift+Down`)
- Preset system: save, load, delete, import (JSON file), export (JSON download)
- Persist last-used preset in `localStorage`
- Visual feedback when a note is active (key highlight)

### Nice to Have (v1.1+)
- Velocity sensitivity via key hold duration or mouse click position (vertical)
- Keyboard diagram overlay showing full QWERTY → note mapping
- Multiple synth waveforms selectable (sine, triangle, sawtooth, square)
- Volume control
- Reverb toggle (Web Audio ConvolverNode)

### Out of Scope (v1)
- MIDI I/O
- Mobile / touch
- Recording or playback
- Multi-user or network features

---

## 2. Audio Engine

### Strategy: Synth-first, Samples optional

**Phase 1 (Synth):** Use Web Audio API oscillators with an ADSR envelope.

```
OscillatorNode → GainNode (ADSR envelope) → MasterGainNode → AudioContext.destination
```

ADSR defaults for a piano-like sound:
| Parameter | Value |
|-----------|-------|
| Attack    | 5ms   |
| Decay     | 200ms |
| Sustain   | 0.3   |
| Release   | 500ms |

Waveform: `triangle` (closest to piano tone without samples).

**Phase 2 (Samples):** Load `.ogg` files (one per note, e.g. `A4.ogg`, `C5.ogg`) using `fetch` + `AudioContext.decodeAudioData`. Use a sparse sample set with pitch-shifting via `playbackRate` to cover missing notes (every 3–4 semitones is fine).

### Latency Considerations
- Create `AudioContext` on first user interaction (browser autoplay policy)
- Pre-decode all samples at load time, not on keypress
- Use `AudioBufferSourceNode` (not `<audio>` tags) — lower latency
- Schedule note start with `audioCtx.currentTime + 0.005` to avoid clicks

### Note Frequency Formula
```
f(n) = 440 * 2^((n - 69) / 12)
```
Where `n` is the MIDI note number (A4 = 69, Middle C = 60).

---

## 3. Piano Keyboard Rendering

### Layout
- Render C2 through C7 (5 octaves) as a scrollable horizontal strip
- Default visible range: C3–B4 (2 octaves, fits most screens)
- White keys: rectangular, tall
- Black keys: shorter, narrower, positioned absolutely over white keys
- Each key shows a small label with its assigned keyboard shortcut (e.g. `A`, `S`, `D`)

### Key Data Model
```js
// Each piano key object
{
  note: "C4",          // Scientific pitch notation
  midi: 60,            // MIDI number
  type: "white" | "black",
  octave: 4,
  mappedKey: "a",      // Physical keyboard key (null if unmapped)
  isActive: false      // Currently pressed
}
```

### CSS approach
- White keys: `flex` row, fixed width (e.g. 40px) and height (200px)
- Black keys: `position: absolute`, `z-index: 2`, width ~60% of white key
- Active state: class toggle (`.active`) with a CSS color transition

---

## 4. Keyboard Mapping Engine

### Data Model

A **preset** is a named JSON object:

```json
{
  "name": "Default QWERTY",
  "version": 1,
  "mappings": {
    "a": "C4",
    "w": "C#4",
    "s": "D4",
    "e": "D#4",
    "d": "E4",
    "f": "F4",
    "t": "F#4",
    "g": "G4",
    "y": "G#4",
    "h": "A4",
    "u": "A#4",
    "j": "B4",
    "k": "C5"
  },
  "sustainKey": " ",
  "octaveUpKey": "ArrowUp",
  "octaveDownKey": "ArrowDown"
}
```

The mapping is **keyboard key → note**. Internally, maintain the reverse index **note → keyboard key** for O(1) lookup when rendering key labels.

### Runtime State
```js
const state = {
  activePreset: { ...presetObject },
  keydownMap: new Map(),   // key → note, for currently held keys
  sustainActive: false,
  sustainedNotes: new Set()
}
```

### Key Event Handling
```
keydown event
  → if sustainKey: set sustainActive, highlight pedal indicator
  → if octaveUp/Down: shift all mappings by ±12 MIDI semitones, re-render labels
  → if mapped key: trigger noteOn(note), add to keydownMap, mark key active

keyup event
  → if sustainKey: set sustainActive = false, release all sustainedNotes
  → if mapped key: 
      if sustainActive → add note to sustainedNotes (don't release yet)
      else → trigger noteOff(note), mark key inactive
```

Prevent key repeat: check `event.repeat === true` and ignore.

---

## 5. Remap UX Flow

This is the core UX differentiator. The flow must feel instant and unambiguous.

### Trigger
- User clicks any piano key on screen while in **Remap Mode**
- Remap Mode is toggled by a visible button (e.g. "✏️ Remap" in the toolbar)
- In Remap Mode, the piano key CSS changes to indicate it's interactive (cursor, border)

### Remap Modal / Inline Flow
Two acceptable patterns (choose one per implementation):

**Option A — Inline highlight (preferred):**
1. Click a piano key → it glows/pulses with a "waiting" style, a small tooltip says "Press any key…"
2. User presses a physical key → mapping is applied immediately, tooltip disappears
3. If that physical key was already mapped to another note → swap (or confirm swap)
4. Press `Escape` to cancel

**Option B — Modal:**
1. Click a piano key → modal opens showing current mapping and "Press any key to remap"
2. Keypress detected → modal closes, mapping applied

### Conflict Resolution
If a physical key is already mapped to a different note:
- Show a brief inline warning: `"A" was C4 → now D4` (auto-dismisses in 2s)
- Previous mapping is automatically cleared (no confirmation dialog — keep it fast)

### Exit Remap Mode
- Click "✏️ Remap" button again (toggle off)
- Or press `Escape`
- Remap mode cannot be active while playing (or: playing is disabled during remap — TBD)

---

## 6. Preset Management

### Storage
- `localStorage` key: `keyforge_presets` → JSON array of preset objects
- `localStorage` key: `keyforge_active_preset` → preset name string

### UI
A preset bar in the toolbar:
```
[ Default QWERTY ▾ ]  [ + New ]  [ 💾 Save ]  [ ⬆ Export ]  [ ⬇ Import ]
```

- **Dropdown** lists saved presets; selecting one loads it immediately
- **+ New** duplicates current preset and prompts for a name (inline text input, no modal)
- **Save** overwrites current preset in localStorage
- **Export** downloads `presetName.json`
- **Import** opens a file picker, reads JSON, validates schema, adds to preset list

### Validation on Import
Check that the JSON has `name`, `version`, and `mappings` fields. Reject silently with a small error toast if malformed.

---

## 7. UI Layout

```
┌─────────────────────────────────────────────────────────┐
│  🎹 KeyForge         [Default QWERTY ▾] [+] [💾] [⬆][⬇] │  ← Toolbar
│                      [✏️ Remap]  [Octave: 4]  Vol: ───●  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   ┌──┬─┬──┬──┬─┬─┬──┬──┬─┬──┬─┬──┐  ... (scrollable)  │  ← Piano
│   │  │█│  │  │█│ │█ │  │█│  │█│  │                     │
│   │C │ │D │E │ │F│  │G │ │A │ │B │                     │
│   │ a│ │ s│ d│ │f│  │ g│ │ h│ │ j│                     │
│   └──┴─┴──┴──┴─┴─┴──┴──┴─┴──┴─┴──┘                     │
│                                                         │
│   [      SUSTAIN (Space)      ]                         │  ← Pedal
└─────────────────────────────────────────────────────────┘
```

### Responsive behavior
- Minimum usable width: 900px (no mobile support in v1)
- Piano strip scrolls horizontally, toolbar stays fixed
- Black keys never get clipped at scroll edges (padding on piano container)

---

## 8. Default Key Layout (QWERTY)

Maps two octaves starting at C4 (Middle C), piano-style interleaved:

| Physical Key | Note  |
|---|---|
| `a` | C4 |
| `w` | C#4 |
| `s` | D4 |
| `e` | D#4 |
| `d` | E4 |
| `f` | F4 |
| `t` | F#4 |
| `g` | G4 |
| `y` | G#4 |
| `h` | A4 |
| `u` | A#4 |
| `j` | B4 |
| `k` | C5 |
| `o` | C#5 |
| `l` | D5 |
| `p` | D#5 |
| `;` | E5 |

---

## 9. Open Questions / Decisions to Make

These are intentionally left open — log your decisions in `DECISIONS.md`.

1. **Synth vs samples from the start?** Synth is faster to ship; samples sound better. Synth first is recommended.
2. **Remap mode: inline (Option A) vs modal (Option B)?** Option A is smoother but slightly more complex to implement.
3. **Swap vs overwrite on mapping conflict?** Swap is safer UX; overwrite is simpler code.
4. **Octave shift behavior:** Shift the entire mapping up/down, or just the playback octave (transpose)? These feel the same but differ in how mappings serialize.
5. **File structure:** Single `index.html` with inline JS/CSS (easiest to run anywhere) vs split files (easier to maintain)? Split recommended for anything beyond v0.1.
