<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Standard Effects](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects) › [Pitch and Vocal Processing](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) › Harmonizer

# Harmonizer

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) | [Next](https://github.com/thomassresearch/orchestron/wiki/Vocoder) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)

Use Harmonizer to add two fixed intervals to a melody or chord.

[Download Harmonizer](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Harmonizer.orch.instrument.json), then import and save it in **Instrument Design**. With instruments stopped, open **Perform → Mix → Routing** and choose **＋ Add insert → Harmonizer** on the source strip.

## Set the harmony voices

| Controller | Range | Default |
| --- | --- | --- |
| Voice 1 Interval (semitones) | −24–24 | +7 |
| Voice 2 Interval (semitones) | −24–24 | +12 |
| Voice 1 Level | 0–1 | 0.7 |
| Voice 2 Level | 0–1 | 0.5 |
| Mix | 0–1 | 0.5 |
| Output (dB) | −24–0 | −6 |

![Harmonizer intervals and levels for the two voices, mix and output](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/harmonizer_controls.png)

Two spectral pitch shifters add fixed harmony voices. Intervals round to whole semitones. The defaults add a fifth and an octave. Set either voice level to zero to mute it. If the level sum exceeds 1, both levels are divided by their sum before mixing with the dry signal.

Left and right channels are processed separately. The effect does not detect a key or scale and does not preserve vocal formants. Sustained notes and chords suit this algorithm; sharp transients can smear or ring. There is no feedback tail.

Allow about **32 ms of delay at 48 kHz**, even at **Mix 0**. The effect delays the dry sound to keep it aligned with the harmonies. For a send return, set **Mix** to **1**. The direct sound will arrive slightly before the harmonies.

Play a long note and turn **Voice 2 Level** down to zero to hear the fifth on its own with the original note. The patch uses the native Csound [pvscale](https://csound.com/docs/manual/pvscale.html) opcode for pitch shifting.

<!-- pagebreak -->

## Instrument graph

Each channel splits into two pitch-shifted voices and a delayed copy of the original. Follow the two voice levels into the blend with the original sound.

![Harmonizer pitch shifting and dry signal alignment](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/harmonizer_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) | [Next](https://github.com/thomassresearch/orchestron/wiki/Vocoder) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)
