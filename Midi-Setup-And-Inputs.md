<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual) › [Performance](https://github.com/thomassresearch/orchestron/wiki/Performance) › MIDI Setup and Inputs

# MIDI Setup and Inputs

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Performance) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Performance-Controllers) | [Next](https://github.com/thomassresearch/orchestron/wiki/Piano-Rolls)

Connect a MIDI keyboard or route notes from a DAW to play your instruments.

## External MIDI Input Binding In Orchestron

1. Open Instrument Design.
2. Use the Runtime panel `MIDI Input` dropdown.
3. Select the desired input:
   - `internal:loopback` for the built-in keyboard and sequencers
   - the input listed by the MIDI helper for your keyboard or DAW
4. Start the instrument session and play from your hardware/DAW.

The selected MIDI input is reflected in the Perform page footer status line.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/instrument_runtime_panel_midi_input_dropdown_open.png" alt="Runtime panel MIDI input dropdown" width="560" style="max-width: 100%; height: auto;" />
</p>
<p align="center"><em>Runtime panel MIDI input dropdown expanded with available MIDI inputs.</em></p>

## Internal Performance Controls Do Not Require External MIDI

These features generate MIDI/control events internally and do not require an external MIDI input device or host bridge:

- melodic sequencers
- controller sequencers
- arpeggiators
- piano rolls (on-screen keyboard)
- manual MIDI controller knob lanes

You can play an external keyboard alongside all of these sources. Switching the external input keeps the internal controls active.

## External MIDI Bridge

Use the [MIDI helper setup guide](https://github.com/thomassresearch/orchestron/blob/main/host-midi-helper/README.md) to connect a hardware keyboard or DAW. Start the helper on the computer that has the MIDI input. In the Runtime panel, select that input and play a note to check the connection.

If no helper is running, `internal:loopback` remains available and internal performance tools still work.

## macOS Loopback Setup (IAC Driver)

For DAW/app -> Orchestron MIDI routing on macOS:

1. Open **Audio MIDI Setup**.
2. Open **MIDI Studio**.
3. Open **IAC Driver**.
4. Enable **Device is online**.
5. Add/select an IAC bus (for example `IAC Driver Bus 1`).
6. Route your DAW/app MIDI output to that IAC bus.
7. Select that input in Orchestron's Runtime panel.

## Troubleshooting MIDI Inputs

### No External MIDI Inputs Listed

- Ensure your OS/device/virtual bus is enabled (for example IAC Driver on macOS, ALSA/JACK route on Linux, loopMIDI on Windows).
- Check that the MIDI helper is running and connected to your Orchestron session.
- Restart the helper after changing system MIDI configuration.

<a id="perform-page-footer-shows-midi-input-internalloopback"></a>

### Perform shows Internal Loopback

- Internal app MIDI is working.
- External hardware/DAW MIDI will not reach the session until a helper-provided input is bound.

### Sequencer/Piano Roll Works But Hardware MIDI Does Not

- This usually means internal controls are working, but no external helper-provided MIDI input is bound.

## Related Pages

- [Runtime Panel and Compilation Workflow](https://github.com/thomassresearch/orchestron/wiki/Runtime-Panel-And-Compilation)
- [Live Status and Safety Controls](https://github.com/thomassresearch/orchestron/wiki/Live-Status-And-Safety-Controls)

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Performance) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Performance-Controllers) | [Next](https://github.com/thomassresearch/orchestron/wiki/Piano-Rolls)
