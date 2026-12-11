<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Plucks, Bells and Stabs](https://github.com/thomassresearch/orchestron/wiki/Plucks) › Alloy Sequence Voice

# Alloy Sequence Voice

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Next](https://github.com/thomassresearch/orchestron/wiki/Glass-Bell) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this short metallic voice for a repeating line above a bass part. Try MIDI notes 48–84 and leave a gap after every fourth step.

## Play the instrument

[Download Alloy Sequence Voice](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Alloy_Sequence_Voice.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Compare **Ratio** at 2 and 2.414. The second setting makes the overtones less closely related to the note. Increase **Clang** for a harder strike and shorten **Decay** until each step clears the next.

| Control | Range | Default |
| --- | --- | --- |
| Clang | 0.2 to 8 | 3 |
| Ratio | 1 to 4 | 2.414 |
| Decay (s) | 0.03 to 0.7 | 0.14 |

![Alloy Sequence Voice controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/alloy_sequence_voice_controls.png)

<!-- pagebreak -->

## Instrument graph

The Csound FM oscillator `foscili` takes its pitch from the key. The envelope pulls the metallic edge back after the attack. A high-pass filter leaves space for the bass before the sound spreads to stereo.

![Alloy Sequence Voice signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/alloy_sequence_voice_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Plucks) | [Next](https://github.com/thomassresearch/orchestron/wiki/Glass-Bell) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
