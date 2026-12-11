<!-- Generated from documentation/ by sync_github_wiki.mjs -->

[Home](https://github.com/thomassresearch/orchestron/wiki/Home) › [User Manual](https://github.com/thomassresearch/orchestron/wiki/User-Manual) › [Instrument Design](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) › Using the Opcode Catalog

# Using the Opcode Catalog

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Patch-Toolbar-And-Tabs) | [Next](https://github.com/thomassresearch/orchestron/wiki/Graph-Editor)

The **Opcode Catalog** lists the building blocks you can add to an instrument. When you place a building block on the graph, it becomes a **node**. Connect nodes to pass signals from one to another.

## What is an opcode?

An opcode performs one operation in a graph. For example, a filter takes a signal and changes its tone. An **instrument** is the complete graph you save in Instrument Design and add to the rack in Perform. An **effect instrument** receives audio from another source and processes it.

| What you add to the graph | Example | What it does |
| --- | --- | --- |
| [Native Csound opcode](https://github.com/thomassresearch/orchestron/wiki/Csound-Opcodes) | `pareq` | Adjusts one frequency band. |
| [Csound opcode variant](https://github.com/thomassresearch/orchestron/wiki/Csound-Opcodes#catalog-names-and-csound-names) | `samphold_a` | Selects the audio form of `samphold`. |
| [Csound plugin opcode](https://github.com/thomassresearch/orchestron/wiki/Stk-Instruments) | `STKPlucked` | Uses the STK plugin to model a plucked string. |
| [Orchestron virtual opcode](https://github.com/thomassresearch/orchestron/wiki/Orchestron-Nodes) | `fm_dx7` | Plays a six-operator FM voice. |
| [Editor construct](https://github.com/thomassresearch/orchestron/wiki/Editor-Constructs) | **Switch** | Chooses which part of the graph will play. |

For example, add **pareq** to design your own filter. To use a complete seven-band stereo effect, import [Parametric Equalizer](https://github.com/thomassresearch/orchestron/wiki/Parametric-Equalizer). Its graph contains fourteen `pareq` nodes, one per band on each channel.

Categories group nodes by function. **fm** contains both Csound’s `fmbell` and Orchestron’s `fm_dx7`. The **Origin** column in the [Opcode and Building Block Reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes) identifies the source of each building block. Browse [Instrument and Effect Guide](https://github.com/thomassresearch/orchestron/wiki/Instrument-and-Effect-Guide) for complete graphs.

## Find a node

Search by name, category, description or tag. Try `highpass` if you know what you want to do, or `atone` if you know the opcode name. Each row shows an icon, name and category. The category also helps you recognize related nodes by colour on the graph.

On narrower screens, choose **Add opcode** above the graph to open the catalog.

![Opcode catalog open beside a patch on a laptop](https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/instrument-design-catalog-drawer.jpg)

## Add a node to the graph

- **Click** a result to add it, then move the node into place.
- **Drag** a result to a specific position. The canvas highlights when you can drop the node.
- **Use the keyboard** in the compact catalog. Press the up or down arrow to highlight a result, Enter to add it, or Tab to reach its help button. Escape returns to the graph toolbar.

## Choose the right help

| If you want to… | Open… |
| --- | --- |
| Learn how to search and add nodes | **?** in the catalog heading |
| Check a node's purpose, syntax, ports, signal types and defaults | **?** on the result or graph node |
| Read the linked reference | **Open Csound Reference** in the node help, when available |

For an Orchestron node, the reference button may lead to a related Csound concept or an Orchestron guide. For example, `midi_legato` handles a whole phrase. See [Monophonic Legato](https://github.com/thomassresearch/orchestron/wiki/Midi-Legato) for its wiring and behaviour.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/thomassresearch/orchestron/orchestron-screenshots/integrated_help_pages_opcodes.png" alt="Integrated opcode documentation modal" width="1000" style="max-width: 100%; height: auto;" />
</p>
<p align="center"><em>Integrated opcode documentation modal opened from a graph node.</em></p>

Help follows the [interface language](https://github.com/thomassresearch/orchestron/wiki/Gui-Language-And-Integrated-Help). English, German, French and Spanish are available.

## Where to go next

Continue to the [Graph Editor](https://github.com/thomassresearch/orchestron/wiki/Graph-Editor) to connect your nodes and set input values. For a complete list of names, signal rates and guides, see the [Opcode and Building Block Reference](https://github.com/thomassresearch/orchestron/wiki/Supported-Opcodes).

**Navigation:** [Up](https://github.com/thomassresearch/orchestron/wiki/Instrument-Design) | [Previous](https://github.com/thomassresearch/orchestron/wiki/Patch-Toolbar-And-Tabs) | [Next](https://github.com/thomassresearch/orchestron/wiki/Graph-Editor)
