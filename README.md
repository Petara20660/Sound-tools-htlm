# Muzuka · ムザカ

Muzuka is a zero-dependency, single-file browser digital audio workstation built with the native Web Audio API. Open `index.html` in a modern browser; there is no build step, server, account, or external audio asset to install.

## Start a new song

- Choose **＋ START NEW SONG** in the Studio transport to open the setup dialog. **Project Name** defaults to `Untitled Track`, **Tempo (BPM)** defaults to `120`, and **Starter Template** offers **Blank Canvas**, **Beatmaker Starter**, and **Synth Sketchpad**.
- Blank Canvas creates one empty `Main Synth` region. Beatmaker Starter creates `Drums`, `Bass`, and `Keys`; Synth Sketchpad creates `Lead Synth` and `Arpeggio`. The starters use a four-bar/16-beat arrangement, with melodic material in C minor.
- **Create & Start** flushes the current project’s auto-save before replacement. If saving fails, Muzuka keeps the current song and leaves the dialog open. When unsaved changes are present, an explicit replacement confirmation is required.
- The searchable **How to Start a New Song** field guide summarizes the workflow: click **＋ START NEW SONG**, add notes or drag loops from the Sound Crate, then balance the Mix Board and choose **Export WAV**.

## Showcase and embedded studio

- The original DAW remains intact inside `#app`, wrapped by the responsive landing page and `#studioFrame`. Use **Enter Muzuka Studio** or **Expand Studio ↗** for the fullscreen workspace; Escape exits when no modal is open.
- **Vibe Mode** direct links using `#studio`, `#vibe`, or `?mode=studio` hide the marketing sections and open a 100vw × 100vh Studio. **Back to Showcase** clears the direct route and restores the landing page; browser Back/Forward navigation is supported.
- **Copy Studio Link** in the top navigation copies a canonical `#vibe` URL, with a local-file clipboard fallback, button confirmation, and toast.
- The landing page includes the hero, sticky navigation, interactive **Midnight Pulse** five-stem mixer, tabbed workflow previews, architecture notes, searchable field guides, shortcuts, FAQ, and MIT footer.
- The showcase mixer uses a separate five-track procedural project and the same synthesis, graph, scheduling, and analyser functions as the DAW. It does not alter the editable five-track demo project or its saved state.
- An inline AudioWorklet monitor is used when the browser permits inline worklet modules; `file://` and restricted browsers fall back to AnalyserNode metering.
- First-time visitors receive a 32-beat (8-bar) Chords/Drums/Bass/Lead/Arpeggio demo in C minor. MIDI, live typing, and sample playback share A4 = 440 Hz tuning, and saved IndexedDB projects still take precedence.
- **Quick Tour** provides four non-modal spotlight steps for Play, mute/solo, MIDI editing, and the Sound Crate. A gentle first-visit prompt offers **Start 30-Second Tour** and **Skip**; double-clicking a melodic MIDI region opens the Piano Roll directly.
- **New Empty Project** and **Load Demo Song** remain one-click project switches. Pending auto-save is flushed before each switch, and the destination project then persists normally. The guided **＋ START NEW SONG** flow adds template setup and unsaved-work confirmation.
- New projects and the showcase default to 0.5 master gain (approximately −6 dB) with the brickwall limiter enabled. The limiter can be toggled in Mastering Studio.
- Hardware MIDI is opt-in and gracefully disabled with an explanatory tooltip when unavailable. Microphone capture checks `isSecureContext` before requesting permission.
- Small screens receive a dismissible desktop recommendation. Studio-focused Space/Arrow keys are prevented from scrolling the landing page, and animation frames stop when the workspace is idle.
- The FAQ, About modal, and footer disclose **On-Device Audio** operation: zero cookies, zero analytics, zero audio uploads, and device-local project/pack/activation storage. Optional Pro verification sends only license-verification fields, never audio or projects.

## Free tier, Muzuka Pro, and expansion packs

- The core DAW is free with up to 6 tracks, built-in instruments/samples, stereo WAV mix export, and IndexedDB saving. Track limits apply to manual adds, audio drops/imports, MIDI Region Generator, and project loading. Over-limit imports leave the current project unchanged; deactivating Pro never deletes existing tracks.
- **Muzuka Pro** unlocks unlimited tracks, multi-track stem export, Mid/Side stereo width, and custom LUFS targeting with live-match makeup gain. Free rendering forces unity width/gain even when a saved Pro project contains advanced settings.
- **Pro Trial: ON / OFF** in **Pro Settings & Controls** enables every Pro feature for pre-launch testing without a payment gateway. A subtle top-bar badge shows `PRO TRIAL` or `PRO` while Pro is active. Trial uses the separate `muzuka.pro-trial.v1` localStorage flag; turning it OFF preserves existing tracks but restores Pro locks, and activating a license ends Trial.
- The publisher can disable Trial for paid launch with `MUZUKA_PRO.trialEnabled = false`. License-key verification remains available in the collapsible **License Key Activation** section.
- The unified **Pro Settings & Controls** panel groups **Unlimited Tracks**, **Multi-Track Stem Exporter**, **Mastering Studio Suite**, and **Sound Pack Creator**. Mastering controls include Mid/Side width, `-14 LUFS · Streaming`, `-9 LUFS · Club`, and the brickwall limiter ceiling; Pack Creator is Pro-gated.
- Enter `MUZUKA-PRO-DEMO` in **Pro Settings & Controls → License Key Activation** for offline testing. Activation stores only a minimal versioned flag and timestamp in `localStorage`; the raw license key is never persisted, and startup never requires revalidation.
- For a custom serverless verifier, keep `MUZUKA_PRO.provider = "custom"` and set `verificationEndpoint` to an HTTPS endpoint with CORS enabled. Muzuka sends `POST { "licenseKey": "...", "product": "muzuka-pro" }` with credentials omitted and accepts `{ "active": true }` or `{ "valid": true }`.
- For Gumroad, set `provider = "gumroad"` and `productId` to the product ID. The default `https://api.gumroad.com/v2/licenses/verify` preset sends form-encoded `product_id` and `license_key`, and accepts `{ "success": true }`. A custom HTTPS endpoint can override the preset.
- For Lemon Squeezy, set `provider = "lemonsqueezy"`. The default `https://api.lemonsqueezy.com/v1/licenses/activate` preset sends form-encoded `license_key` and `instance_name`, and accepts `activated: true` or an active license status. A stable random instance ID is generated per browser and stored separately under `muzuka.pro.instance.v1`; `instanceName` can override it. The raw license key is never stored.
- Provider APIs must permit browser CORS. If they do not, use `provider = "custom"` with a serverless CORS proxy that returns `active: true`; no custom backend server or user account is required. Loopback HTTP is allowed for local development. Never embed Lemon Squeezy, Gumroad, or other provider secret keys in the HTML; payment/license secrets must remain server-side.
- Browser-only activation is an offline convenience, not tamper-proof DRM. Store and support URLs are configured independently through `MUZUKA_LINKS` (`pro`, `support`, `sponsors`, `gumroad`, and `lemonSqueezy`). Empty links render as disabled configuration notices and make no request.
- Drop `.muzuka-pack` or `.json` files anywhere, or use **Install Pack** in the Sound Crate. Packs are validated, namespaced, limited to 1 MB each, and persisted in localStorage. Reimporting the same pack ID replaces it. Projects referencing pack content require that pack to be installed.

### Expansion pack JSON

```json
{
  "format": "muzuka-pack",
  "version": 1,
  "id": "neon-essentials",
  "name": "Neon Essentials",
  "author": "Muzuka Community",
  "genre": "Synthwave",
  "description": "Procedural keys, drums, and MIDI grooves",
  "color": "#55e6ff",
  "bpm": 120,
  "instruments": {
    "glass-keys": {
      "name": "Glass Keys",
      "kind": "synth",
      "patch": {
        "waveform": "triangle",
        "adsr": {
          "attack": 0.01,
          "decay": 0.3,
          "sustain": 0.6,
          "release": 0.4
        },
        "filter": { "frequency": 4200, "q": 1.2 },
        "lfo": { "rate": 3, "depth": 0.15, "destination": "filter" }
      }
    },
    "warm-keys": {
      "name": "Warm Keys",
      "kind": "sample",
      "recipe": "epiano",
      "bases": [40, 52, 64, 76],
      "duration": 2.6,
      "gate": false
    }
  },
  "kits": {
    "tight": {
      "name": "Tight Kit",
      "baseKit": "808",
      "recipe": {
        "kick": {
          "duration": 0.5,
          "pitch": 1.2,
          "decay": 1.4,
          "noise": 0.8,
          "drive": 1.3
        }
      }
    }
  },
  "grooves": [
    {
      "id": "boot",
      "name": "Boot",
      "beats": 4,
      "bpm": 120,
      "trackType": "drum",
      "kit": "tight",
      "notes": [
        { "pitch": 36, "start": 0, "duration": 0.2, "velocity": 0.9 },
        { "pitch": 38, "start": 1, "duration": 0.2, "velocity": 0.8 }
      ]
    }
  ]
}
```

Instrument and kit collections may be objects or arrays. Sample recipes support `grand`, `epiano`, `bass`, `pad`, `pluck`, `guitar`, and `strings`. Drum recipes support per-voice `duration`, `pitch`, `decay`, `noise`, and `drive`; omitted voices use safe defaults. `baseKit` preserves the `acoustic`, `808`, or `lofi` synthesis character. Grooves can be dragged to the timeline or added at the playhead.

Optional `bpm` metadata preserves a pack's intended tempo (60–200). Root BPM supplies the default for grooves that omit their own BPM, and a groove-level value overrides it. Inserting a tempo-tagged groove into a project at a different BPM scales its region and notes to preserve the original duration in seconds; at the intended BPM, its beat notation is unchanged. Packs without BPM retain the original behavior and use the project timeline unchanged. Sound Pack Creator exports include the current project BPM.

### Sound Pack Creator

- Choose **Create Pack** beside **Install Pack** in the Sound Crate, or open it from **Pro Settings & Controls**. The creator scans the current session and provides title, author, genre, description, and accent-color metadata fields.
- Instrument and drum-kit rows default to modified/factory-aware selections. Every MIDI region is listed with a preview button and an independent checkbox. Selection controls support quick All/Clear actions, and empty exports are rejected.
- **Export JSON Expansion Pack** runs the same normalization and validation as the drag-and-drop importer, then downloads `[pack-slug].json`. **Install a Test Copy in the Sound Crate** additionally installs the normalized pack immediately with its metadata and accent badge.
- Creator exports preserve the project BPM, ADSR, filter, LFO, saturation, sample trim/reverse, drum recipes and base kits, and MIDI notes. Selected patches/kits are linked to their grooves; unselected custom content falls back to built-in recipes for standalone use.
- Limits match the importer: 32 instrument patches, 16 drum kits, 64 grooves, and 1024 notes per groove. Preview plays up to 256 notes. Recorded or imported audio buffers are never embedded.

## Stage 1 foundation

- Lookahead transport with 60–200 BPM, editable time signature, metronome, cycle loop, bars/beats/ticks display, and computer-keyboard recording
- Synth, drum-machine, and audio tracks with mute, solo, volume, pan, and record arming
- Canvas arrangement with snapping, zooming, region drawing, moving, resizing, splitting, deletion, and drag-and-drop audio loops
- Piano roll with scale and quantize snapping, note drawing/moving/resizing, and velocity editing
- Sixteen-step drum sequencer with Acoustic, Electronic, and Lo-Fi kits
- Polyphonic ADSR synth plus a physical-modeling grand piano with velocity-scaled partials, a filtered hammer transient, stereo unison detuning, two-stage decay, and a 180 ms damper release; procedural electric piano, bass, pad, pluck, guitar, and strings remain available
- Procedural drum breaks, basslines, melodies, FX, and one-shot browser with previews
- Per-track three-band EQ, low-pass filter, delay, generated-impulse reverb, cached and smoothed peak meters, and master limiting
- Audio-clock playhead overlays, live typing-key feedback, and edit-driven canvas redraws keep animation smooth without repainting static notes every frame; short laptop screens retain visible project actions and a larger arrangement area
- JSON project save/load and stereo 16-bit PCM WAV bounce through `OfflineAudioContext`

## Stage 2 production workflow

- **Automation:** toggle editable timeline lanes for volume, pan, and low-pass cutoff. Click to add breakpoints, drag to adjust, and double-click to remove. Live playback and offline bounces share interpolated `AudioParam` ramps.
- **Local audio:** drop WAV, MP3, or OGG files onto the timeline or into **Your Audio** in the Sound Crate. Imported source bytes are embedded in exported project JSON; no uploads occur.
- **Microphone:** arm an audio track and press Record. `getUserMedia` captures a new region with a live waveform. Permission is requested only when recording starts.
- **MIDI FX:** use Track Controls for Up, Down, Up/Down, and Random arpeggiation at 1/8 or 1/16, plus root/scale locking with piano-roll highlighting and region quantization.
- **Pro mixing:** each channel includes a dynamics compressor and wet/dry tape saturation. The master strip includes a real-time FFT spectrum analyzer.
- **History:** snapshot-based undo/redo covers automation, region and note edits, track changes, mixer edits, recording, and continuous parameter edits.
- **Keyboard Play:** open the interactive two-octave keyboard, play with the computer keyboard, shift octaves, and record into armed instrument tracks.

## Stage 3 flagship sound design and mastering

- **Muzuka Engine:** open the ◈ track-header button for rotary ADSR, filter, and LFO controls. Route LFO to pitch or filter, and edit sample trim/reverse on an interactive waveform. Processing applies to live voices and offline renders.
- **Mastering Studio:** mid/side stereo width using ChannelSplitter/ChannelMerger, Clean/Warm Analog/Club Punch EQ styles, fast compression with a hard brickwall ceiling, and stereo K-weighted LUFS plus true-peak metering.
- **Tempo Fit:** follow project tempo from a source BPM, transpose audio by ±12 semitones, and drag region fade-in/fade-out handles. Gain envelopes are shared by live playback and bounce.
- **MIDI Region Generator:** generate Lo-Fi, House, Trap, Synthwave, or Funk drums, basslines, and chord progressions with complexity and fill controls. Piano Roll swing and humanize add deterministic organic timing and velocity variation.
- **Local persistence:** debounced IndexedDB auto-save restores the full project, Engine/mastering settings, and imported or recorded audio after reload. No audio leaves the device.
- **Stem export:** render every unmuted track independently through `OfflineAudioContext` and download individual stereo WAV stems.

## Controls

| Input                     | Action                                                 |
| ------------------------- | ------------------------------------------------------ |
| Space                     | Play / Stop                                            |
| R                         | Arm recording / start or stop an armed microphone take |
| L                         | Toggle cycle loop                                      |
| M                         | Toggle metronome                                       |
| X                         | Split selected region at playhead                      |
| Shift+A                   | Toggle automation lanes                                |
| Delete                    | Delete selected region or note                         |
| Ctrl/Cmd+Z                | Undo                                                   |
| Ctrl/Cmd+Shift+Z          | Redo                                                   |
| Ctrl/Cmd+K                | Open Keyboard Play                                     |
| Z / C                     | Octave down / up                                       |
| A W S E D F T G Y H U J K | Play live chromatic notes                              |
| 1–6                       | Trigger drum voices                                    |
| ?                         | Open shortcut help                                     |

Drag empty instrument lanes to create regions. Double-click a melodic MIDI region to open the Piano Roll; drum regions open the Step Sequencer. Drag region edges to resize. In the piano roll, drag empty space to draw, drag notes to move them, and drag their right edges to resize. Right-click notes or regions to delete them. Drag sounds from the Sound Crate onto an audio lane. In automation lanes, click to add a node, drag to adjust it, and double-click to remove it.

## Contributing

All HTML, CSS, and JavaScript lives in `index.html`. The showcase shell, five-stem ShowcasePlayer, project normalization, procedural synthesis, audio-graph construction, scheduling, automation, MIDI FX, the Muzuka Engine, mastering, tempo-fit processing, MIDI region generation, canvas rendering, editors, mixer UI, history, local assets, microphone capture, IndexedDB persistence, stem rendering, and WAV encoding are separate function groups. `window.Muzuka` exposes project loading, offline master/stem rendering, serialization, automation/event helpers, history, local assets, persistence, the microphone recorder, the audio engine, Pro/pack controls, the Sound Pack Creator, and the independent showcase player for debugging and extension.

Built-in instruments, impulse responses, and loops are synthesized locally from mathematical algorithms; no built-in audio files or external samples are included. Audio is synthesized or processed locally. Microphone audio, imported audio, projects, packs, Pro Trial, and activation data remain on the device unless you explicitly export them. Muzuka uses zero cookies, zero analytics, and zero audio uploads. The only automatic outbound request is optional, user-initiated Pro license verification to the configured HTTPS endpoint; it contains only license-verification fields such as the key and product/instance identifiers. Store/support links open only when clicked. You are responsible for ensuring that you have the necessary rights to any audio, packs, or grooves you import or record.

## License

MIT © 2026 Muzuka contributors. See `LICENSE`.
