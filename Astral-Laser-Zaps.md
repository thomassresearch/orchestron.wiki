<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › Astral Laser Zaps

# Astral Laser Zaps

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Next](https://github.com/thomassresearch/orchestron/wiki/Bleep) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play one short note in the middle register and wait for the falling pitch and tight cluster of repeats. Try alternating low and high notes for a call and response.

## Play the instrument

[Download Astral Laser Zaps](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Astral_Laser_Zaps.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

**Sweep** multiplies the starting pitch. Reduce it for a small bend or raise it for a sharper dive. **Decay** sets the length of the zap. Turn down **Space** to hear where the original note ends.

| Control | Range | Default |
| --- | --- | --- |
| Sweep | 1 to 24 | 8 |
| Decay (s) | 0.04 to 0.45 | 0.12 |
| Space | 0 to 1 | 0.65 |

![Astral Laser Zaps controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/astral_laser_zaps_controls.png)

<!-- pagebreak -->

## Instrument graph

An exponential curve pulls the pitch of Csound’s `foscili` down. Filters shape the bright attack, then closely spaced delay taps and reverb carry the sound past the key release.

![Astral Laser Zaps signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/astral_laser_zaps_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Next](https://github.com/thomassresearch/orchestron/wiki/Bleep) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
