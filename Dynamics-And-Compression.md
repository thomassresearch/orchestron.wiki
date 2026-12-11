<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual) › [Instrument Design](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) › [Working with Native Csound Opcodes](https://github.com/thomassresearch/orchestron/wiki/Csound-Opcodes) › Dynamics and Compression

# Dynamics and Compression

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Csound-Opcodes) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Filters-And-Equalization) | [Next](https://github.com/thomassresearch/orchestron/wiki/Oscillators-And-Resynthesis)

The native Csound opcode `compress2` processes one audio signal. Add it from **dynamics** in Instrument Design. **aIn** (`aasig`) carries the sound you hear. **Sidechain** (`acsig`) feeds the peak detector. Connect **aOut** to the next node in your audio path.

## Compress one signal

Connect the same source to **aIn** and **Sidechain**. Lower the knee settings until the loudest peaks become quieter. Compare the output with the original signal.

<a id="duck-a-sound-with-a-sidechain"></a>

## Sidechain compression with compress2

To make a sustained sound dip with each pulse, connect the sustained signal to **aIn** and a separate audio pulse to **Sidechain** in the same graph. Increase **Release** to hear the sustained sound return more slowly.

For ducking between two rack instruments, follow the [Ducker routing guide](https://github.com/thomassresearch/orchestron/wiki/Ducker). That supplied effect measures the RMS level of its stereo control input.

## Set the compress2 response

See the [Csound compress2 reference](https://csound.com/docs/manual/compress2.html) for the transfer curve. Gate and knee levels use dBFS. Editor defaults are -90 dB gate, -52/-30 dB knees, ratio 3, attack 0.01 s, release 0.1 s and lookahead 0.05 s. Lookahead adds audio latency. The detector and ratio controls accept control or init rate; lookahead is init rate.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/instrument_compress2_pareq_hsboscil.jpg" alt="compress2, pareq and hsboscil nodes with their audio, control and table inputs" width="540" />
</p>

The left node is **compress2**. The other two are [pareq](https://github.com/thomassresearch/orchestron/wiki/Filters-And-Equalization#adjust-a-band-with-pareq) and [hsboscil](https://github.com/thomassresearch/orchestron/wiki/Oscillators-And-Resynthesis). Each has a mono audio output.

## Process a signal with dam

The native `dam` opcode measures the signal it processes. Connect audio to **aIn** and use **Threshold** to set the boundary between its two compression regions. **Comp1** operates above the threshold and **Comp2** below it. **RiseTime** and **FallTime** set the response times. The supplied [Compressor Effect](https://github.com/thomassresearch/orchestron/wiki/Compressor-Effect) uses one `dam` node per channel.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Csound-Opcodes) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Filters-And-Equalization) | [Next](https://github.com/thomassresearch/orchestron/wiki/Oscillators-And-Resynthesis)
