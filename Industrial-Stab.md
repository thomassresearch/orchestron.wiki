<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Plucks, Bells and Stabs](https://github.com/thomassresearch/orchestron/wiki/Plucks) › EBM DW — Industrial Stab

# EBM DW — Industrial Stab

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Glass-Bell) | [Next](https://github.com/thomassresearch/orchestron/wiki/Resonant-Pluck) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this pitched metallic hit on an offbeat. Repeat one key for a percussion part or follow the bass notes to reinforce a riff.

## Play the instrument

[Download EBM DW — Industrial Stab](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/industrial_stab.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Turn **Noise** down to hear the pitch, then add it back for impact. **Clang** changes the FM strike and **Drive** roughens it. Short **Attack**, **Decay** and **Release** keep the hit compact. Add **Space** for a room tail.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.001 to 0.5 | 0.003 |
| Release (s) | 0.02 to 1.5 | 0.15 |
| Clang | 0.2 to 8 | 3 |
| Noise | 0 to 1 | 0.32 |
| Decay (s) | 0.04 to 1 | 0.25 |
| Drive | 1 to 8 | 3 |
| Space | 0 to 0.6 | 0.13 |

![EBM DW — Industrial Stab controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/industrial_stab_controls.png)

<!-- pagebreak -->

## Instrument graph

A brief noise burst meets a pitched FM strike. Filtering and distortion bind them together before short reflections and reverb reach the stereo output.

![EBM DW — Industrial Stab signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/industrial_stab_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Glass-Bell) | [Next](https://github.com/thomassresearch/orchestron/wiki/Resonant-Pluck) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
