<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › Orbit FM Bleeps

# Orbit FM Bleeps

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Mycelium-Stepped-Bubbles) | [Next](https://github.com/thomassresearch/orchestron/wiki/Psychdelic-Bleep) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play isolated high notes for chirps that travel across the stereo field. Leave a gap long enough to hear six fading echoes.

## Play the instrument

[Download Orbit FM Bleeps](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Orbit_FM_Bleeps.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Raise **Chirp** to exaggerate the upward pitch flick at the start. Set **Echo** in milliseconds for the spacing of the repeats. **Space** controls how much of the trail you hear.

| Control | Range | Default |
| --- | --- | --- |
| Chirp | 0 to 3 | 0.8 |
| Echo (ms) | 90 to 480 | 210 |
| Space | 0 to 1 | 0.65 |

![Orbit FM Bleeps controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/orbit_fm_bleeps_controls.png)

<!-- pagebreak -->

## Instrument graph

A short pitch movement bends the FM attack. The filtered voice goes through a moving panner and a series of quieter delay taps before the reverb tail.

![Orbit FM Bleeps signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/orbit_fm_bleeps_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Mycelium-Stepped-Bubbles) | [Next](https://github.com/thomassresearch/orchestron/wiki/Psychdelic-Bleep) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
