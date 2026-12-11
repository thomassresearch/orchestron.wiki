<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Bass](https://github.com/thomassresearch/orchestron/wiki/Bass) › Psy Rotor Bass

# Psy Rotor Bass

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Bass) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Sequencer-Bass) | [Next](https://github.com/thomassresearch/orchestron/wiki/Rubber-Core-Fm-Bass) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Place short bass notes between the kicks of a four-on-the-floor rhythm. Try MIDI 28–52 and keep the notes separate to hear each new attack.

## Play the instrument

[Download Psy Rotor Bass](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Psy_Rotor_Bass.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Set **Decay** short enough for the sweep to finish between steps. **Tone** sets the low point of the sweep. Add **Drive** for a stronger edge without losing the bass pulse.

| Control | Range | Default |
| --- | --- | --- |
| Decay (s) | 0.04 to 0.25 | 0.1 |
| Tone (Hz) | 100 to 1800 | 350 |
| Drive | 1 to 5 | 1.8 |

![Psy Rotor Bass controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/psy_rotor_bass_controls.png)

<!-- pagebreak -->

## Instrument graph

A saw starts at the same phase on every note. Mild saturation precedes the ladder filter, whose cutoff drops from the bright attack to the value set by Tone.

![Psy Rotor Bass signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/psy_rotor_bass_graph.png)

See the [filter nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#filter) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Bass) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Sequencer-Bass) | [Next](https://github.com/thomassresearch/orchestron/wiki/Rubber-Core-Fm-Bass) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
