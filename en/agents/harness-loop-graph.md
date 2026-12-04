---
layout: default
title: Harness, Loop, and Graph
parent: Agent Tooling
grand_parent: English
nav_order: 1
---

# Harness, Loop, and Graph

> 中文版：[Harness、Loop 与 Graph](../../agents/harness-loop-graph.md)

Three ways to organize agents. Complexity increases in this order:

- **Harness**: the runtime shell of one agent. The harness manages tool access, context, permissions, and evidence records. Most tasks need nothing beyond this layer.
- **Loop**: a cycle around the harness. Observe, decide, execute, verify, record — one round after another, until verification passes or a stop condition fires. The key rule: the verifier stays independent of the generator.
- **Graph**: many agents or steps form a directed graph. Nodes hand over structured messages. A graph fits tasks that truly contain parallel branches. Without real branches, a graph only adds maintenance cost.

Selection order from experience: loop before graph; rules before models; evidence before intelligence.

(More to come.)
