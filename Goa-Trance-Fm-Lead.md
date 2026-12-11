<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Leads and Solo Synths](https://github.com/thomassresearch/orchestron/wiki/Leads) › Goa Trance FM Lead

# Goa Trance FM Lead

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Goa-Ray-Lead) | [Next](https://github.com/thomassresearch/orchestron/wiki/Hsb-Mono) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

<a id="goa-trance-fm-lead-pitch-dependent-filter-guards"></a>

<a id="exact-stability-boundary"></a>

<a id="portable-graph-representation"></a>

<a id="reproduction-and-validation"></a>

Import the [Goa Trance FM Lead instrument](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Goa_Trance_FM_Lead.orch.instrument.json), save it in Instrument Design, then add it to Perform. Assign a MIDI channel and route its output through the mixer to Master. Use a piano roll or melodic track on that channel to play it.

## Play and shape the sound

The instrument combines cross-FM synthesis with two resonant high-pass filters. Start with its default performance settings and a modest mixer level. Play a short repeating note. Adjust **Modulation Index** and **Modulation Index 2** to hear each side of the cross-modulation, then change **Ratio** to alter their pitch relationship. **HP cutoff** and **Reson** shape the high-pass filters. Save Performance to keep the settings for that rack instance.

![Goa Trance FM Lead modulation, filter and ratio controls](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/goa_trance_fm_lead_controls.png)

The filters track pitch and velocity differently in the two channels. Resonance is limited automatically at settings that would otherwise make a filter unstable. The requested control value is retained, but effective resonance can stop increasing as you move higher in the register. The guard is evaluated for each new note.

Resonant gain can still exceed full scale. Leave mixer headroom, especially for high notes or chords. The guard prevents the known filter runaway; it does not act as an output limiter.

<!-- pagebreak -->

## Edit the instrument

Clone the patch before experimenting with the filters. Start at a low mixer level and compare a bass note with a high lead note.

Follow the two modulation paths into the filters. Each channel has its own cutoff response, so listen in stereo while changing **Ratio**.

![Cross-modulation and separate filter paths in Goa Trance FM Lead](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/goa_trance_fm_lead_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Goa-Ray-Lead) | [Next](https://github.com/thomassresearch/orchestron/wiki/Hsb-Mono) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
