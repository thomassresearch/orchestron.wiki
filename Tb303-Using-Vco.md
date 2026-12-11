<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Bass](https://github.com/thomassresearch/orchestron/wiki/Bass) › TB303 Using VCO

# TB303 Using VCO

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Bass) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Tb303-Style-Bass) | [Next](https://github.com/thomassresearch/orchestron/wiki/The-Real-Tb303) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this version for a bass line with two MIDI controller lanes. Start with a simple monophonic pattern so the effect of each lane is easy to hear.

## Play the instrument

[Download TB303 Using VCO](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/TB303_using_VCO.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

On the instrument’s channel, sweep **CC10** from low to high to open the cutoff. Raise **CC11** gradually for stronger resonance. Near the top the filter can whistle, so start at a low listening level.

## Instrument graph

The Csound `vco2` oscillator feeds a `moogladder2` filter. The two controller inputs change cutoff and resonance alongside the note envelope. Distortion adds bite after the filter.

![TB303 Using VCO signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/tb303_using_vco_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Bass) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Tb303-Style-Bass) | [Next](https://github.com/thomassresearch/orchestron/wiki/The-Real-Tb303) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
