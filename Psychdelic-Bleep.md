<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › Psychedelic Bleep

# Psychedelic Bleep

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Orbit-Fm-Bleeps) | [Next](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this unpredictable bleep for small fills between longer phrases. Repeat a single key to hear the filter and stereo position change independently of the tune.

## Play the instrument

[Download Psychedelic Bleep](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Psychdelic_Bleep.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**. Look for **Psychdelic Bleep** in the rack.

For less abrupt changes, lengthen the smoothing time in a copy of the graph. Compare the result with [Bleep](https://github.com/thomassresearch/orchestron/wiki/Bleep), which pans with a regular oscillation.

## Instrument graph

Csound’s `randomh` holds each new value briefly. One path passes through `portk` before moving the resonant filter. Another changes the stereo pan. The pitched source is a `vco2` oscillator.

![Psychedelic Bleep signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/psychdelic_bleep_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Orbit-Fm-Bleeps) | [Next](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
