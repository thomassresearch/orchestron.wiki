<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › Standard Effects

# Standard Effects

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Basic-Adsr-Midi-Instrument) | [Next](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)

Each supplied effect is a complete Continuous instrument with an editable graph. Import and save it in Instrument Design, then add it in Perform. For individual processing nodes, see [Native Csound Opcodes](https://github.com/thomassresearch/orchestron/wiki/Csound-Opcodes) and [Orchestron Virtual Opcodes](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes).

Use an insert such as [Cure Guitar FX](https://github.com/thomassresearch/orchestron/wiki/Cure-Guitar-Fx) for a single stereo path or share [Reverb Effect](https://github.com/thomassresearch/orchestron/wiki/Reverb-Effect) across several strips with sends. Effects with separate signal inputs need explicit routing. For example, [Ducker](https://github.com/thomassresearch/orchestron/wiki/Ducker) uses a kick to control a bass line, while the [Vocoder](https://github.com/thomassresearch/orchestron/wiki/Vocoder) uses speech to shape a carrier.

In **Mix**, select the effect and open **Instrument controls**. Adjust **Live** settings as you listen. For **Requires restart**, stop and restart the instruments. To explore a graph, open the effect in **Instrument Design** and choose **Fit**.

<a id="effect-guides"></a>

## Browse by category

Choose what to change in the sound or use the alphabetical index to find an effect.

<!-- manual-contents:start -->
- [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)
- [Dynamics and Level](https://github.com/thomassresearch/orchestron/wiki/Dynamics-Level)
- [Filters and Equalization](https://github.com/thomassresearch/orchestron/wiki/Filters-Eq)
- [Distortion and Saturation](https://github.com/thomassresearch/orchestron/wiki/Drive)
- [Delay and Reverb](https://github.com/thomassresearch/orchestron/wiki/Delay-Reverb)
- [Modulation and Movement](https://github.com/thomassresearch/orchestron/wiki/Movement)
- [Stereo and Spatial Processing](https://github.com/thomassresearch/orchestron/wiki/Spatial)
- [Pitch and Vocal Processing](https://github.com/thomassresearch/orchestron/wiki/Pitch-Voice)
- [Granular Processing](https://github.com/thomassresearch/orchestron/wiki/Granular-Fx)
- [Multi-Effects](https://github.com/thomassresearch/orchestron/wiki/Multi-Fx)
<!-- manual-contents:end -->

<!-- pagebreak -->

## Inserts and Sends

An **insert** processes a strip's entire signal. Open **Mix → Routing**, click **＋ Add insert** on the strip or Master, and choose a saved continuous effect. The numbered list shows the order in which effects process the signal. Use the effect's own Mix control for dry/wet balance.

An **effect send** adds a parallel path to a separate effect instrument, called a **return**. Several instruments can share it, each with its own send level. See [Audio Mixer and Routing](https://github.com/thomassresearch/orchestron/wiki/Audio-Mixer-And-Routing) for the routing controls.

## Add a Shared Send Effect

1. Stop the instruments before changing the rack or routing. In **Mix → Rack → Add instrument/effect**, select the saved effect. It appears as a continuous instrument with its own mixer strip.
2. Connect the effect's output to **Master**. Keep each source instrument's main output connected to Master as well, so its original signal remains audible.
3. In **Mix → Routing**, click the source’s stereo output jack, choose **Send**, and click the return’s stereo input.
4. On the source strip, adjust **Send → [effect name]** to control how much signal reaches the effect. New sends start at silence; try **−12 dB** initially. **Post-fader** follows the source's volume and balance; **Pre-fader** is independent of those controls. Repeat for other instruments that should share the effect.
5. Start the instruments, balance the send levels and the return's fader while listening, then **Save Performance**. Existing send levels remain adjustable during playback.

For a parallel return, use **wet-only** output where supported, so the original signal is not added twice. For example, set Stereo Flanger's **Mix to 1**. The supplied Stereo Delay includes dry audio, and Granular Capture passes dry audio while inactive; these are generally better used as inserts. Check the individual effect guide for routing and mix settings.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Basic-Adsr-Midi-Instrument) | [Next](https://github.com/thomassresearch/orchestron/wiki/Effect-Index)
