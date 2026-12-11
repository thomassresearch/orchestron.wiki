<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Samplers and Templates](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) › Sample Player

# Sample Player

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Next](https://github.com/thomassresearch/orchestron/wiki/Basic-Adsr-Midi-Instrument) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use your own recordings to build a playable keyboard or drum kit. Import the [Sample Player instrument](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Sample_Player.orch.instrument.json) in Instrument Design and save it. Add it to the rack, route its stereo output to Master and [assign samples in Perform](https://github.com/thomassresearch/orchestron/wiki/Sample-Player). Each rack instance has its own note map.

Open **Samples** and assign a recording to a key. Play that key, then try an unassigned one to hear the difference.

![Sample Player note assignments and preview controls](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/perform-workspace-mix-samples.png)

The [Sample Player virtual opcode](https://github.com/thomassresearch/orchestron/wiki/Sample-Player-Node) sends both channels of the selected recording straight to Stereo Output.

![Sample Player node wired to the left and right outputs](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/sample_player_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Samplers-Templates) | [Next](https://github.com/thomassresearch/orchestron/wiki/Basic-Adsr-Midi-Instrument) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
