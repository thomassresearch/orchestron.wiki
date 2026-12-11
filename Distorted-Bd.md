<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Drums and Percussion](https://github.com/thomassresearch/orchestron/wiki/Drums) › Distorted BD

# Distorted BD

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Bass-Drum) | [Next](https://github.com/thomassresearch/orchestron/wiki/Roland-Tr808) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Choose this kick when you want a pitched drop and a rougher attack than [Bass Drum](https://github.com/thomassresearch/orchestron/wiki/Bass-Drum). Leave a little space after the hit so the downward sweep is audible.

## Play the instrument

[Download Distorted BD](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Distorted_BD.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Start with a low strip level. In a clone, shorten the pitch fall for a tighter click or reduce the noise before the shaping stage for a clearer drum tone.

## Instrument graph

Separate exponential curves lower the oscillator’s pitch, tone level and noise level. The oscillator and noise meet at Csound’s `tanh` waveshaper before the stereo pan.

![Distorted BD signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/distorted_bd_graph.png)

See the [distortion nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#distortion) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Bass-Drum) | [Next](https://github.com/thomassresearch/orchestron/wiki/Roland-Tr808) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
