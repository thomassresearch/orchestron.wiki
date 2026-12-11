<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › Bleep

# Bleep

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Astral-Laser-Zaps) | [Next](https://github.com/thomassresearch/orchestron/wiki/Chakra-Vowel-Talker) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use a single sustained note for a narrow electronic whistle that moves from side to side. Alternate held notes with short taps in the same register.

## Play the instrument

[Download Bleep](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Bleep.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Listen on headphones. For a slower movement, clone the patch and reduce the rate of the oscillator connected to the pan position. Keep the pitch oscillator unchanged.

## Instrument graph

The amplitude envelope shapes a Csound `vco2` oscillator. The resonant filter `resonx` picks out a narrow band. A separate low-frequency oscillator moves `pan2` between the two outputs.

![Bleep signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/bleep_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Astral-Laser-Zaps) | [Next](https://github.com/thomassresearch/orchestron/wiki/Chakra-Vowel-Talker) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
