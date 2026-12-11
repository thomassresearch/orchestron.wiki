<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Pads and Atmospheres](https://github.com/thomassresearch/orchestron/wiki/Pads) › Enough

# Enough

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Ebm-Dw-Dark-Pwm-Pad) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm-Pad) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

[Download Enough](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Enough.orch.instrument.json), import and save it in **Instrument Design**, then add it to the rack in **Perform**. Route **Stereo Output** to **Master**. Enough is a polyphonic Melody instrument with a bright attack that softens as you hold a note.

## Shape the FM attack

Hold a note and listen as the bright FM tone fades to a pure sine wave over two seconds. Raise **Evolution** to stretch out the change or increase **Timbre** for a more pronounced attack. Try a stereo delay or reverb for a spacious pad.

## Performance controls

| Control | Enough |
| --- | --- |
| Timbre | Final FM-depth multiplier, 0–2; default 1 |
| Evolution | Multiplies modulation-envelope times, 0.25–4; default 1 |
| Release | 0.01–3 seconds; default 0.2 |
| Level | Per-channel gain, 0–1; default 0.5 |

![Enough controls for FM timbre, evolution, release and level](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/enough_controls.png)

Settings are read when each note starts. Held notes retain their settings.
Velocity changes final loudness without changing modulation depth. For dense chords, reduce **Level** or lower the mixer strip to leave headroom. The source project's delay and reverb are not included.

Enough and [Logan](https://github.com/thomassresearch/orchestron/wiki/Logan) are adaptations of [joel / ebmtranceboy’s altamax Csound project](https://ide.csound.com/editor/pXPRc5Y1vALtxqgszdhI).

<!-- pagebreak -->

## Instrument graph

In **Instrument Design**, follow the five native Csound `oscil3` oscillators. Four shape the tone of the final oscillator. The sound gradually softens as their influence fades.

![Enough's editable FM graph](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/instrument_enough.jpg)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Ebm-Dw-Dark-Pwm-Pad) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm-Pad) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
