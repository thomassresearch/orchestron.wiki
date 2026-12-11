<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Bass](https://github.com/thomassresearch/orchestron/wiki/Bass) › Synth Bass

# Synth Bass

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Bass) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Rubber-Core-Fm-Bass) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tb303) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use a repeated bass note to hear the bright attack return on every step. Follow it with a held note to hear the darker body underneath.

## Play the instrument

[Download Synth Bass](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Synth_Bass.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

**Tone** scales the overall brightness. **Decay** changes how quickly the filter closes. Raise **Drive** for more harmonics, then check the bass against the kick at the same listening level.

| Control | Range | Default |
| --- | --- | --- |
| Tone | 0.5 to 2 | 1 |
| Decay (s) | 0.04 to 0.3 | 0.18 |
| Drive | 1 to 3 | 1.2 |

![Synth Bass controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/synth_bass_controls.png)

<!-- pagebreak -->

## Instrument graph

A saw oscillator feeds an envelope-controlled ladder filter. The cutoff drops after each attack. A compensated distortion stage thickens the filtered voice before panning.

![Synth Bass signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/synth_bass_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Bass) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Rubber-Core-Fm-Bass) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tb303) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
