<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual) › [Instrument Design](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) › [Orchestron Virtual Opcodes](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) › Swept Gate

# Swept Gate

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Granular-Processing) | [Next](https://github.com/thomassresearch/orchestron/wiki/Waveguide-String)

The Orchestron virtual opcode `swept_gate` in **modulation** produces two audio-rate signals, **Gate** and **Pan**. Supply the sound to be gated separately. To hear the rhythm, multiply that sound by **Gate** with `a_mul`. For stereo, use a separate multiplier for each channel and the same gate for both.

## Start and stop a sweep

Set **Start frequency**, **End frequency**, **Sweep time** and **Threshold** before starting the graph. For a steady pulse, set both frequencies to the same value. For an accelerating pulse, choose a higher end frequency.

Switch **Command** on to reset the triangle wave and start the sweep. It holds the end frequency until you switch it off. The frequency then returns to the start and the gate closes. Equal frequencies let the gate stop immediately.

## Use the pan signal

During the sweep and return, **Pan** follows the triangle wave. Each zero-to-positive transition on **Manual gate** also selects a random pan position. Connect **Pan** to your stereo processing if you want movement as well as changes in volume.

The [Trance Gate effect](https://github.com/thomassresearch/orchestron/wiki/Trance-Gate) adds MIDI controls and stereo audio paths around this node.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Granular-Processing) | [Next](https://github.com/thomassresearch/orchestron/wiki/Waveguide-String)
