<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Samplers and Templates](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) › Basic ADSR MIDI Instrument (Template)

# Basic ADSR MIDI Instrument (Template)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Sample-Player-Instrument) | [Next](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this template to start a MIDI instrument with a ready-made volume envelope. It has no sound source yet and stays out of the Perform rack until you finish it.

## Build a playable voice

[Download Basic ADSR MIDI Instrument (Template)](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Basic_ADSR_midi_instrument.orch.instrument.json) and import it in **Instrument Design → File → Import**. Save it as a template. Choose **New instrument** and select the saved template to start a separate draft.

Add a Csound `vco2` oscillator. Connect the pitch from `cpsmidi` to its frequency input. Multiply the `madsr` envelope by the velocity signal from `ampmidi` and use the result for amplitude. Connect the oscillator output to both sides of Stereo Output. Start at low volume and audition a note. Clear **Template?** in **Patch details** and save the finished instrument under a new name.

## Instrument graph

Follow the four constants into `madsr`. They set attack, decay, sustain and release. Lengthen the attack for a slow swell or shorten the release to stop the sound sooner after key-up. The open space between these nodes and the outputs is where your voice goes.

![Basic ADSR MIDI Instrument (Template) signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/basic_adsr_midi_instrument_graph.png)

See the [envelope nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#envelope) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Sample-Player-Instrument) | [Next](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
