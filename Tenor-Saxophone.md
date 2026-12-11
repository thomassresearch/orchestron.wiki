<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Guitars and Wind Instruments](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) › Tenor Saxophone — Expressive Legato

# Tenor Saxophone — Expressive Legato

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Lake-Bamboo-Flute) | [Next](https://github.com/thomassresearch/orchestron/wiki/Ensembles) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Import and save this instrument in Instrument Design, then add it to the rack. Play overlapping notes to sustain one breath. Compare the same phrase on the [legato guitar](https://github.com/thomassresearch/orchestron/wiki/Legato-Instruments).

[Tenor Saxophone — Expressive Legato](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Tenor_Saxophone_Expressive_Legato.orch.instrument.json)
uses one continuous STK reed model with velocity-sensitive breath, reed response,
filtering and loudness. Play concert A♭2–E5 (MIDI 44–76); there is no automatic
tenor transposition. Route **Stereo Output → Master** in Perform.

The reed sound has extra body around 850 Hz and presence around 2,400 Hz. Try playing the same phrase softly and then with stronger attacks to hear how the upper harmonics change.

Velocities 1–95 cover normal playing, 96–114 progressively add growl, and 115–127
blend in a sustained overblown octave squeal. Hard connected notes can provoke
the squeal; softer notes and held-note fallback restore their own velocity.
Gaps restart a 10–35 ms tongue contour followed by 80 ms settling; release is
100 ms. Tone, Growl, Squeal and Vibrato are 0–1 performance controls, with defaults
0.5, 0.35, 0.65 and 0.2. Zero Growl/Squeal disables its added effect. Knob changes
apply at the next phrase, while note velocity remains live throughout legato.

Wide leaps can change the tone of the reed. The [Csound STK plugin](https://github.com/thomassresearch/orchestron/wiki/Stk-Instruments) and its
rawwave data are required and included in Orchestron's Docker image. The [example guide](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/tenor_saxophone/README.md) includes import instructions, control translations and WAV previews.

![Expressive tenor saxophone tone, growl, squeal and vibrato controls](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/tenor_saxophone_expressive_legato_controls.png)

<!-- pagebreak -->

## Instrument graph

Follow the breath and pitch paths into the reed model. The filters shape its tone, while a second pitch path adds the overblown octave at high velocities.

![Tenor saxophone reed model, expression and octave paths](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/tenor_saxophone_expressive_legato_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Lake-Bamboo-Flute) | [Next](https://github.com/thomassresearch/orchestron/wiki/Ensembles) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
