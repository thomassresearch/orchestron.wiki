<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Standard Effects](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects) › [Distortion and Saturation](https://github.com/thomassresearch/orchestron/wiki/Drive) › Overdrive

# Overdrive

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drive) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Drive) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tube-Overdrive) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)

Use this simple stereo insert when you want to change the shape of a guitar, bass or drum sound with one control. For separate valve-style tone shaping, see [Tube Overdrive](https://github.com/thomassresearch/orchestron/wiki/Tube-Overdrive).

## Add the insert

[Download Overdrive](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Overdrive.orch.instrument.json) and import it in **Instrument Design → File → Import**. Save the effect and stop the instruments. In **Perform → Mix → Routing**, choose **＋ Add insert** on the source strip and select **Overdrive**. Start playback and open **Instrument controls** for the effect.

## Performance controls

Lower the strip level first. Set **Drive** to 1 for a neutral reference, then compare it with the default 0.5. Below 1 the quiet part of the waveform comes forward. Above 1 the peaks stand out and the sound can become quieter. Match the listening levels before choosing.

| Control | Range | Default |
| --- | --- | --- |
| Drive | 0.1 to 25 | 0.5 |

![Overdrive controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/overdrive_controls.png)

<!-- pagebreak -->

## Instrument graph

Each side passes through its own Csound `powershape` waveshaper. One Orchestron performance control sets the same curve on both sides. The shaped channels go directly to the stereo output.

![Overdrive signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/overdrive_graph.png)

See the [distortion nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#distortion) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Drive) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Drive) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tube-Overdrive) | [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)
