<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Leads and Solo Synths](https://github.com/thomassresearch/orchestron/wiki/Leads) › Goa Ray Lead

# Goa Ray Lead

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Gleissendes-Licht) | [Next](https://github.com/thomassresearch/orchestron/wiki/Goa-Trance-Fm-Lead) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Use this bright, moving lead above a steady bass. Repeat a short motif, then hold its last note to hear the changing tone.

## Play the instrument

[Download Goa Ray Lead](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/Goa_Ray_Lead.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

Try the dry rack sound first. In a copy, lower the flanger feedback for a gentler sweep or reduce the FM layer to soften the attack. Use the main stereo pair for the full sound.

## Instrument graph

Saw and pulse waves combine with an FM oscillator. A high-pass filter and drive stage feed a resonant ladder filter. A slowly moving flanger adds the final sweep before panning.

![Goa Ray Lead signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/goa_ray_lead_graph.png)

Find the Csound FM oscillator `foscili` in the [oscillator reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#oscillator).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Gleissendes-Licht) | [Next](https://github.com/thomassresearch/orchestron/wiki/Goa-Trance-Fm-Lead) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
