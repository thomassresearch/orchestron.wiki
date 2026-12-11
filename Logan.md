<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Pads and Atmospheres](https://github.com/thomassresearch/orchestron/wiki/Pads) › Logan

# Logan

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Lillian-Frances-Evolving-Fm-Pad) | [Next](https://github.com/thomassresearch/orchestron/wiki/Pad-With-Vcos-And-Lfos) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

[Download Logan](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Logan.orch.instrument.json), import and save it in **Instrument Design**, then add it to the rack in **Perform**. Route **Stereo Output** to **Master**. Logan is a polyphonic Melody instrument that changes the shape of a sustained tone.

## Sweep between wave shapes

Hold a note for five seconds to hear Logan sweep between two wave shapes. Change **Timbre** and play the note again to compare the starting tones. Shorten **Evolution** to fit the sweep into a short phrase.

## Performance controls

| Control | Logan |
| --- | --- |
| Timbre | Initial shape, 0.05–0.97; default 0.93 |
| Evolution | Shape sweep duration, 0.1–20 seconds; default 5 |
| Release | 0.01–3 seconds; default 0.5 |
| Level | Per-channel gain, 0–0.25; default 0.06 |

![Logan controls for the starting wave shape, sweep duration, release and level](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/logan_controls.png)

Settings are read when each note starts. Held notes retain their settings.
Velocity changes final loudness without changing modulation depth. For dense chords, reduce **Level** or lower the mixer strip to leave headroom. The source project's delay and reverb are not included.

<!-- pagebreak -->

## Instrument graph

To explore Logan’s waveform in **Instrument Design**, follow the native Csound opcodes `phasor` and `mirror`. The first creates a repeating ramp and the second folds it back at the limits. The catalog’s `linseg_a` selects the audio-rate form of Csound’s `linseg` for a smooth transition between shapes.

![Logan's editable phase-shaping graph](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/instrument_logan.jpg)

Logan and [Enough](https://github.com/thomassresearch/orchestron/wiki/Enough) are adaptations of [joel / ebmtranceboy’s altamax Csound project](https://ide.csound.com/editor/pXPRc5Y1vALtxqgszdhI).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Lillian-Frances-Evolving-Fm-Pad) | [Next](https://github.com/thomassresearch/orchestron/wiki/Pad-With-Vcos-And-Lfos) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
