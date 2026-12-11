<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Keys and Pianos](https://github.com/thomassresearch/orchestron/wiki/Keys) › Jazz Trio — Mellow Grand

# Jazz Trio — Mellow Grand

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Fm-Organ) | [Next](https://github.com/thomassresearch/orchestron/wiki/Piano-Prepiano) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this sampled grand for jazz chords in the middle register. Play the same voicing softly and firmly to hear the recorded attack change.

## Play the instrument

[Download Jazz Trio — Mellow Grand](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Jazz_Trio_Mellow_Grand.orch.instrument.zip) and import the complete ZIP, including its assets, in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Leave room for a bass player by omitting low roots. Try a dry passage first, then add a little [Reverb Effect](https://github.com/thomassresearch/orchestron/wiki/Reverb-Effect) on a send if the piano feels too close.

## Instrument graph

Csound’s `sfload` opens the included GeneralUser GS SoundFont by S. Christian Collins. `sfinstr3` selects the piano sound by note and velocity. A damped envelope and gentle low-pass filter soften the tail.

![Jazz Trio — Mellow Grand signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/jazz_trio_mellow_grand_graph.png)

See the [SoundFont nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#soundfont) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Fm-Organ) | [Next](https://github.com/thomassresearch/orchestron/wiki/Piano-Prepiano) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
