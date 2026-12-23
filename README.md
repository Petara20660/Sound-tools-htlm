# Muzuka · ムザカ — Stage 3

Muzuka is a zero-dependency, single-file browser digital audio workstation built with the native Web Audio API. Open `index.html` in a modern browser; there is no build step, server, account, or external audio asset to install.

## Showcase and embedded studio

- The original DAW remains intact inside `#app`, wrapped by the responsive landing page and `#studioFrame`. Use **Open Full Studio** or **Launch Muzuka Studio** for the fullscreen workspace; Escape exits when no modal is open.
- **Vibe Mode** direct links using `#studio`, `#vibe`, or `?mode=studio` hide the marketing sections and open a 100vw × 100vh Studio. **Back to Overview** clears the direct route and restores the landing page; browser Back/Forward navigation is supported.
- **Copy Direct Studio Link** in the top navigation copies a canonical `#vibe` URL, with a local-file clipboard fallback, button confirmation, and toast.
- The landing page includes the hero, sticky navigation, interactive **Midnight Pulse** five-stem mixer, tabbed workflow previews, architecture notes, searchable guide, shortcuts, FAQ, and MIT footer.
- The showcase mixer uses a separate five-track procedural project and the same synthesis, graph, scheduling, and analyser functions as the DAW. It does not alter the editable four-track demo project or its saved state.
- An inline AudioWorklet monitor is used when the browser permits inline worklet modules; `file://` and restricted browsers fall back to AnalyserNode metering.
- First-time visitors receive a 32-beat (8-bar) Chords/Drums/Bass/Lead demo with the original track IDs and audio lane preserved. Saved IndexedDB projects still take precedence.
- New projects and the showcase default to 0.5 master gain (approximately −6 dB) with the brickwall limiter enabled. The limiter can be toggled in Mastering Assistant.
- Hardware MIDI is opt-in and gracefully disabled with an explanatory tooltip when unavailable. Microphone capture checks `isSecureContext` before requesting permission.
- Small screens receive a dismissible desktop recommendation. Studio-focused Space/Arrow keys are prevented from scrolling the landing page, and animation frames stop when the workspace is idle.
- The FAQ, About modal, and footer disclose **100% Local & Private** operation: zero cookies, zero analytics, zero cloud servers, and device-local audio/IndexedDB processing.

## Stage 1 foundation

- Lookahead transport with 60–200 BPM, editable time signature, metronome, cycle loop, bars/beats/ticks display, and computer-keyboard recording
- Synth, drum-machine, and audio tracks with mute, solo, volume, pan, and record arming
- Canvas arrangement with snapping, zooming, region drawing, moving, resizing, splitting, deletion, and drag-and-drop audio loops
- Piano roll with scale and quantize snapping, note drawing/moving/resizing, and velocity editing
- Sixteen-step drum sequencer with Acoustic, Electronic, and Lo-Fi kits
- Polyphonic ADSR synth plus procedural multi-velocity piano, electric piano, bass, pad, pluck, guitar, and strings
- Procedural drum breaks, basslines, melodies, FX, and one-shot browser with previews
- Per-track three-band EQ, low-pass filter, delay, generated-impulse reverb, peak meters, and master limiting
- JSON project save/load and stereo 16-bit PCM WAV bounce through `OfflineAudioContext`

## Stage 2 production workflow

- **Automation:** toggle editable timeline lanes for volume, pan, and low-pass cutoff. Click to add breakpoints, drag to adjust, and double-click to remove. Live playback and offline bounces share interpolated `AudioParam` ramps.
- **Local audio:** drop WAV, MP3, or OGG files onto the timeline or into **Your Audio** in the library. Imported source bytes are embedded in exported project JSON; no uploads occur.
- **Microphone:** arm an audio track and press Record. `getUserMedia` captures a new region with a live waveform. Permission is requested only when recording starts.
- **MIDI FX:** use the Track Inspector for Up, Down, Up/Down, and Random arpeggiation at 1/8 or 1/16, plus root/scale locking with piano-roll highlighting and region quantization.
- **Pro mixing:** each channel includes a dynamics compressor and wet/dry tape saturation. The master strip includes a real-time FFT spectrum analyzer.
- **History:** snapshot-based undo/redo covers automation, region and note edits, track changes, mixer edits, recording, and continuous parameter edits.
- **Musical Typing:** open the interactive two-octave keyboard, play with the computer keyboard, shift octaves, and record into armed instrument tracks.

## Stage 3 flagship sound design and mastering

- **Muzuka Engine:** open the ◈ track-header button for rotary ADSR, filter, and LFO controls. Route LFO to pitch or filter, and edit sample trim/reverse on an interactive waveform. Processing applies to live voices and offline renders.
- **Mastering Assistant:** mid/side stereo width using ChannelSplitter/ChannelMerger, Clean/Warm Analog/Club Punch EQ styles, fast compression with a hard brickwall ceiling, and stereo K-weighted LUFS plus true-peak metering.
- **Tempo Fit:** follow project tempo from a source BPM, transpose audio by ±12 semitones, and drag region fade-in/fade-out handles. Gain envelopes are shared by live playback and bounce.
- **Smart Session Player:** generate Lo-Fi, House, Trap, Synthwave, or Funk drums, basslines, and chord progressions with complexity and fill controls. Piano Roll swing and humanize add deterministic organic timing and velocity variation.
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
| Ctrl/Cmd+K                | Open Musical Typing                                    |
| Z / C                     | Octave down / up                                       |
| A W S E D F T G Y H U J K | Play live chromatic notes                              |
| 1–6                       | Trigger drum voices                                    |
| ?                         | Open shortcut help                                     |

Drag empty instrument lanes to create regions. Drag region edges to resize. In the piano roll, drag empty space to draw, drag notes to move them, and drag their right edges to resize. Right-click notes or regions to delete them. Drag sounds from the library onto an audio lane. In automation lanes, click to add a node, drag to adjust it, and double-click to remove it.

## Contributing

All HTML, CSS, and JavaScript lives in `index.html`. The showcase shell, five-stem ShowcasePlayer, project normalization, procedural synthesis, audio-graph construction, scheduling, automation, MIDI FX, the Muzuka Engine, mastering, tempo-fit processing, Session Players, canvas rendering, editors, mixer UI, history, local assets, microphone capture, IndexedDB persistence, stem rendering, and WAV encoding are separate function groups. `window.Muzuka` exposes project loading, offline master/stem rendering, serialization, automation/event helpers, history, local assets, persistence, the microphone recorder, the audio engine, and the independent showcase player for debugging and extension.

Built-in instruments, impulse responses, and loops are synthesized locally from mathematical algorithms; no built-in audio files or external samples are included. Audio is synthesized or processed locally, and Muzuka makes no network requests. Microphone audio and imported audio remain on the device unless you explicitly export them. You are responsible for ensuring that you have the necessary rights to any audio you import or record.

## License

MIT © 2026 Muzuka contributors. See `LICENSE`.
