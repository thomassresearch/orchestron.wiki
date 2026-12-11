<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Keys and Pianos](https://github.com/thomassresearch/orchestron/wiki/Keys) › Real DX7

# Real DX7

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Piano-Additive-Synthesis) | [Next](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Real DX7 is a 16-voice Melody instrument built around the [DX7 Voice Editor](https://github.com/thomassresearch/orchestron/wiki/Dx7-Voice) and its `fm_dx7` virtual opcode. The graph reads MIDI key and velocity and sends a centered signal to Stereo Output.

## Try Real DX7

Import [Real DX7](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Real_DX7.orch.instrument.json) in Instrument Design and save it. With the engine stopped, add it in **Perform → Mix → Rack**, route **Stereo Output → Master** and play notes on its assigned MIDI channel.

The **Tine Keys** electric piano uses three modulator–carrier pairs in algorithm 5. Play softly and then strike the same key harder to hear how velocity changes the attack.

## Choose banks and presets in Perform

Choose the sound for each rack instance in Perform under **Instrument controls → Bank / Preset**. Preset **00** plays the saved editor voice, including your edits or an imported program. Presets **01–32** play the numbered sounds in the selected bank. A held note keeps the sound it had at key-down through release. [DX7 banks](https://github.com/thomassresearch/orchestron/wiki/Performance-Controllers#dx7-banks)

![Real DX7 bank and preset selectors with Tine Keys selected](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/real_dx7_controls.png)

## Edit the saved voice

Open the instrument in Instrument Design and click **DX7**. [Import a SysEx program](https://github.com/thomassresearch/orchestron/wiki/Dx7-Voice#import-a-yamaha-dx7-sysex-program) or adjust the operators and audition the result. Choose **Apply to draft**, save the instrument and select **00** in Perform to hear the edited voice.

![DX7 voice editor with an operator and its envelope selected](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/dx7_voice_editor.png)

<!-- pagebreak -->

## Instrument graph

The MIDI key selects the pitch and velocity shapes the attack. The [DX7 virtual opcode](https://github.com/thomassresearch/orchestron/wiki/Dx7-Voice) generates one signal that the patch sends equally to the left and right channels.

![Real DX7 graph with MIDI inputs, FM voice and stereo output](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/real_dx7_graph.png)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Keys) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Piano-Additive-Synthesis) | [Next](https://github.com/thomassresearch/orchestron/wiki/Guitars-Winds) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
