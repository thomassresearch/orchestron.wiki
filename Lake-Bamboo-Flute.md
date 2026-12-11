<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Guitars and Wind Instruments](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) › Lake Bamboo Flute

# Lake Bamboo Flute

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Polyphonic) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tenor-Saxophone) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play a connected melody around E3–E5. Soft attacks settle on the written pitch. A firmer attack can briefly jump up an octave, and a hard blow can sustain the upper register.

## Play the instrument

[Download Lake Bamboo Flute](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Lake_Bamboo_Flute.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Try two overlapping notes and then repeat them with a gap. The gap starts a fresh breath. Set **Attack** and **Release** for the phrase, **Breath** for air, **Tone** for brightness and **Vibrato** for pitch movement.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.015 to 0.18 | 0.075 |
| Release (s) | 0.08 to 1.2 | 0.22 |
| Breath | 0 to 1 | 0.55 |
| Tone (Hz) | 1000 to 7500 | 4800 |
| Vibrato (cents) | 0 to 15 | 9 |

![Lake Bamboo Flute controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/lake_bamboo_flute_controls.png)

<!-- pagebreak -->

## Instrument graph

Orchestron’s [MIDI Legato virtual opcode](https://github.com/thomassresearch/orchestron/wiki/Midi-Legato) keeps one breath moving across connected notes. Filtered air noise starts first. Oscillators build the lower and upper resonances as pressure changes.

![Lake Bamboo Flute signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/lake_bamboo_flute_graph.png)

See the [oscillator nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Polyphonic) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tenor-Saxophone) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
