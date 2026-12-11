<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Plucks, Bells and Stabs](https://github.com/thomassresearch/orchestron/wiki/Plucks) › FM Bell

# FM Bell

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Resonant-Pluck) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm-Metal) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play a high, widely spaced arpeggio. Let the bell notes overlap so you can hear the slight movement behind each strike.

## Play the instrument

[Download FM Bell](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/FM_bell.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Compare single notes with two-note intervals. In a clone, reduce the modulation of the delay for a steadier chime or shorten the envelope release to clear space between strikes.

## Instrument graph

Csound’s `fmbell` creates the strike and ringing body. A slow oscillator changes the short delay time in `vdelayxs`, giving the two channels their movement.

![FM Bell signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/fm_bell_graph.png)

See the [FM nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#fm) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Resonant-Pluck) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm-Metal) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
