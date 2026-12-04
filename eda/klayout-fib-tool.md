---
layout: default
title: KLayout FIB Tool
parent: EDA 与版图验证
nav_order: 3
---

# KLayout FIB Tool

> English version: [KLayout FIB Tool](../en/eda/klayout-fib-tool.md)

给 IC 版图做 FIB（聚焦离子束）标注的 KLayout 插件：在版图上标出要切割、连接和探测的位置，生成给 FIB 作业用的标记与报告。简单、实用，零废话，直接能用。

仓库：[deanyou/klayout-fib-tool](https://github.com/deanyou/klayout-fib-tool)（Python，KLayout ≥ 0.28，Windows / macOS / Linux，生产就绪）

## 三种标记

- **CUT**（层 337）：切割路径。两次点击定中心与方向，X 符号带方向箭头。
- **CONNECT**（层 338）：连接位置。
- **PROBE**（层 339）：探测点。

每种标记有专用图层与推荐颜色（337 粉、338 黄、339 白），在版图上一眼可辨。支持多点模式与备注。

## 工作流程

1. 在 KLayout 打开 GDS。
2. 启动 FIB Tool：菜单 Tools → FIB Tool、快捷键 `Ctrl+Shift+F`，或工具栏按钮。
3. 点 Cut / Connect / Probe，在版图上点击放置标记；标记在可停靠面板里以树形列表管理。
4. 保存为 XML，或生成 HTML 报告交付 FIB 作业。

## 安装

推荐用 KLayout 的 SALT 包管理器：Tools → Manage Packages → Install from URL，填 GitHub Release 地址。也可以手动把文件复制到 `~/.klayout/salt/fib-tool/`，或在开发模式下用加载脚本直接运行。仓库里附了从安装到报告生成的完整视频教程（`docs/klayout-fib-tool.wmv`）。
