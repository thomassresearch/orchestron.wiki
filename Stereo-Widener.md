<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Standard Effects](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects) › [Stereo and Spatial Processing](https://github.com/thomassresearch/orchestron/wiki/Spatial) › Stereo Widener

# Stereo Widener

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Spatial) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Spatial) | [Next](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)

Use Stereo Widener to spread a narrow pad across the stereo field or add width to a mono synth.

[Download Stereo Widener](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Stereo_Widener.orch.instrument.json), then import and save it in **Instrument Design**. With instruments stopped, open **Perform → Mix → Routing** and choose **＋ Add insert → Stereo Widener** on the source strip.

## Adjust the stereo image

| Controller | Range | Default |
| --- | --- | --- |
| Width | 0–2 | 1.5 |
| Mono Widening | 0–1 | 0 |
| Delay (ms) | 1–30 | 12 |
| Output (dB) | −24–0 | −6 |

![Stereo Widener width, mono widening, delay and level](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/stereo_widener_controls.png)

Width scales the side signal while preserving the center. Width 0 makes mono; Width 1 with Mono Widening 0 preserves the original stereo image before Output gain. Width above 1 exaggerates the stereo difference. Mono input stays mono until Mono Widening is raised.

Mono Widening adds the difference between the center signal and a delayed copy to the side signal. Try Mono Widening 0.5–1 with Width 1–2 on a mono synth or pad. Delay controls the coloration and apparent space. The added side cancels when summed to mono; the mono sum remains the original center signal multiplied by Output gain. High width can increase individual channel peaks, so leave headroom.

Play a sustained pad and compare **Width 1** with **1.5**. Check the result in mono before settling on a setting.

<!-- pagebreak -->

## Instrument graph

The patch separates the sound common to both channels from the differences between them. **Width** changes the difference signal before the two channels are rebuilt. The short delay adds width to mono sources.

![Stereo Widener center, side and delay paths](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/stereo_widener_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Spatial) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Spatial) | [Next](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)
