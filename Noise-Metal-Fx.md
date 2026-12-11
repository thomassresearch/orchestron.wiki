<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Sound Effects and Transitions](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) › EBM DW — Noise Metal FX

# EBM DW — Noise Metal FX

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Chakra-Vowel-Talker) | [Next](https://github.com/thomassresearch/orchestron/wiki/Event-Horizon-Riser) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Hold a low key for a mechanical sweep under a transition. Move to another key to change the pitched metal layer against the noise.

## Play the instrument

[Download EBM DW — Noise Metal FX](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/noise_metal_fx.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Change **Metal Blend** to separate the pitched and noisy layers. **Color** centres the filter sweep. Set **Sweep Depth** for its extent and **Motion Rate** for its speed. Use **Attack**, **Release** and **Space** to fade the texture around the next section.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.001 to 4 | 0.8 |
| Release (s) | 0.02 to 8 | 3 |
| Metal Blend | 0 to 1 | 0.4 |
| Color (Hz) | 200 to 7000 | 1700 |
| Sweep Depth | 0 to 1 | 0.6 |
| Motion Rate (Hz) | 0.02 to 2 | 0.15 |
| Space | 0 to 0.75 | 0.4 |

![EBM DW — Noise Metal FX controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/noise_metal_fx_controls.png)

<!-- pagebreak -->

## Instrument graph

Noise and an FM oscillator feed a slowly moving ladder filter. A high-pass stage clears the low end. Filtered echoes and reverb spread the texture across stereo.

![EBM DW — Noise Metal FX signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/noise_metal_fx_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Sound-Fx) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Chakra-Vowel-Talker) | [Next](https://github.com/thomassresearch/orchestron/wiki/Event-Horizon-Riser) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
