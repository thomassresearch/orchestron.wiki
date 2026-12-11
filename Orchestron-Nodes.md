<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual) › [Instrument Design](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) › Orchestron Virtual Opcodes

# Orchestron Virtual Opcodes

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Stk-Instruments) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm6-Voice)

An **Orchestron virtual opcode** is a node provided by Orchestron. It can combine several operations behind one set of ports. Find it by its catalog name, add it to the graph and connect it like any other node.

For example, `fm_dx7` generates mono audio. The [Real DX7 instrument](https://github.com/thomassresearch/orchestron/wiki/Real-Dx7) combines this node with MIDI inputs, a voice limit and a stereo output. To play that sound straight away, import the instrument.

## Choose a virtual opcode

Use the FM editors to design voices, `midi_legato` to connect notes in a phrase or `perf_controller` to expose a rack control. The remaining guides cover stereo processing, gate and pan signals, physical strings and one-shot samples.

<!-- manual-contents:start -->
- [FM6 Voice](https://github.com/thomassresearch/orchestron/wiki/Fm6-Voice)
- [DX7 Voice Editor](https://github.com/thomassresearch/orchestron/wiki/Dx7-Voice)
- [Monophonic Legato](https://github.com/thomassresearch/orchestron/wiki/Midi-Legato)
- [Performance Controller](https://github.com/thomassresearch/orchestron/wiki/Performance-Controls)
- [Granular Processing](https://github.com/thomassresearch/orchestron/wiki/Granular-Processing)
- [Swept Gate](https://github.com/thomassresearch/orchestron/wiki/Swept-Gate)
- [Waveguide String and Instance Noise](https://github.com/thomassresearch/orchestron/wiki/Waveguide-String)
- [Sample Player Node](https://github.com/thomassresearch/orchestron/wiki/Sample-Player-Node)
<!-- manual-contents:end -->

## Which FM editor should I use?

| Feature | [FM6 Voice](https://github.com/thomassresearch/orchestron/wiki/Fm6-Voice) | [DX7 Voice](https://github.com/thomassresearch/orchestron/wiki/Dx7-Voice) |
| --- | --- | --- |
| Catalog name | `fm6_voice` | `fm_dx7` |
| Example instrument | [Almost DX7](https://github.com/thomassresearch/orchestron/wiki/Almost-Dx7) | [Real DX7](https://github.com/thomassresearch/orchestron/wiki/Real-Dx7) |
| Operators | 6 | 6 |
| Algorithms | 8 | 32 |
| Operator envelopes | Attack, decay, sustain and release | Four rates and four levels |
| Yamaha DX7 SysEx import | No | Yes |

Choose **FM6** to explore how one operator shapes another with familiar ADSR controls. Choose **DX7** to edit a Yamaha program or work with the full set of 32 algorithms. Both editors include 32 starter sounds.

The catalog also includes shortcuts for constants, arithmetic and MIDI input. For function tables and conditional branches, see [Editor Constructs](https://github.com/thomassresearch/orchestron/wiki/Editor-Constructs).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Stk-Instruments) | [Next](https://github.com/thomassresearch/orchestron/wiki/Fm6-Voice)
