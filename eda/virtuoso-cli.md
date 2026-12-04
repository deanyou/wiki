---
layout: default
title: virtuoso-cli（vcli）
parent: EDA 与版图验证
nav_order: 1
---

# virtuoso-cli（vcli）

> English version: [virtuoso-cli (vcli)](../en/eda/virtuoso-cli.md)

从任何地方控制 Cadence Virtuoso 的 Rust CLI 桥，为 AI Agent 和人同时设计。本地或远程、单会话或多实例、SKILL 执行或 GUI 自动化，都走同一套命令。

仓库：[deanyou/virtuoso-cli](https://github.com/deanyou/virtuoso-cli)（MIT，Rust，已发布到 crates.io）

## 设计原则

**语义优先，证据优先，底层冻结。** 先用 SKILL 驱动 Virtuoso，其次才动 X11；不用 OCR，不靠猜。执行结果由验证决定成败，而不是由执行者的自述决定。

## 能力构成

- **SKILL Bridge**：Virtuoso 内部跑 TCP 守护进程，外部是 JSON 接口的 CLI。多会话、多 profile、支持远程隧道。
- **GUI 自动化**：确定性的 X11 控制。点击、输入、按键、拖拽、截图，带服务端窗口身份复核，不点错窗口。
- **仿真**：Spectre 与 Maestro。异步任务注册表、PSF 结果解析、ADE Explorer 管理（IC23.1+）。
- **GUI Debug Skill**：可重放的场景。严格 JSON DSL，Router 路由、Verifier 判定、Evidence 留痕、Recovery 恢复。
- **远程隧道**：一条命令连到任意计算主机。SSH 隧道带跨架构守护进程部署，attach/detach 不破坏会话，原生 Rust SSH 后端。
- **Agent 原生 CLI**：JSON 输出、schema 自省。名词-动词命令、语义化退出码、能力门控、每个客户端独立的 scratch 隔离。

## 快速开始

```bash
# 安装
cargo install virtuoso-cli
```

在 Virtuoso 的 CIW 里加载桥：

```skill
load("/path/to/virtuoso-cli/resources/ramic_bridge.il")
```

然后从终端执行 SKILL：

```bash
vcli session list              # 列出活跃会话
vcli skill exec 'getCurrentTime()'   # 单会话时自动连接
```

## 在我的工作流里的位置

vcli 是版图验证工作线的执行层：上层负责编排、决策与验证口径，vcli 负责把操作原子化地执行并留下证据。与 [Rule2DRC](rule2drc.md) 的关系是：规则生成检查，vcli 负责把检查落到真实的 Virtuoso 环境里跑。
