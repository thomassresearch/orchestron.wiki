<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual) › [Instrument Design](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) › [Orchestron Virtual Opcodes](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) › Sample Player Node

# Sample Player Node

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Waveguide-String) | [Next](https://github.com/thomassresearch/orchestron/wiki/Editor-Constructs)

Use the Orchestron virtual opcode `sample_player` in **oscillator** to play a recording for each MIDI key. The node has no input sockets. The incoming note selects the sample assigned to that exact key on the rack instance. Unassigned keys are silent.

## Wire a sampler

1. Add one `sample_player` node to the main graph of a MIDI instrument. Keep it outside If and Switch cases. Use it separately from `midi_legato`.
2. Connect **Left** and **Right** to the corresponding stereo outputs. To process each hit, put filters or gain controls between the node and the outputs.
3. Save the graph, add it to the rack and [assign samples in Perform](https://github.com/thomassresearch/orchestron/wiki/Sample-Player#assign-and-hear-a-sample).

The graph defines the signal path. Each rack instance keeps its own sample map, so two instances can play different recordings from the same key. A normal note release lets a one-shot finish.

For an instrument with both outputs wired, import the [supplied Sample Player](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Sample_Player.orch.instrument.json).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Waveguide-String) | [Next](https://github.com/thomassresearch/orchestron/wiki/Editor-Constructs)
