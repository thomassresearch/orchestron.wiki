<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Plucks, Bells and Stabs](https://github.com/thomassresearch/orchestron/wiki/Plucks) › Prism FM Pluck

# Prism FM Pluck

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Furnace-Techno-Stab) | [Next](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play a broken chord around MIDI 48–84 for a glassy pluck with a clear pitch. Leave the final note held to hear its bright edge fade.

## Play the instrument

[Download Prism FM Pluck](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Prism_FM_Pluck.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Raise **Color** for a stronger strike. Hold a key to judge **Decay**, then tap and release it to judge **Release**. Shortening the latter leaves more room between quick notes.

| Control | Range | Default |
| --- | --- | --- |
| Color | 0.15 to 5 | 1.2 |
| Decay (s) | 0.08 to 1.8 | 0.35 |
| Release (s) | 0.03 to 1.2 | 0.15 |

![Prism FM Pluck controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/prism_fm_pluck_controls.png)

<!-- pagebreak -->

## Instrument graph

A Csound `foscili` oscillator uses a 1:3 frequency relationship. The FM brightness falls after the attack. High- and low-pass filters shape the tone before it reaches the stereo output.

![Prism FM Pluck signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/prism_fm_pluck_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Furnace-Techno-Stab) | [Next](https://github.com/thomassresearch/orchestron/wiki/Drums) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
