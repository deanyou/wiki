---
layout: default
title: Harness、Loop 与 Graph
parent: Agent 工具链
nav_order: 1
---

# Harness、Loop 与 Graph

> English version: [Harness, Loop, and Graph](../en/agents/harness-loop-graph.md)

三种组织 agent 的方式，复杂度递增：

- **Harness**：单个 agent 的运行外壳。管工具接入、上下文、权限与证据留存。多数任务到这一层就够了。
- **Loop**：在 harness 外面加一层循环。观察、决策、执行、验证、记录，一轮一轮推进，直到验证通过或触发停止条件。关键在验证环节独立于生成环节。
- **Graph**：多个 agent 或步骤组成有向图。节点之间用结构化消息交接，适合确实存在并行与分支的任务。没有真实分支时上 graph 只是给自己加维护成本。

选型的经验顺序：先 Loop，后 Graph；先规则，后模型；先证据，后智能。

（持续补充中。）
