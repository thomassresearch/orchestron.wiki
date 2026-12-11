<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › User Manual

# Orchestron User Manual

**Navigation:** [Next](https://github.com/thomassresearch/orchestron/wiki/Getting-Started)

<a id="interactive-architecture-guide"></a>

<a id="scope"></a>

<a id="reading-order"></a>

<a id="instrument-design"></a>

<a id="performance"></a>

<a id="configuration"></a>

<a id="appendix"></a>

<a id="feature-coverage-map"></a>

<a id="file-format-quick-reference"></a>

Orchestron lets you build instruments, arrange music and perform it in your browser. You can start with a built-in instrument, import a supplied sound, or build your own patch with native Csound opcodes and Orchestron virtual opcodes.

## Start here

Follow [Getting Started](https://github.com/thomassresearch/orchestron/wiki/Getting-Started) to make a sound and save a short performance. No external MIDI keyboard or existing instrument library is required. If Orchestron is not running yet, use the [installation and startup instructions](https://github.com/thomassresearch/orchestron/blob/main/README.md#install-and-open-orchestron).

The header gives access to the two workspaces and their settings.

- **Instrument Design** creates, edits and saves individual instruments and effects.
- **Perform** has three views. Build the song in **Arrange** and launch pads in **Live**. Under **Mix**, choose **Mixer** for levels, **Rack** for instrument assignments or **Routing** for connections. Each view remembers where you were.
- The **Audio settings** gear opens project engine settings and browser playback preferences from either workspace. The adjacent language menu changes the interface and integrated help.

## Manual contents

<!-- manual-contents:start -->
- [Getting Started](https://github.com/thomassresearch/orchestron/wiki/Getting-Started)
- [Instrument Design](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design)
- [Performance](https://github.com/thomassresearch/orchestron/wiki/Performance)
- [Working with Supplied Instruments and Effects](https://github.com/thomassresearch/orchestron/wiki/Supplied-Workflows)
- [Configuration](https://github.com/thomassresearch/orchestron/wiki/Configuration)
- [Appendix: Optional Authoring Tools](https://github.com/thomassresearch/orchestron/wiki/Appendix)
<!-- manual-contents:end -->

For individual sounds, control settings and editable graphs, open the companion [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide).

## Musical terms

| Term | Meaning in Orchestron |
| --- | --- |
| Instrument or patch | A saved graph that generates or processes sound. “Patch” is used in some controls and file formats. |
| Rack instance | One use of a saved instrument in a performance, with its own channel, controls and mixer settings. |
| Performance | A saved setup containing instruments, routes, mixer settings and musical material. |
| Track | A lane in the arranger assigned to a source of notes or controller values. |
| Pattern | Musical content such as a melody, drum rhythm or controller curve. |
| Clip | A window that places patterns or phrases on the song timeline; trimming the window retains the underlying content. |
| Arrangement | The song order and timing of clips across tracks. |
| Audition | Temporary playback used to hear an instrument or musical draft before saving it. |
| Workspace | The current editing context. Some workspace state is recovered after reload, but it is not a substitute for saving library entries. |

<a id="save-and-share"></a>

For backups and sharing, see [saving and recovery](https://github.com/thomassresearch/orchestron/wiki/Persistence-And-Defaults), [instrument files](https://github.com/thomassresearch/orchestron/wiki/Instrument-Import-Export), and [performance files](https://github.com/thomassresearch/orchestron/wiki/Performance-Import-Export).

**Navigation:** [Next](https://github.com/thomassresearch/orchestron/wiki/Getting-Started)
