<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Keys and Pianos](https://github.com/thomassresearch/orchestron/wiki/Keys) › Piano Additive Synthesis

# Piano Additive Synthesis

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Piano-Prepiano) | [Next](https://github.com/thomassresearch/orchestron/wiki/Real-Dx7) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play the same phrase softly and firmly in the bass, middle and treble. Listen for the attack and ringing harmonics to change with both register and touch.

## Play the instrument

[Download Piano Additive Synthesis](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Piano_Additive_Synthesis.orch.instrument.zip) and import the complete ZIP, including its assets, in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Start with **Hammer hardness** and **Hammer strength** for the attack. **Hammer mass** and **Strike position** change its colour. Adjust **String decay** and **Damper release** separately by holding and releasing a chord. Use **String detune** for beating, **String stiffness** for the overtone spacing and **High-frequency loss** for a darker tail. Set **Output** last.

| Control | Range | Default |
| --- | --- | --- |
| Damper release (s) | 0.05 to 1.5 | 0.25 |
| String decay (s) | 0.5 to 8 | 4 |
| String detune (cents) | 0 to 10 | 4 |
| String stiffness | 0.25 to 2 | 1 |
| High-frequency loss | 0.0001 to 0.01 | 0.002 |
| Hammer mass | 0.5 to 2 | 1 |
| Hammer hardness (Hz) | 2000 to 6000 | 3500 |
| Strike position | 0.08 to 0.2 | 0.09 |
| Hammer strength | 10 to 40 | 30 |
| Output (dB) | -18 to 0 | -3 |

![Piano Additive Synthesis controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/piano_additive_synthesis_controls.png)

<!-- pagebreak -->

## Instrument graph

Csound’s [prepiano](https://github.com/thomassresearch/orchestron/wiki/Physical-Modeling) models the strings. Orchestron’s [If block](https://github.com/thomassresearch/orchestron/wiki/Control-Flow) selects harmonic profiles by register and velocity. Csound’s [adsyn](https://github.com/thomassresearch/orchestron/wiki/Oscillators-And-Resynthesis) adds those partials to the model. The ZIP supplies the analysis files.

![Piano Additive Synthesis signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/piano_additive_synthesis_graph.png)

To explore one register, open the graph in **Instrument Design**, choose **Fit** and zoom in on one branch. Follow its `adsyn` output back to the mix with the modelled strings.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Piano-Prepiano) | [Next](https://github.com/thomassresearch/orchestron/wiki/Real-Dx7) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
