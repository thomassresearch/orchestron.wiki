<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Pads and Atmospheres](https://github.com/thomassresearch/orchestron/wiki/Pads) › PAD with VCOs and LFOs

# PAD with VCOs and LFOs

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Logan) | [Next](https://github.com/thomassresearch/orchestron/wiki/Synth-Pad) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Hold a chord and listen to the left and right sides change at different speeds. Use open intervals when a dense chord makes the motion hard to hear.

## Play the instrument

[Download PAD with VCOs and LFOs](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/PAD_with_VCOs_and_LFOs.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

For slower movement, lower one of the LFO rates in a copy. Change one side first and listen in stereo before matching the other channel.

## Instrument graph

Two Csound `vco2` voices have moving pulse widths. Each passes through a variable comb filter and a low-pass filter. Separate slow oscillators move cutoff and resonance on each side.

![PAD with VCOs and LFOs signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/pad_with_vcos_and_lfos_graph.png)

See the [delay nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#delay) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Logan) | [Next](https://github.com/thomassresearch/orchestron/wiki/Synth-Pad) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
