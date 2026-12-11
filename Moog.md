<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Leads and Solo Synths](https://github.com/thomassresearch/orchestron/wiki/Leads) › Moog

# Moog

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Minimoog-Monophonic) | [Next](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this single-oscillator instrument to hear how a ladder filter shapes a held note. Try a low riff and then play it one octave higher.

## Play the instrument

[Download Moog](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Moog.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Move the modulation wheel on **CC1** while playing. Listen for changes in the filter sweep and resonance. In the graph, trace the separate slow movement of the stereo pan.

## Instrument graph

A Csound `vco` oscillator feeds `moogladder`. An envelope, slow oscillators and the wheel change the filter response. The panner moves the result across stereo.

![Moog signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/moog_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Minimoog-Monophonic) | [Next](https://github.com/thomassresearch/orchestron/wiki/Pads) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
