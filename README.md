# Muzuka · ムザカ — Stage 2

Muzuka is a zero-dependency, single-file browser digital audio workstation built with the native Web Audio API. Open `index.html` in a modern browser; there is no build step, server, account, or external audio asset to install.

## Stage 1 foundation

- Lookahead transport with 60–200 BPM, editable time signature, metronome, cycle loop, bars/beats/ticks display, and computer-keyboard recording
- Synth, drum-machine, and audio tracks with mute, solo, volume, pan, and record arming
- Canvas arrangement with snapping, zooming, region drawing, moving, resizing, splitting, deletion, and drag-and-drop audio loops
- Piano roll with scale and quantize snapping, note drawing/moving/resizing, and velocity editing
- Sixteen-step drum sequencer with Acoustic, 808, and Lo-Fi kits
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

All HTML, CSS, and JavaScript lives in `index.html`. Project normalization, procedural synthesis, audio-graph construction, scheduling, automation, MIDI FX, canvas rendering, editors, mixer UI, history, local assets, microphone capture, persistence, and WAV encoding are separate function groups. `window.Muzuka` exposes project loading, offline rendering, serialization, automation/event helpers, history, local assets, the microphone recorder, and the audio engine for debugging and extension.

Audio is synthesized or processed locally. Muzuka makes no network requests and collects no personal data. Microphone audio remains on the device unless you explicitly export it.

## License

MIT © 2026 Muzuka contributors. See `LICENSE`.
