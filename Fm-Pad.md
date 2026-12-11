<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Pads and Atmospheres](https://github.com/thomassresearch/orchestron/wiki/Pads) › FM PAD

# FM PAD

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Enough) | [Next](https://github.com/thomassresearch/orchestron/wiki/Granular-Synthesis) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Hold a low chord and move the modulation wheel slowly to change the brightness of the pad. Try this behind a sparse melody.

## Play the instrument

[Download FM PAD](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/FM_PAD.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Send **MIDI CC1** on the instrument’s channel. Start low and increase it gradually. Listen for the FM harmonics to become more pronounced as the wheel rises.

## Instrument graph

The wheel changes the modulation index of Csound’s `foscili`. An oscillator and noise add variation to the FM voice. A separate envelope shapes the low-pass filter before panning.

![FM PAD signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/fm_pad_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Enough) | [Next](https://github.com/thomassresearch/orchestron/wiki/Granular-Synthesis) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
