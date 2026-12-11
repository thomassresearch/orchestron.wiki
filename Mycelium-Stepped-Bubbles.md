<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › Mycelium Stepped Bubbles

# Mycelium Stepped Bubbles

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Event-Horizon-Riser) | [Next](https://github.com/thomassresearch/orchestron/wiki/Orbit-Fm-Bleeps) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Hold one note to create a bubbling sequence of pitch and tone changes. Use a second, higher note to layer a different colour over the pattern.

## Play the instrument

[Download Mycelium Stepped Bubbles](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Mycelium_Stepped_Bubbles.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Set **Steps** for the speed in cycles per second. Turn **Mutation** down for a more restrained pattern, then increase it to hear the jumps. Lower **Space** to make individual steps clearer.

| Control | Range | Default |
| --- | --- | --- |
| Steps (Hz) | 2 to 24 | 7 |
| Mutation | 0 to 1 | 0.55 |
| Space | 0 to 1 | 0.5 |

![Mycelium Stepped Bubbles controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/mycelium_stepped_bubbles_controls.png)

<!-- pagebreak -->

## Instrument graph

Two free-running slow oscillators create a repeating stepped pattern. They move pitch and filter cutoff around an FM source. The stereo echoes and reverb soften the edges of each step.

![Mycelium Stepped Bubbles signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/mycelium_stepped_bubbles_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Event-Horizon-Riser) | [Next](https://github.com/thomassresearch/orchestron/wiki/Orbit-Fm-Bleeps) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
