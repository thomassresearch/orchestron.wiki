<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Strings, Brass and Choirs](https://github.com/thomassresearch/orchestron/wiki/Ensembles) › EBM DW — Choir Drone

# EBM DW — Choir Drone

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Ensembles) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Analog-Brass) | [Next](https://github.com/thomassresearch/orchestron/wiki/String-Ensemble) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Hold an open fifth in the middle register for a choir-like drone. Fade the notes in slowly and listen for the changing vowel above the breath sound.

## Play the instrument

[Download EBM DW — Choir Drone](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/choir_drone.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Move **Vowel** from Oo towards Ah for a more open sound. Add **Breath** for air and **Motion** for shifting formants. Use **Tone** to soften the highs. Set **Attack**, **Release** and **Reverb** to blend adjacent chords.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.001 to 4 | 1.2 |
| Release (s) | 0.02 to 8 | 4 |
| Vowel (Oo–Ah) | 0 to 1 | 0.6 |
| Breath | 0 to 1 | 0.16 |
| Motion | 0 to 1 | 0.3 |
| Tone (Hz) | 700 to 8000 | 4300 |
| Reverb | 0 to 0.7 | 0.32 |

![EBM DW — Choir Drone controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/choir_drone_controls.png)

<!-- pagebreak -->

## Instrument graph

Three moving band-pass filters pick out vowel resonances from detuned pulses and noise. The filtered layers pass through stereo delays and reverb to create the sense of several voices.

![EBM DW — Choir Drone signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/choir_drone_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Ensembles) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Analog-Brass) | [Next](https://github.com/thomassresearch/orchestron/wiki/String-Ensemble) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
