<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Plucks, Bells and Stabs](https://github.com/thomassresearch/orchestron/wiki/Plucks) › EBM DW — Resonant Pluck

# EBM DW — Resonant Pluck

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Industrial-Stab) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm-Bell) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play a broken chord around MIDI 43–84 for a short, nasal pluck. Leave a rest at the end to hear the echoes decay.

## Play the instrument

[Download EBM DW — Resonant Pluck](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/resonant_pluck.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Begin with **Echo** low. Set **Tone** for the body and **Resonance** for the bite. **Filter Envelope** sets how far the filter opens and **Decay** how quickly it closes. Keep **Attack** brief and use **Release** to separate notes.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.001 to 0.5 | 0.003 |
| Release (s) | 0.02 to 1.5 | 0.15 |
| Tone (Hz) | 200 to 5000 | 850 |
| Resonance | 0 to 0.82 | 0.48 |
| Filter Envelope (Hz) | 0 to 8000 | 3600 |
| Decay (s) | 0.04 to 1.5 | 0.25 |
| Echo | 0 to 0.7 | 0.2 |

![EBM DW — Resonant Pluck controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/resonant_pluck_controls.png)

<!-- pagebreak -->

## Instrument graph

A pair of oscillator signals feeds a resonant ladder filter. Its envelope moves independently of the volume shape. A series of filtered delays repeats the pluck at falling levels.

![EBM DW — Resonant Pluck signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/resonant_pluck_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Industrial-Stab) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm-Bell) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
