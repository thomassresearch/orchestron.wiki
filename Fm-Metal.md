<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Plucks, Bells and Stabs](https://github.com/thomassresearch/orchestron/wiki/Plucks) › FM Metal

# FM Metal

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Fm-Bell) | [Next](https://github.com/thomassresearch/orchestron/wiki/Furnace-Techno-Stab) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this metallic FM sound for a pitched percussion line. Compare a repeated low note with a high answer and leave room for the ring.

## Play the instrument

[Download FM Metal](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/FM_Metal.orch.instrument.zip) and import the complete ZIP, including its assets, in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Try a short chord, then a broken chord. To separate fast notes more clearly, shorten the amplitude release in a copy of the graph. Keep the bundled audio asset with the instrument during import.

## Instrument graph

Csound’s `fmmetal` uses waveform tables to form the metallic spectrum. MIDI pitch sets the note, the envelope controls its level and `pan2` feeds the two outputs.

![FM Metal signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/fm_metal_graph.png)

See the [FM nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#fm) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Fm-Bell) | [Next](https://github.com/thomassresearch/orchestron/wiki/Furnace-Techno-Stab) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
