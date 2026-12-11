<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Guitars and Wind Instruments](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) › Steel String Guitar — Legato

# Steel String Guitar — Legato

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Independent-Plucks) | [Next](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Waveguide) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Compare how a plucked string and the [tenor saxophone](https://github.com/thomassresearch/orchestron/wiki/Tenor-Saxophone) respond to the same legato phrase. Import and save one of these instruments, then add it to the rack in Perform. Play two overlapping notes and repeat them with a short gap. The legato instruments use [Monophonic Legato](https://github.com/thomassresearch/orchestron/wiki/Midi-Legato) to carry a phrase across overlapping notes.

Route the stereo output to Master.

## Steel-string guitar example

The supplied pair includes a [legato guitar](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Steel_String_Guitar_Legato.orch.instrument.json) and a [polyphonic guitar](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Polyphonic).
The legato patch rounds its pitch slide to equal-tempered semitones.
Connected notes preserve the decaying string without another pluck; the phrase's
initial velocity sets its pluck strength. A gap starts a new pluck and reads the
current performance controls. The Slide setting is a smoothing half-time, so
larger intervals take longer to reach their final fret. The matching polyphonic
patch gives each note its own pluck for chords and manually timed strums.
Both guitars use the native Csound opcode `wgpluck2` with velocity-sensitive pluck position and adjustable damping.
Listen for individual frets as you slide between notes. The default Slide half-time is 0.12 seconds so intermediate
frets have more distinct dwell times. Reset an existing rack override to adopt
this default.

![Legato guitar with Slide half-time at 0.12 seconds](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/steel_string_guitar_legato_controls.png)

<!-- pagebreak -->

Follow the [legato node](https://github.com/thomassresearch/orchestron/wiki/Midi-Legato) into the pitch path. It lets one pluck ring while you move between frets.

![Legato guitar graph with one ringing string and a pitch slide](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/steel_string_guitar_legato_graph.png)


<a id="compare-the-polyphonic-guitar"></a>

<a id="expressive-tenor-saxophone-example"></a>

Compare [separate plucks for chords](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Polyphonic) with [connected saxophone phrases](https://github.com/thomassresearch/orchestron/wiki/Tenor-Saxophone).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Independent-Plucks) | [Next](https://github.com/thomassresearch/orchestron/wiki/Steel-String-Waveguide) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
