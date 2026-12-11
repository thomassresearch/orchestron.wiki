<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) › [Supplied Instruments](https://github.com/thomassresearch/orchestron/wiki/Instruments) › [Leads and Solo Synths](https://github.com/thomassresearch/orchestron/wiki/Leads) › EBM DW — PWM Lead

# EBM DW — PWM Lead

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Ebm-Dw-Dark-Saw-Lead) | [Next](https://github.com/thomassresearch/orchestron/wiki/Gleissendes-Licht) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)

Play a high melody with one long note at the end of each phrase. Listen for a hollow tone that keeps moving while the pitch stays steady.

## Play the instrument

[Download EBM DW — PWM Lead](https://github.com/thomassresearch/orchestron/blob/main/examples/instruments/pwm_lead.orch.instrument.json) and import the file in **Instrument Design → File → Import**. Save the instrument. With the engine stopped, add it in **Perform → Mix → Rack** and route its stereo output to **Master**.

## Performance controls

Start with **PWM Depth** low and change **Pulse Width** to find a useful starting colour. Increase the depth and adjust **Motion Rate** for speed. Set **Tone**, **Attack** and **Release** for definition and **Space** for the echo behind it.

| Control | Range | Default |
| --- | --- | --- |
| Attack (s) | 0.001 to 0.5 | 0.01 |
| Release (s) | 0.02 to 1.5 | 0.25 |
| Tone (Hz) | 300 to 7000 | 2300 |
| Pulse Width | 0.25 to 0.65 | 0.45 |
| PWM Depth | 0 to 0.2 | 0.13 |
| Motion Rate (Hz) | 0.05 to 3 | 0.45 |
| Space | 0 to 0.7 | 0.22 |

![EBM DW — PWM Lead controls in Perform](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/pwm_lead_controls.png)

<!-- pagebreak -->

## Instrument graph

A slow oscillator changes the width of a pulse wave. Filtering shapes the harmonics. A modulated delay adds stereo width, followed by quieter filtered repeats.

![EBM DW — PWM Lead signal path in Instrument Design](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/supplied/pwm_lead_graph.png)

See the [delay nodes](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes#delay) in the Opcode and Building Block Reference.

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Leads) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Ebm-Dw-Dark-Saw-Lead) | [Next](https://github.com/thomassresearch/orchestron/wiki/Gleissendes-Licht) | [Instruments A–Z](https://github.com/thomassresearch/orchestron/wiki/Instrument-Index)
