<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Pads and Atmospheres](https://github.com/thomassresearch/orchestron/wiki/Pads) › Synth Pad

# Synth Pad

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Pad-With-Vcos-And-Lfos) | [Next](https://github.com/thomassresearch/orchestron/wiki/Undertow-Motion-Pad) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play slow, widely spaced chords for a soft pad with its own stereo ambience. Leave gaps between changes until you can hear how long the previous chord lingers.

## Play the instrument

[Download Synth Pad](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Synth_Pad.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Adjust touch and note length first. To make a drier arrangement, clone the patch and reduce the reverb time on both output paths. To change the harmonic colour, explore the [GEN table editor](https://github.com/thomassresearch/orchestron/wiki/Gen-Table-Editor).

## Instrument graph

A PADsynth table supplies the oscillator waveform. Csound’s `poscil3` plays it at the incoming pitch. Velocity and the envelope shape the level before separate reverb paths feed the stereo outputs.

![Synth Pad signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/synth_pad_graph.png)

See the [function tables nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#tables) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Pad-With-Vcos-And-Lfos) | [Next](https://github.com/thomassresearch/orchestron/wiki/Undertow-Motion-Pad) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
