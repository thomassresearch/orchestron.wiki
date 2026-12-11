<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Guitars and Wind Instruments](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) › Steel String Guitar — Independent Plucks

# Steel String Guitar — Independent Plucks

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/E-Guitar-Warm-Electric) | [Next](https://github.com/thomassresearch/orchestron/wiki/Legato-Instruments) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

For a duet, import [Steel String Guitar — Independent Plucks](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Steel_String_Guitar_Independent_Plucks.orch.instrument.json) or the complete [Sunlit Strings performance](https://github.com/thomassresearch/orchestron/blob/main/examples/performances/Sunlit_Strings_Independent_Plucks.orch.json). Each rack assignment generates its own pick noise and a new string seed on every note. The same notes played from an engine restart reproduce the same attacks. With **Parallel playback** enabled, the two guitars can use separate workers while sharing the reverb.

Save the instrument in Instrument Design, then add two instances in Perform and route their outputs to Master. Compare the [Physical Model controls](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Waveguide#playing-controls) on the same phrase.

Play the same note several times and raise **Natural variation** to compare the attacks. The controls match the Physical Model, so you can start with the same settings on both guitars.

![Independent Plucks controls including Natural variation](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/steel_string_guitar_independent_plucks_controls.png)

<!-- pagebreak -->

In this version, follow the noise and note seed from [Instance Noise](https://github.com/thomassresearch/orchestron/wiki/Waveguide-String#vary-repeated-plucks) to the pluck and string model. The body resonances then shape the stereo output.

![Independent Plucks graph showing the noise source and string model](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/steel_string_guitar_independent_plucks_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/E-Guitar-Warm-Electric) | [Next](https://github.com/thomassresearch/orchestron/wiki/Legato-Instruments) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
