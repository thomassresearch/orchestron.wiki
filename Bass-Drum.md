<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Drums and Percussion](https://github.com/thomassresearch/orchestron/wiki/Drums) › Bass Drum

# Bass Drum

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Analog-Drumkit) | [Next](https://github.com/thomassresearch/orchestron/wiki/Distorted-Bd) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this rounded, noise-based kick to anchor a drum pattern. Repeat one key on the beat, then add a quieter pickup before the downbeat.

## Play the instrument

[Download Bass Drum](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Bass_Drum.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Compare two copies with different filter sweeps. In **Instrument Design**, shorten the decay feeding the filter for a tighter thump. Check the result with your bass line playing.

## Instrument graph

The source is noise. An envelope moves the cutoff of the Csound `moogladder2` filter, making a pitched thump emerge from the noise. Follow the drive and pan stages to the stereo pair.

![Bass Drum signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/bass_drum_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Analog-Drumkit) | [Next](https://github.com/thomassresearch/orchestron/wiki/Distorted-Bd) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
