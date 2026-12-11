<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Standard Effects](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects) › [Modulation and Movement](https://github.com/thomassresearch/orchestron/wiki/Movement) › Stereo Chorus

# Stereo Chorus

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Movement) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Movement) | [Next](https://github.com/thomassresearch/orchestron/wiki/Stereo-Flanger) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)

[Download Stereo Chorus](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Stereo_Chorus.orch.instrument.json)
and import it in **Instrument Design**. Save it, then stop the instruments and open **Perform → Mix → Routing**. Add **Stereo Chorus** as an insert on the source strip.

Play a sustained chord and increase **Amount** gradually. Listen for the sound to thicken as the delayed voices move against the original. **Amount** ranges from `0.001` to `0.1` seconds (default `0.02`); **LFO Frequency Multiplier** ranges from `0.1` to `10` (default `1`). Higher Amount increases modulation depth and wet delay. Check each control's **Live** or **Requires restart** label.

![Stereo Chorus modulation speed and depth](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/stereo_chorus_controls.png)

Update older copies before using large Amount values, then restart the rack.

<!-- pagebreak -->

## Instrument graph

A slow oscillator varies the time of the short delays. Each channel mixes the moving copies with its original signal. Raise **LFO Frequency Multiplier** to hear the movement speed up.

![Chorus modulation and parallel delay paths](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/stereo_chorus_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Movement) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Movement) | [Next](https://github.com/thomassresearch/orchestron/wiki/Stereo-Flanger) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)
