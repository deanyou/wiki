---
layout: default
title: virtuoso-cli (vcli)
parent: EDA & Layout Verification
grand_parent: English
nav_order: 1
---

# virtuoso-cli (vcli)

> 中文版：[virtuoso-cli（vcli）](../../eda/virtuoso-cli.md)

A Rust CLI bridge that controls Cadence Virtuoso from anywhere. The tool serves AI agents and human users alike. It supports local and remote hosts, one session or many instances, SKILL execution and GUI automation.

Repository: [deanyou/virtuoso-cli](https://github.com/deanyou/virtuoso-cli) (MIT, Rust, published on crates.io)

## Design Principles

**Semantic first. Evidence first. Frozen below the contract.** The tool drives Virtuoso with SKILL first and X11 second. It does not use OCR. It does not guess. A verifier decides success; the executor does not grade its own work.

## Capabilities

- **SKILL Bridge**: a TCP daemon runs inside Virtuoso; a JSON CLI runs outside. The bridge supports many sessions, many profiles, and a remote tunnel.
- **GUI Automation**: deterministic X11 control. Click, type, key press, drag, and screenshot, with server-side window identity re-validation, so the tool never clicks the wrong window.
- **Simulation**: Spectre and Maestro. An async job registry, PSF result parsing, and ADE Explorer management (IC23.1+).
- **GUI Debug Skill**: replayable scenarios. A strict JSON DSL, with a Router, a Verifier, Evidence records, and Recovery.
- **Remote Tunnel**: one command connects to any compute host. The SSH tunnel deploys the daemon across architectures. Attach and detach do not destroy the session. The SSH backend is native Rust.
- **Agent-Native CLI**: JSON output and schema introspection. Noun-verb commands, semantic exit codes, capability gating, and an isolated scratch space per client.

## Quick Start

```bash
# Install
cargo install virtuoso-cli
```

Load the bridge in the Virtuoso CIW:

```skill
load("/path/to/virtuoso-cli/resources/ramic_bridge.il")
```

Then run SKILL from the terminal:

```bash
vcli session list              # list active sessions
vcli skill exec 'getCurrentTime()'   # auto-connects when one session exists
```

## Position in My Workflow

vcli is the execution layer of my layout-verification work. The upper layers own orchestration, decisions, and verification criteria. vcli executes each operation atomically and records evidence. The relation to [Rule2DRC](rule2drc.md): the rules generate the checks; vcli runs the checks in a real Virtuoso environment.
