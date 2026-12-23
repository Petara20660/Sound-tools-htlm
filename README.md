# Muzuka · ムザカ

Muzuka is a zero-dependency, single-file browser digital audio workstation built with the native Web Audio API. Open `index.html` in a modern browser; there is no build step, server, account, or external audio asset to install.

## Features

- Lookahead transport with 60–200 BPM, editable time signature, metronome, cycle loop, bars/beats/ticks display, and computer-keyboard recording
- Synth, drum-machine, and audio tracks with mute, solo, volume, pan, and record arming
- Canvas arrangement with snapping, zooming, region drawing, moving, resizing, splitting, deletion, and drag-and-drop audio loops
- Piano roll with scale and quantize snapping, note drawing/moving/resizing, and velocity editing
- Sixteen-step drum sequencer with Acoustic, 808, and Lo-Fi kits
- Polyphonic ADSR synth plus procedurally generated multi-velocity instruments: piano, electric piano, bass, pad, pluck, guitar, and strings
- Procedural drum breaks, basslines, melodies, FX, and one-shot browser with previews
- Per-track three-band EQ, low-pass filter, delay, generated-impulse reverb, peak meters, and master limiting
- JSON project save/load and stereo 16-bit PCM WAV bounce through `OfflineAudioContext`

## Controls

| Input                     | Action                            |
| ------------------------- | --------------------------------- |
| Space                     | Play / Stop                       |
| R                         | Arm recording                     |
| L                         | Toggle cycle loop                 |
| M                         | Toggle metronome                  |
| X                         | Split selected region at playhead |
| Delete                    | Delete selected region or note    |
| A W S E D F T G Y H U J K | Play live chromatic notes         |
| 1–6                       | Trigger drum voices               |
| ?                         | Open shortcut help                |

Drag empty instrument lanes to create regions. Drag region edges to resize. In the piano roll, drag empty space to draw, drag notes to move them, and drag their right edges to resize. Right-click notes or regions to delete them. Drag sounds from the library onto an audio lane.

## Contributing

All HTML, CSS, and JavaScript lives in `index.html`. The script is organized into project normalization, procedural sample synthesis, audio-graph construction, lookahead scheduling, canvas rendering, editors, mixer UI, persistence, and WAV encoding sections. `window.Muzuka` exposes the current project, project loading, the audio engine, and offline rendering helpers for debugging and extension.

Audio is synthesized locally. Muzuka makes no network requests and collects no personal data.

## License

MIT © 2026 Muzuka contributors. See `LICENSE`.
