<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › Event Horizon Riser

# Event Horizon Riser

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Noise-Metal-Fx) | [Next](https://github.com/thomassresearch/orchestron/wiki/Mycelium-Stepped-Bubbles) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Hold a low or middle note across a build-up. Release it just before the next downbeat to leave a cloud of echoes behind the new section.

## Play the instrument

[Download Event Horizon Riser](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Event_Horizon_Riser.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Set **Rise** to the length of the build in seconds. For four beats at 120 BPM, try 2 seconds. Increase **Tension** for a stronger build and lower **Space** when the tail masks the next phrase.

| Control | Range | Default |
| --- | --- | --- |
| Rise (s) | 0.3 to 6 | 2.4 |
| Tension | 0 to 1 | 0.6 |
| Space | 0 to 1 | 0.72 |

![Event Horizon Riser controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/event_horizon_riser_controls.png)

<!-- pagebreak -->

## Instrument graph

A rising envelope changes the FM tone against a layer of noise. Filters limit the extremes. Delay taps and reverb continue as the direct voice falls away.

![Event Horizon Riser signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/event_horizon_riser_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Noise-Metal-Fx) | [Next](https://github.com/thomassresearch/orchestron/wiki/Mycelium-Stepped-Bubbles) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
