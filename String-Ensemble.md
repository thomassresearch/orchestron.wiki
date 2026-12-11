<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Strings, Brass and Choirs](https://github.com/thomassresearch/orchestron/wiki/Ensembles) › EBM DW — String Ensemble

# EBM DW — String Ensemble

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Ensembles) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Choir-Drone) | [Next](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use sustained chords around MIDI 43–84 for a wide string section. Start with an octave and add the inner voices after you can hear the slow movement.

## Play the instrument

[Download EBM DW — String Ensemble](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/string_ensemble.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

**Detune** separates the three layers. Increase **Chorus** for wider movement. Lower **Tone** for a softer section and balance **Reverb** against **Release** so the harmony stays clear. Lengthen **Attack** for a slower entrance.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.001 to 4 | 0.6 |
| Release (s) | 0.02 to 8 | 2.5 |
| Tone (Hz) | 300 to 7000 | 3200 |
| Detune (cents) | 0 to 20 | 8 |
| Chorus | 0 to 1 | 0.55 |
| Reverb | 0 to 0.7 | 0.2 |

![EBM DW — String Ensemble controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/string_ensemble_controls.png)

<!-- pagebreak -->

## Instrument graph

Three oscillator layers pass through filtering and independently moving stereo delays. The chorus broadens the ensemble and dark reverb softens its tail.

![EBM DW — String Ensemble signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/string_ensemble_graph.png)

See the [delay nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#delay) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Ensembles) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Choir-Drone) | [Next](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
