<!-- Generated from documentation/ by sync_github_wiki.mjs -->
# Standard Effects

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Supplied) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Goa-Trance-Fm-Lead) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tube-Overdrive)

These supplied stereo effects can process individual instrument strips or the combined mix as Master inserts. They can also run as separate rack instruments receiving effect sends. Import and save an effect in Instrument Design to make it available in Perform. For a speech-shaped carrier, see the [Vocoder controls and wiring](https://github.com/thomassresearch/orchestron/wiki/Continuous-Effects#vocoder).

## Effect Guides

<!-- manual-contents:start -->
- [Tube Overdrive](https://github.com/thomassresearch/orchestron/wiki/Tube-Overdrive)
- [Stereo Delay](https://github.com/thomassresearch/orchestron/wiki/Stereo-Delay)
- [Stereo Flanger](https://github.com/thomassresearch/orchestron/wiki/Stereo-Flanger)
- [Autopanner](https://github.com/thomassresearch/orchestron/wiki/Autopanner)
- [Parametric Equalizer](https://github.com/thomassresearch/orchestron/wiki/Parametric-Equalizer)
- [Stereo Widener, Bit Crusher, and Harmonizer](https://github.com/thomassresearch/orchestron/wiki/Continuous-Effects)
- [Granular Capture: Stutter, Freeze and Grains](https://github.com/thomassresearch/orchestron/wiki/Granular-Capture)
- [Granular Clouds](https://github.com/thomassresearch/orchestron/wiki/Granular-Clouds)
- [Stereo Moog Filter](https://github.com/thomassresearch/orchestron/wiki/Stereo-Moog-Filter)
- [Stereo Auto Wah Wah](https://github.com/thomassresearch/orchestron/wiki/Stereo-Auto-Wah-Wah)
- [Trance Gate](https://github.com/thomassresearch/orchestron/wiki/Trance-Gate)
<!-- manual-contents:end -->

## Inserts and Sends

An **insert** processes a strip's entire signal. Open **Mix → Routing**, click **＋ Add insert** on the strip or Master, and choose a saved continuous effect. The numbered list shows the order in which effects process the signal. Use the effect's own Mix control for dry/wet balance.

An **effect send** adds a parallel path to a separate effect instrument, called a **return**. Several instruments can share it, each with its own send level. See [Audio Mixer and Routing](https://github.com/thomassresearch/orchestron/wiki/Audio-Mixer-And-Routing) for the routing controls.

## Add a Shared Send Effect

1. Stop the instruments before changing the rack or routing. In **Mix → Rack → Add instrument/effect**, select the saved effect. It appears as a continuous instrument with its own mixer strip.
2. Connect the effect's output to **Master**. Keep each source instrument's main output connected to Master as well, so its original signal remains audible.
3. In **Mix → Routing**, click the source’s stereo output jack, choose **Send**, and click the return’s stereo input.
4. On the source strip, adjust **Send → [effect name]** to control how much signal reaches the effect. New sends start at silence; try **−12 dB** initially. **Post-fader** follows the source's volume and balance; **Pre-fader** is independent of those controls. Repeat for other instruments that should share the effect.
5. Start the instruments, balance the send levels and the return's fader while listening, then **Save Performance**. Existing send levels remain adjustable during playback.

For a parallel return, use **wet-only** output where supported, so the original signal is not added twice. For example, set Stereo Flanger's **Mix to 1**. The supplied Stereo Delay includes dry audio, and Granular Capture passes dry audio while inactive; these are generally better used as inserts. Each guide below explains the effect's routing and mix behavior.

## Stereo Chorus Depth

[Download Stereo Chorus](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Stereo_Chorus.orch.instrument.json)
and add it as a mixer insert. **Amount** ranges from `0.001` to `0.1` seconds (default `0.02`); **LFO Frequency Multiplier** ranges from `0.1` to `10` (default `1`). Higher Amount increases modulation depth and wet delay. Check each control's **Live** or **Requires restart** label.

Update older copies before using large Amount values, then restart the rack. The [technical notes](https://github.com/thomassresearch/orchestron/blob/main/specifications/manual-reference/performance_controllers.md#stereo-chorus-depth) explain the corrected delay range.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Supplied) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Goa-Trance-Fm-Lead) | [Next](https://github.com/thomassresearch/orchestron/wiki/Tube-Overdrive)
