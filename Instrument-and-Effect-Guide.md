<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › Instrument and Effect Guide

# Orchestron Instrument and Effect Guide

**Navigation:** [Next](https://github.com/thomassresearch/orchestron/wiki/Instruments)

Choose an instrument or effect below and follow its download link. On GitHub, use **Download raw file** to save the JSON or ZIP. Import the complete file in **Instrument Design → File → Import**. Keep ZIP bundles intact so Orchestron can load their audio assets.

For a first walkthrough, try [playing a piano and adding effects](https://github.com/thomassresearch/orchestron/wiki/Supplied-Workflows) in the [Orchestron User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual).

## Choose a sound or processor

<!-- manual-contents:start -->
- [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments)
- [Standard Effects](https://github.com/thomassresearch/orchestron/wiki/Standard-Effects)
<!-- manual-contents:end -->

Already know the name? Open [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index) or [Effects A–Z](https://github.com/thomassresearch/orchestron/wiki/Effect-Index).

## Add an instrument to a performance

A playable instrument creates sound from MIDI notes. With instruments stopped, choose **Compact rack → ＋** in Perform and select the saved patch. Use the MIDI channel on its rack entry for your piano roll or track. In **Mix → Routing**, check its Stereo Output connection to Master or an effect. In **Mix → Mixer**, balance the strip against the rest of the song.

A continuous effect processes incoming audio while the instrument engine runs. It needs an audio source, not a note track. Use an insert to process one strip, or a send and return to share an effect across several sources. The Standard Effects guide explains both.

Some continuous instruments generate their own sound without an input. Read the individual guide before choosing its routing. Keep initial levels low enough to leave headroom when combining sounds.

## Change and keep a sound

Select the rack entry and open **Instrument controls**. For a note instrument, play a fresh note after changing a setting. For an effect, follow the **Live** or **Requires restart** label. Choose **Save Performance** to keep the settings for that instance. See [using performance controls](https://github.com/thomassresearch/orchestron/wiki/Performance-Controllers).

For patches without rack controls, use **File → Clone** in Instrument Design to try changes without altering the original. Choose **Fit** for the full signal path, then zoom in on the nodes described in the guide. The screenshots show the supplied layout. For large graphs, follow one wire at a time in the app.

**Navigation:** [Next](https://github.com/thomassresearch/orchestron/wiki/Instruments)
