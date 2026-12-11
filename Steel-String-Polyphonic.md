<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Guitars and Wind Instruments](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) › Steel String Guitar — Polyphonic

# Steel String Guitar — Polyphonic

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Waveguide) | [Next](https://github.com/thomassresearch/orchestron/wiki/Lake-Bamboo-Flute) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this guitar for chords and hand-timed strums. Import the [polyphonic guitar](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Steel_String_Guitar_Polyphonic.orch.instrument.json) in Instrument Design, save it and add it in Perform. Route its stereo output to Master. Each note starts its own Csound `wgpluck2` string. Compare a chord with a [single sliding phrase](https://github.com/thomassresearch/orchestron/wiki/Legato-Instruments).

Play a chord and shorten **Release** to hear how the notes die away when you lift your fingers. Each key starts its own string, so this version has no Slide control.

![Polyphonic guitar pluck, brightness, resonance, sustain and release controls](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/steel_string_guitar_polyphonic_controls.png)

<!-- pagebreak -->

Follow each pluck through the string model and body resonances to the stereo output.

![Polyphonic guitar with a separate pluck for each note](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/steel_string_guitar_polyphonic_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Waveguide) | [Next](https://github.com/thomassresearch/orchestron/wiki/Lake-Bamboo-Flute) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
