---
layout: default
title: KLayout FIB Tool
parent: EDA & Layout Verification
grand_parent: English
nav_order: 3
---

# KLayout FIB Tool

> 中文版：[KLayout FIB Tool](../../eda/klayout-fib-tool.md)

A KLayout plugin that marks FIB (focused ion beam) edit sites on an IC layout. The user marks the positions to cut, to connect, and to probe. The tool then exports the markers and a report for the FIB job. Simple and practical: no filler, it just works.

Repository: [deanyou/klayout-fib-tool](https://github.com/deanyou/klayout-fib-tool) (Python, KLayout ≥ 0.28, Windows / macOS / Linux, production ready)

## Three Marker Types

- **CUT** (layer 337): a cutting path. Two clicks set the center and the direction. The marker is an X symbol with a direction arrow.
- **CONNECT** (layer 338): a connection site.
- **PROBE** (layer 339): a probing point.

Each marker type owns a layer and a recommended color (337 pink, 338 yellow, 339 white), so markers stay readable on the layout. The tool supports a multi-point mode and notes per marker.

## Workflow

1. Open a GDS file in KLayout.
2. Start the FIB Tool: the Tools → FIB Tool menu, the `Ctrl+Shift+F` shortcut, or the toolbar buttons.
3. Click Cut, Connect, or Probe, then click the layout to place markers. A dockable panel manages the markers as a tree list.
4. Save the markers as XML, or generate an HTML report for the FIB job.

## Install

The recommended route is the KLayout SALT package manager: Tools → Manage Packages → Install from URL, with the GitHub Release URL. A manual install copies the files to `~/.klayout/salt/fib-tool/`. A development mode loads the tool from a script without installation. The repository ships a full video tutorial (`docs/klayout-fib-tool.wmv`) that covers installation through report generation.
