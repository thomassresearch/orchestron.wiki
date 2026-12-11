<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Pads and Atmospheres](https://github.com/thomassresearch/orchestron/wiki/Pads) › Undertow Motion Pad

# Undertow Motion Pad

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Synth-Pad) | [Next](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this dark pad under a sustained melody. Hold a chord around MIDI 43–79 and listen for the pulse width and brightness moving together.

## Play the instrument

[Download Undertow Motion Pad](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Undertow_Motion_Pad.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

**Tone** sets the centre of the sweep. **Motion** sets cycles per second independently of song tempo. Try 0.25 Hz for one cycle in four seconds. Shorten **Release** if successive chords overlap too much.

| Control | Range | Default |
| --- | --- | --- |
| Tone (Hz) | 200 to 6000 | 1400 |
| Motion (Hz) | 0.02 to 1.5 | 0.13 |
| Release (s) | 0.2 to 6 | 2.5 |

![Undertow Motion Pad controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/undertow_motion_pad_controls.png)

<!-- pagebreak -->

## Instrument graph

A triangle and a pulse wave share the pitch. One slow sine wave changes both the pulse width and the ladder filter cutoff. The high-pass stage leaves room underneath for bass.

![Undertow Motion Pad signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/undertow_motion_pad_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Synth-Pad) | [Next](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
