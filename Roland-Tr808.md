<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Drums and Percussion](https://github.com/thomassresearch/orchestron/wiki/Drums) › Roland TR808

# Roland TR808

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Distorted-Bd) | [Next](https://github.com/thomassresearch/orchestron/wiki/World-Drumkit) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Build a drum groove with the included TR-808 SoundFont. Start with the General MIDI kick on 36, snare on 38 and closed hi-hat on 42. Try 46 for the open hat.

## Play the instrument

[Download Roland TR808](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Roland_TR808.orch.instrument.zip) and import the complete ZIP, including its assets, in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Enter the hits on separate drum rows. Alternate quieter and louder hi-hat steps. If you hear one drum repeatedly, check the row’s MIDI note as well as the rack channel.

## Instrument graph

Csound’s `sfload` opens the bundled drum bank. The MIDI note selects the drum in `sfinstr3` and velocity shapes the hit. The two SoundFont channels go to the stereo output.

![Roland TR808 signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/roland_tr808_graph.png)

See the [SoundFont nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#soundfont) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Distorted-Bd) | [Next](https://github.com/thomassresearch/orchestron/wiki/World-Drumkit) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
