<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Keys and Pianos](https://github.com/thomassresearch/orchestron/wiki/Keys) › FM Organ

# FM Organ

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Almost-Dx7) | [Next](https://github.com/thomassresearch/orchestron/wiki/Jazz-Trio-Mellow-Grand) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use sustained chords for an organ part. Hold a chord long enough to hear the stereo movement, then compare it with clipped offbeats.

## Play the instrument

[Download FM Organ](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/FM_Organ.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

For a steadier position, reduce the depth of the low-frequency oscillator feeding the panner. For a slower sweep, lower its frequency. Audition the same voicing after each change.

## Instrument graph

The Csound `fmb3` organ model receives the key pitch and shaped amplitude. The slow oscillator controls the position of the organ across the stereo field.

![FM Organ signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/fm_organ_graph.png)

See the [FM nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#fm) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Almost-Dx7) | [Next](https://github.com/thomassresearch/orchestron/wiki/Jazz-Trio-Mellow-Grand) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
