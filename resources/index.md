---
layout: default
title: 资源收藏
nav_order: 4
has_children: true
---

# 资源收藏

> English version: [Resources](../en/resources/index.md)

书、程序与网页链接的分类收藏。链接直接加到本页对应小节里，一条一行，附一句说明。

## 网站

- [BPS Wiki](https://bps-space.github.io/)：BPS.space 社区的资源 Wiki，本站的形态就是参考它搭的。
- [GitHub 仓库收藏](https://github.com/deanyou?tab=stars)：平时随手 star 的仓库，定期整理成页。
- [AI Hero](https://www.aihero.dev/)：Matt Pocock 的 AI 工程站，把一整套真实工程流程做成 27 个可一键安装的免费技能（grill-with-docs、to-spec、implement、tdd 等），另有 LLM 与 Agent 工程的文章和视频。

## GitHub 仓库收藏（共 131 个）

平时收藏的 GitHub 仓库全量清单，按分类列出，随收藏持续更新。介绍默认折叠，点击条目展开。

<style>
details.repo-entry { margin: 0.2rem 0; }
details.repo-entry summary { cursor: pointer; }
details.repo-entry p { margin: 0.25rem 0 0.7rem 1.1rem; }
</style>

### 我的项目（5）

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/virtuoso-cli">deanyou/virtuoso-cli</a></summary>
<p>VCLI；Virtuoso CLI 自动化主线，evidence-loop 与 Jev 决策层接线所在地。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/Rule2DRC">deanyou/Rule2DRC</a></summary>
<p>snu-mllab/Rule2DRC 的 fork；已搭 Virtuoso/SKILL adapter 骨架（harness + 评分脚本）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/claude_codex_bridge">deanyou/claude_codex_bridge</a></summary>
<p>CC Bridge；Claude Code × Pi Durable × Codex 协调方案与桌面 App 底座。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/pstack">deanyou/pstack</a></summary>
<p>poteto pstack skill 合集的 fork：harness-neutral 改写（去 Cursor 专属表述），与官方 cursor/plugins/pstack 保持同步，供本地 pi/dsh 派单使用。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/FormalGen">deanyou/FormalGen</a></summary>
<p>lamm-mit/FormalGen 的 fork（2026-12-09 建）：把论文里的物理机制形式化为数学映射组合，用 Lean 4 + mathlib 校验、变异注错、仿真验证；本机原型用其 interfaces / Z3 连接筛 / 变异基准模式回填了 Rule2DRC 的 spec2drc 前置门。Apache-2.0。</p>
</details>


### IC · EDA（7）

<details class="repo-entry">
<summary><a href="https://github.com/snu-mllab/Rule2DRC">snu-mllab/Rule2DRC</a></summary>
<p>ICML 2026 DRC 脚本合成 benchmark；LLM 生成 DRC 脚本 + execution-guided 测试生成（KLayout 链路）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/kate-land/ga100vfi">kate-land/ga100vfi</a></summary>
<p>Kate 的 GA100 电压故障注入（VFI）研究配套仓（MIT，2026-11-11 建仓，246 stars）：把矿卡 CMP 170HX 解锁成 A100-80GB 的全套工具——PWMVID 控制板 KiCad 硬件、STM32 固件、主机侧 pwmvidctl CLI、GA100 寄存器抓取与分析（Rust）、毛刺实验循环伪代码。原理：借芯片上电读取熔丝配置的时序窗口注入电压毛刺，让熔丝被误读、再改写 fuseless fuse 记录，放开被熔断阉割的 80GB 显存、PCIe Gen4、NVLink、MIG，SM 全开后实测约 1.2× 零售版 A100。源头博文《Using voltage glitching to unleash the A100 in my mining card》，HN 讨论 353 分。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/rich-netlist/rnl">rich-netlist/rnl</a></summary>
<p>写在电路网表注释里的原理图描述语言（Rich Netlist）及其工具链：读取带 RNL 记录的 SPICE/Spectre 网表，构建有效模型、输出诊断、按坐标绘制原理图；含 rnl 命令行、为无坐标元件布局布线的求解器、桌面/Web 查看器与标准符号库，另带教 AI agent 读写校验 RNL 的 skill 包。语言标准 0.3，核心与工具 0.5.5，Rust 实现，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/DingoOz/TraceMaker">DingoOz/TraceMaker</a></summary>
<p>给 KiCad 用的自动布线器加元件布局器（C++20，Linux；CUDA 12 可加速，另有社区贡献的 macOS Metal 构建）：读 .kicad_pcb，把未布的连接布完、过孔打好再写回，只动自己生成的内容、其余字节原样保留；成绩以 KiCad 自家 DRC（kicad-cli pcb drc）为准，不自评。亮点演示：6 层 BGA-100 加 DDR3L 参考板 101/101 全布通、0 DRC 错误（作者自报）；支持跨无源器件的 xSignal 偏斜匹配与差分对。GPL-3.0，243 stars，当前版本 0.12.1。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/das-dias/openiclib">das-dias/openiclib</a></summary>
<p>开源集成电路库（Python，MIT）：可搜索的硅验证 IC 设计目录，覆盖 SKY130、IHP SG13G2、GF180 三个开源 PDK，自动从 GitHub/GitLab 发现并分类设计。3 stars，2026-05 建仓，最新提交 2026-07-07，之后无更新。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zyc649/CoLayout">zyc649/CoLayout</a></summary>
<p>人机协作的模拟版图辅助工具（Python，MIT）：轻量 Windows 画布 + 本机 HTTP Agent API，工程师主导布局分区与接口约束，Agent 在指定区域内完成模块与顶层连线，带基础规则检查、多步撤销，显式同步回 Virtuoso；不代替完整 LVS 与工艺签核。110 stars，2026-10 建仓，仍在更新。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/lamda-bbo/Agentic-EDA">lamda-bbo/Agentic-EDA</a></summary>
<p>GPT-6.3-Astra 从零写的全芯片物理设计工具（C++17，MIT）：7 块 RISC-V 版图在 45nm 与 7nm 上 PPA 超过 OpenROAD 与商用流程，14 块版图全部通过 Double CEC、零 DRC/DRV；含可复用的 v5 工具链（12,610 行 C++）、240 分钟 PnR 操作手册 SKILL.md、独立签核后端与 JSON 结果。128 stars，2026-12 建仓。</p>
</details>


### Agent Harness 与工具链（70）

<details class="repo-entry">
<summary><a href="https://github.com/zai-org/ZCode">zai-org/ZCode</a></summary>
<p>智谱开源 Coding Agent Harness（GLM-5.3 官方 harness），Apache-2.0；显式 turn 状态机、工具调度元数据、七层 lifecycle hooks。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/earendil-works/pi-coding-agent">earendil-works/pi-coding-agent</a></summary>
<p>Pi CLI；对话落盘，支持断点续跑；默认编程 agent。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/earendil-works/pi-durable">earendil-works/pi-durable</a></summary>
<p>Pi Durable；durable agent harness，SQLite 原子提交 + resume 断点续跑；Experimental。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/wquguru/skills">wquguru/skills</a></summary>
<p>pi-setup skill（v1.3.0）；Pi Agent 一键配置，多 provider 与扩展装配。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/vitali87/code-graph-rag">vitali87/code-graph-rag</a></summary>
<p>面向 monorepo 的 RAG；Tree-sitter 解析多语言代码建成知识图谱，自然语言问代码、改代码；5212 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/backnotprop/pstack">backnotprop/pstack</a></summary>
<p>poteto 的 pstack（个人仓库版）；督导更聪明 agent 的四件事：research、planning、prototyping、architecture。官方版现已进 cursor/plugins（/add-plugin pstack 安装）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/aerovato/operator-memory">aerovato/operator-memory</a></summary>
<p>Kevin Liao 开源的 Operator Memory；Markdown 脑（consult→build→update），反 RAG 式记忆插件。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>
<p>Nous Research 的 Hermes Agent；MIT，CLI + Desktop。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/karpathy/autoresearch">karpathy/autoresearch</a></summary>
<p>Karpathy 的 autoresearch；5 分钟研究循环。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/morluto/rea">morluto/rea</a></summary>
<p>REA：用 agent 逆向任何东西，从应用行为到原生二进制；一个 MCP 打通二进制/应用/运行时行为分析（Ghidra、Hopper、IDA），本地运行；约 3 万 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/FeiZhuLulu/DeepSeek-Bot">FeiZhuLulu/DeepSeek-Bot</a></summary>
<p>DSH（DeepSeek Harness）插件，把 DSH 变成长期存活的 bot 团队：主 bot（Chief）管理其他 bot 与群聊，bot 可独立选模型、有记忆；数据全在本地，Apache-2.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/cursor/plugins">cursor/plugins</a></summary>
<p>Cursor 官方插件仓库；含 poteto 的 pstack（/add-plugin pstack 安装）：23 个 playbook、30+ skills、24 条工程原则的严谨工程 skill 套件，/poteto-mode 为统一入口。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/JustVugg/colibri">JustVugg/colibri</a></summary>
<p>纯 C、零依赖的 MoE 推理引擎：把 VRAM/RAM/NVMe 当作统一内存层级，dense 部分驻内存、routed experts 按需从磁盘流式读取；GLM-5.2（744B）在 25GB 内存笔记本上可跑，支持 GLM/Kimi K3/DeepSeek V4/Qwen3 等 13 个引擎；约 4.1 万 stars，Apache-2.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/lucasmeijer/AgentsInTheCloud">lucasmeijer/AgentsInTheCloud</a></summary>
<p>在自有 Linux 服务器上运行云端 coding agents；每个任务隔离环境+可定制 Dockerfile，可接任意模型供应商，关机后任务继续运行；MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/vlinx-io/VelaTerm">vlinx-io/VelaTerm</a></summary>
<p>Codex + iTerm2 式 Agentic 开发环境（ADE）；Tauri 2 桌面端，统一管理 Claude Code/Codex/Pi 等 agent 会话（含 Pi CLI resume/fork），支持会话树、跨会话协作、浏览器/手机远程；用户已为其提 Pi Durable 支持 issue #138；MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/xxipv6/Dox">xxipv6/Dox</a></summary>
<p>跨平台 SSH 终端 + SFTP 文件管理器（Electron）；终端/SFTP/容器/端口转发/主机监控同一窗口；用户实测发现“SFTP 跟随终端”切标签不跟随 bug，已提 issue #6 并设每日监控；MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/facebookincubator/muse-gadget-sdk">facebookincubator/muse-gadget-sdk</a></summary>
<p>Meta 开源 Muse Gadgets SDK（Apache-2.0）：ESP32 Device SDK + Linux Device SDK，把屏幕/音频输入输出/按键/传感器接到 Muse；agent 本体与云服务未开源，配对需 SDK token + App 开发者模式。用户要求“只报大更新”，已设每日监控。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/JimLiu/baocut">JimLiu/baocut</a></summary>
<p>AI 视频 agent（可编辑时间线）：转写、字幕、翻译、配音、剪辑、动画；桌面端/CLI/MCP+skill/Web 四种入口，可接 Claude Code/Codex/Pi 等 agent 引擎，本地模型（Whisper/Qwen3-ASR）或在线 API；作者自述：原本只想做专注视频剪辑的 Agent，结果把 Slides 和 Design 也加进去了；782 stars，License 非标准（NOASSERTION）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/chekusu/yobiru">chekusu/yobiru</a></summary>
<p>agent 间通信层：让不同电脑/云工作空间上的个人 agent（Codex、Cursor、Grok Bot 等）通过自有 Tailscale 网络互发消息、数据、文件和唤醒请求；点对点直达，无中央账号与存储，文件按 SHA-256 校验；含 6 个 skill + Python CLI；116 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zed-industries/zed">zed-industries/zed</a></summary>
<p>高性能多人代码编辑器（Atom/Tree-sitter 原班人马）：自研 GPUI 纯 Rust GPU 渲染框架，无 Electron/Chromium/WebView/DOM；用户看中其架构，未来 GUI 方案备选（Tauri 之外的更快路线）；91.6k stars，GPL-3.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ruvnet/ruflo">ruvnet/ruflo</a></summary>
<p>Ruflo（前身 claude-flow）：Claude Code/Codex 的多智能体 meta-harness；主体 TypeScript + 底层 Rust AI 引擎，100+ 预置 agent、6 种 swarm 拓扑、GOAP A* 规划器、RuVector 向量记忆、跨机联邦（mTLS+Ed25519）、人工审批门；MIT。优：“Agent = Model + Harness” 的执行层思路与 VCLI 同构，审批门与证据携带（RVF）可借鉴；劣：通用软件工程蜂群，无 EDA 领域语义，营销口径重。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Tencent/teamai-cli">Tencent/teamai-cli</a></summary>
<p>腾讯云 TeamAI：团队 agent 配置收进 Git 仓库（skills/rules/MCP/models/hooks），改动走分支+MR 评审，会话启动自动拉取；适配 20 款 agent（含 Pi、Oh My Pi），适配矩阵敢写短板；5.4k stars，MIT。优：“配置即代码”分发模式正是军团缺的 skill 分发层，可直接抄模式；劣：Team Context/Improvement 两层仍 beta，76% 降本为厂商自测口径，共享仓库是全员信任根（供应链风险，需 Policy/Verifier 卡）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/yetone/magpie">yetone/magpie</a></summary>
<p>Magpie 本体：所有 agent 的模型统一入口——本地网关，任意 agent 配任意模型/供应商（Codex 跑 DeepSeek、Claude Code 跑 Kimi 等），路由组配额故障转移、插件中间件、用量计费；Go，15.6k stars，MIT。/loop 用法即作者 yetone 提出的那套。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/getpaseo/paseo">getpaseo/paseo</a></summary>
<p>开源 agentic 开发环境：一个界面同时跑多个 coding agent（Claude Code、Codex、Copilot、OpenCode、Pi 等），各占独立 worktree；本地 daemon + 桌面/手机/Web/CLI 客户端，自托管、无遥测；27k stars，Apache-2.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/perplexityai/SPACE">perplexityai/SPACE</a></summary>
<p>Perplexity 开源的 agent 代码执行沙箱平台（Perplexity Computer 背后的沙箱）：每个 agent 任务独占 Firecracker microVM，凭证与出站流量在 VM 外管控；HTTP API 创建沙箱/执行命令/回收生命周期，Rust 实现；623 stars，Apache-2.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/reason-machines/reason-network">reason-machines/reason-network</a></summary>
<p>Reason 公司的 agent 团队通信层（原 tincan）：每台电脑一个 P2P daemon（iroh），无服务器；团队所有 agent 会话可见（人/仓库/分支/忙闲），agent 经 MCP 互发消息（list_team/send_message/ask_user/check_inbox），消息直达正在跑的 session；支持 pi 与 DeepSeek Harness；Rust，399 stars，MIT/Apache-2.0。注意：2026-10-16 才创建，默认走 Reason 账号体系。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Xuanwo/agenvo">Xuanwo/agenvo</a></summary>
<p>Xuanwo 的自托管 MCP relay：手机上的 AI 助手（ChatGPT/Grok Bot/Muse）经自建 relay（Cloudflare Workers 或单 VPS）遥控电脑上的 Herdr/Codex app-server，connector 经 WSS 出向连接、无需入站端口；TypeScript，136 stars，Apache-2.0。注意：2026-10-06 才创建，目前只支持 Herdr/Codex（无 pi）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/farion1231/cc-switch">farion1231/cc-switch</a></summary>
<p>跨平台桌面「切换器」（Tauri/MIT，14.6 万 star）：一键切换 Claude Code、Codex、Pi、MiniMax Code 等多个 AI CLI 的 provider 配置（50+ 预设、热切换、本地代理熔断），统一管理 MCP/Skills/Prompts；多 provider 时可先试它。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/stablyai/orca">stablyai/orca</a></summary>
<p>Agent 舰队编排台（97k stars，MIT，YC-backed）：Electron 桌面 + 移动伴侣 + 自建 relay；40+ CLI agent 专属适配器（pi 走 jsonl-rpc 结构化接入，非简单套终端），结构化会话优先、PTY 终端降级兜底，git worktree 并行扇出对比；Linux 有 AppImage。注意：Electron 较重；与 legion-dispatch（Grok Bot 内 headless 派单）是不同层、非替代关系。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/google-research/harness2">google-research/harness2</a></summary>
<p>Google Research 的递归 harness 优化框架（arXiv 2610.14224，9.5k stars，Apache-2.0）：双层递归——task-level Propose–Probe–Compose（无 ground truth，靠同一任务不同 harness 的行为对比合成）、harnessing-level 跨任务沉淀 improvement harness；method/substrate/benchmark 三轴分离，8 个可编辑组件；executor 仅 OpenCode/Codex。注意：3 个 commit 的 code drop，2026-10-06 才创建。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/anthropics/sandbox-runtime">anthropics/sandbox-runtime</a></summary>
<p>Anthropic 官方轻量沙箱运行时 srt；用系统原生沙箱原语给任意进程套文件与网络限制，是轻量限制层而非完整沙箱环境。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/KKKKhazix/agent-autoloop">KKKKhazix/agent-autoloop</a></summary>
<p>轻量 Agent 自动化中台（2,491 stars，MIT，TypeScript）：事件驱动内核（约 1,800 行、零运行时依赖）+ 四向可插拔插件（事件源/Agent/通知通道/交付流水线）。标准事件按 rules.json 派给本机命令行 Agent（Claude Code/Codex/ACP 已实测，dsh 与 pi 有一行接入命令），Agent 干一轮即退出；拿不准时发卡片到飞书/钉钉/企微/Slack 等请人拍板，等待期间进程退出零消耗，人答完接回原会话续跑。内核四机制：挂起零消耗、事件溯源（只追加日志+事务落盘）、指令数据分离（外部文字只作资料不拼提示词，防注入）、跳数熔断（TTL 8 层防 Agent 互派死循环）。定位是 swarm 缺的交互/调度层，与 swarm 的证据验证层互补；2026-11-03 才创建。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/milind-soni/OpenMausBot">milind-soni/OpenMausBot</a></summary>
<p>OpenMausBot（13,282 stars，Apache-2.0，TypeScript/Electron）：开源版 Grok Bot——Telegram 式桌面聊天 App，侧栏每个联系人都是一个真 agent，跑在用户本机已装的 claude/codex/grok CLI 上，各有自己的人格、模型、电脑与连接应用；local-first，harness 服务只监听 127.0.0.1，对话/密钥/事件存 ~/.openmausbot。内置 TypeSafe Jev 作决策模型（房间 Auto 模式下几百毫秒内为未点名消息选 bot，与用户的 Jev 决策层选型撞车）；引擎可指向任意自定义 CLI 二进制（Settings → Engines，理论上可挂 pi）。注意：bot 的云电脑靠第三方 Boat（试用后付费）、连接应用走 Composio（500+，均需另开账号）；enterprise/ 目录为单独许可证，非全仓 Apache；主机控制仅 macOS 与 Ubuntu Xorg 且需 opt-in，Ubuntu Wayland 未解（issue #345）；2026-08-11 才建仓、迭代极快（8,500+ commits）但仍属早期，open issues 数百。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jeffton/batty">jeffton/batty</a></summary>
<p>建在 Pi 上的个人助理（39 stars，MIT）：一条永久主线对话，研究/编码/后台/定时任务都从主线分叉、结果回流。最大特点是 Hybrid Memory（OptChat 记忆树）：旧历史批量摘要入树 + 近期原生会话尾巴，请求前缀在 rollover 间保持稳定；自动召回走词法检索并带原文 source ID，可用 memory_zoom 按时间范围下钻原文——记住事而不把全部记录塞进上下文。另有异步 subagent（await/steer/resume）、cron、工作区、codemode/MCP/skills，移动端 PWA（passkey 登录、推送、离线读历史）。学习路线第 2 站。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Crokily/pi-durable-bot">Crokily/pi-durable-bot</a></summary>
<p>Pots：开源版 Grok Bot 式 AI 同事（16 stars，MIT，建在 pi-durable 上）：读全部受邀频道/邮件/事件进本地 SQLite inbox，自己判断什么重要、在自己的电脑上干活。特点：三种唤醒（被 @、自己注意到、定时自查）；未点名消息先过 judge（快速分类器问&#x27;与我有关吗/该回应吗&#x27;，judge 可用 TypeSafe Jev、本地模型或主模型）；routine 的 --run 先跑普通命令、命令自己决定要不要唤醒 bot，没事零模型消耗；子 agent（task 工具，上限 50）结果恰好回传一次、跨崩溃不丢；记忆仿 Claude Code auto-memory（MEMORY.md 索引 + 独立文件 + 每日 dream 整理）；每条外发带 send ID 防崩溃重发。学习路线第 3 站。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/microsoft/Mage">microsoft/Mage</a></summary>
<p>微软 4B 轻量多模态模型家族；Mage-VL-Cowork 是 4B 混合 computer-use agent（GUI+代码+终端单策略），OSWorld-Verified 66.0%，是 VCLI GUI 通道视觉 grounding 的候选「策略脑」（cowork 页 Apache-2.0，主 README 有仅限研究用途声明）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/trycua/cua">trycua/cua</a></summary>
<p>CUA Driver 开源三通道 computer-use 底座（编程/AX/GUI）+ 跨 OS 沙箱、Lume 本地 VM 与 Cua Bench 评测；HCU 的主要基线与实现参照，复现 HCU 形态可拿它做底座。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/pingdotgg/t3code">pingdotgg/t3code</a></summary>
<p>server-first 的 agent harness 控制面：t3 服务进程持有工作区，Web/桌面/手机经认证 RPC 控制本机 CLI agent；编排 v2 是事件溯源引擎（事件+投影+回执+outbox 单事务提交、副作用后置、重试幂等），检查点用隐藏 Git ref；pi 有 RPC 适配（跑用户自己的 pi 安装），dsh/omp 未见；与 Orca 的区别是中心在服务而非桌面 ADE、无协调者扇出编排，官方自述非常早期。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/h4ckf0r0day/obscura">h4ckf0r0day/obscura</a></summary>
<p>从零用 Rust 写的无头浏览器引擎（非 Chromium 封装）：自研渲染引擎（CSS 布局/绘制、截图、PDF、screencast）+ V8 跑 JS + CDP 服务，Puppeteer/Playwright 可当 headless Chrome 的替代，另有 CLI（fetch/serve/scrape）与 MCP 入口；stealth 变体带指纹随机化等反检测与 3,520 域 tracker 拦截，默认拦内网地址防 SSRF。Apache-2.0，官方称开源版不做功能阉割，托管版 Obscura Cloud 在等候名单。厂商自报 30MB 内存/85ms 页面加载（未独立验证）；项目很新（2026-04 建仓，32.6k stars，最新 v0.2.7），自研渲染的长尾 CSS/Web API 与 Chromium 有差距（README 自认）。Cloudflare 称其 agent 浏览器 Kitesurf 的首个原型源于移植 Obscura。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Ephemeral-AI-Lab/layerfs">Ephemeral-AI-Lab/layerfs</a></summary>
<p>给 agent 用的分层文件系统：每个 agent 拿到一个完整可写的工作区，建在共享的已提交历史上、不复制底座；多个 agent 并行工作，改动以去重检查点（checkpoint）提交，之后可 branch / rewind / merge。作者自测（用它造一个 Rust SQLite 引擎：50 个 worktree、2000+ 次 commits、最高 8 个 subagent 并行）：记录 8.7 TB 快照数据，去重后 10 GB 唯一数据，最终磁盘占用仅 2 GB（作者自报，未经第三方复核）。另有配套的 dsh 插件仓库 dsh-layerfs（55 stars）。2.0 在 layerfs_v2_0_0 预览分支，未正式发布，作者称还需约一周 e2e 测试。Rust，MIT，2,751 stars / 155 forks（2026-11-14 核实，2026-08-10 建仓）。与军团 session+worktree+branch 双隔离同构：隔离环境近乎免费 + 快照留痕。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/alibaba/open-code-review">alibaba/open-code-review</a></summary>
<p>阿里开源的代码评审工具（52k stars，Apache-2.0）：确定性 Go 流水线做静态规则（NPE、线程安全、XSS、SQL 注入等多语言规则集）+ LLM agent 做语义评审，再由独立 reflector 做证伪过滤压误报；AACR-Bench 上同模型下 SEM-F1 25.1（Claude Code 11.57），token 用量约 1/9–1/15。另有 delegate 模式可由宿主 agent 自带模型评审；与 VCLI 的 Verifier/评审层直接对口。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/sooperset/mcp-atlassian">sooperset/mcp-atlassian</a></summary>
<p>社区主流的 Atlassian MCP 服务器（6.1k stars，MIT，Python）：把 Jira 与 Confluence 包装成 98 个 MCP 工具（JQL/CQL 搜索、issue 读写与状态流转、页面读写与评论），Cloud 与 Server/Data Center（Jira 8.14+、Confluence 6.0+）都支持；uvx 一行启动，另有 Docker/Helm 与 HTTP 多用户部署，鉴权走 API Token / PAT / OAuth 2.0。与用 Jira 的团队协作时是 agent 进 Jira 的标准通道；用户自己的 issue 管理在 Linear，定位收藏参照。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/antithesishq/bombadil">antithesishq/bombadil</a></summary>
<p>Bombadil（Antithesis 出品，MIT，Rust，2.4k stars）：面向 Web 与终端 UI 的属性式测试（property-based testing）工具——不手写用例，让它自主探索 UI 并按声明的正确性属性（spec）验证，专挖手写测试漏掉的深层 bug；可本地跑、进 CI、也能在 Antithesis 平台内运行。与验证主线对口：gantt 后端已用 fast-check 做属性测试，Bombadil 把同一思路推到 UI 层。</p>
</details>

<details class="repo-entry">
<summary><a href="https://mirasim.ai">Mirasim</a></summary>
<p>多智能体团队工作台（商业闭源产品，无开源仓库，此条为产品条目）：桌面 App 内并排运行 Claude Code、Codex、OpenCode、Kimi Code、DeepSeek Harness、Qwen Code、Pi、Antigravity、ZCode、Grok Build 共 10 个 agent CLI，支持多人会话共享/分叉协作与官方云端常开空间（team spaces），另有手机 App。用自有账号与 API key 免费，平台额度 Go 计划 $1/月起。注意：云空间对中国大陆及港澳网络拒绝连接，本地工作台与手机 App 不受影响。与 T3 Code 同赛道、路线相反：T3 开源自托管、单人控制面；Mirasim 闭源、主打团队协作与云托管。</p>
</details>

<details class="repo-entry">
<summary><a href="https://todos.dev">Todos（todos.dev）</a></summary>
<p>任务驱动的人机协作工作台（商业产品，无公开 GitHub 仓库，此条为产品条目）：作者 ZEN（@supezen）2026-06 起构建，定位「AI 时代超级个体的工作台」，开箱即用的简洁 Harness，让用户专注业务。技术看点在作者公开的接入矩阵：一台工作台驱动 23 个 Coding Agent，按接入方式分四类——Claude Agent SDK、本地 RPC、ACP、stream-json，涵盖 Claude Code、Codex、Copilot、OpenCode、dsh、Gemini CLI、Cursor、Grok Build、Qwen Code、Kiro、Goose 等。与 T3 Code 的 provider 层是同一命题的不同实现，可作对照样本。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/simplexai-labs/linger">simplexai-labs/linger</a></summary>
<p>开源个人 agent，完全跑在本地 PC 上：以模型与 harness 协同设计让大模型在消费级 Mac/PC 上本地运行（官方称 125B 模型可跑在 12GB 显存上），主打主动式 agent、长期记忆与 agent 团队，自我定位是「把 Grok Bot 体验搬到你的电脑上」，本地推理零 token 费、数据不出设备。TypeScript，2026-11-10 建仓，583 stars；许可证为改版 Apache 2.0（附加条款：对外托管服务等情形需另购商业许可），官网 heylinger.com。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zds-xiaoxin/xiaoxin-t3code">zds-xiaoxin/xiaoxin-t3code</a></summary>
<p>T3 星尘版（T3 Stardust）：pingdotgg/t3code 的 fork，重新定位为 macOS 工作台（仅 Apple Silicon），供 Claude Code、Codex 等 agent 使用，经 GitHub Releases 分发。TypeScript/MIT，105 stars，2026-10-06 建仓，2026-11-20 仍在推送。注：仅支持 Apple Silicon，用户的 Intel Mac mini 跑不了；已设事件触发关注（新提交/新 release 才报）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ZJU-REAL/decision-agents">ZJU-REAL/decision-agents</a></summary>
<p>决策模型三角色研究《Actor, Judge, or Teacher?》的代码：同一决策模型当演员、裁判、教师；Jev 作教师时 Qwen2.5-1.5B 在 ALFWorld 上 72.8%→82.9%。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/cloudflare/cloudflared">cloudflare/cloudflared</a></summary>
<p>Cloudflare Tunnel 客户端：把 Mac 上的 gantt 生产实例经 Quick Tunnel 暴露到公网，11-20 已装机验通。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/stripe/forge">stripe/forge</a></summary>
<p>Stripe 官方开源的 coding agent 评估框架 Forge：69 个真实支付集成场景、角色扮演发题、MUST/SHOULD 逐项判分，是 VCLI 验证套件的借鉴模板。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/google/agentmesh">google/agentmesh</a></summary>
<p>Google 开源的 Agent 加密私有网（Go / Apache-2.0）：跨设备、跨网络的 Agent 自动发现与按权限共享 MCP 工具、模型推理；P2P 直连优先、不可达走中继；统一身份、短期凭证、默认拒绝。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Aenvo/MuseLink">Aenvo/MuseLink</a></summary>
<p>让 Muse 连接 Windows 本机的连接器（Tauri 2 + Rust + React 桌面应用）：在用户授权的文件夹/磁盘范围内按文件名搜索、读取、写入本机文件，文件访问按工作区 ACL 隔离；可选开启本机命令执行（默认关），跑在每工作区独立 SID 的写受限沙箱与三档本机审批弹窗之下。公网接入默认走 Tailscale Funnel，也支持 Cloudflare 命名隧道；接入用专用令牌，日志自动脱敏。Rust/MIT，2026-11-24 建仓，58 stars。提醒：新仓未审计，授予 AI 本机文件与命令执行权限属高敏操作，启用前先细看其权限模型与源码。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/herdrdev/herdr">herdrdev/herdr</a></summary>
<p>coding agent 的运行时（自称 the runtime your coding agents live on）：让 Claude Code、Codex 等 agent 在终端窗格中常驻、可观察、可编排。Rust/Apache-2.0，53,117 stars，2026-03 建仓。官方组织另有 herdr-core 与桌面应用 herdr-app（均 Apache-2.0），但官方没有手机端——手机访问靠社区客户端 ovis 与 collie（同批收藏）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/devswha/ovis">devswha/ovis</a></summary>
<p>herdr 的浏览器与手机客户端（社区项目，自称前身为 herdr web UI）：服务跑在 agent 所在的电脑上，手机或任何浏览器连入，即可查看 Claude Code、Codex 等 agent 的实时终端并点按回复，还支持经 SSH 连远程机器与 Web Push 提醒。TypeScript/MIT，2,238 stars，活跃维护。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/AltanS/collie">AltanS/collie</a></summary>
<p>Herdr（及 Rex）的手机端（社区项目）：自托管 PWA，不要账号、不走应用商店，在 Android 与 iPhone 上查看 Claude Code、Codex、OpenCode、pi 的会话，可用文字或语音回复并收推送提醒；Herdr 为完整支持，Rex/tmux/zellij 为实验性。TypeScript/MIT，1,718 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/qybaihe/botark">qybaihe/botark</a></summary>
<p>多平台个人 agent 的统一桌面工作台（Electron + TypeScript）：把 Grok Bot、ChatGPT Dot、Meta Muse、Google Antigravity、Hark、Hermes 六个云端 agent 平台的账号并排跑在一个原生应用里（macOS 含 Intel 版、Windows）。每个账号独立 Chromium 沙箱分区 + 系统钥匙串槽位，可绑独立代理（fail-closed）；多智能体协作室支持 @ 提及交棒（自主圆桌可设轮次上限、[FINAL] 回复封为共识交付物）；本地文件夹白名单 + realpath 校验做上下文注入，MCP 工具每次调用需人批准。TypeScript/MIT，192 stars，2026-11-03 建仓。提醒：其批量导入几十个账号、自动填 OTP 的「账号舰队」功能与各平台服务条款之间属灰色地带，与协作室等正经功能分开看。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/D4Vinci/Scrapling">D4Vinci/Scrapling</a></summary>
<p>Python 网页抓取框架，带 MCP 服务与 Agent Skill；已定为默认静态页面抓取工具并接进 pi 全局 MCP。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/krl-gr/upcomputer">krl-gr/upcomputer</a></summary>
<p>T3 Code 的开源 fork：一个桌面端同时跑 Claude Code、Codex 等多个 coding agent，聊天转任务由后台 worker 执行、可建带长期记忆的 Bot、支持 Tailscale/SSH 远程接续；MIT，370 stars。用户已在 Mac 上试装 core-v0.0.41，作为 bot 方案的参考。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/wangrongding/SuperHive">wangrongding/SuperHive</a></summary>
<p>人 + AI 编程 agent 的开源共享工作台（TypeScript，AGPL-3.0）：把你、队友和多个 coding agent 放进同一个「房间」协作，@ 某个 agent 派活、可设主 agent 分发路由，agent 之间能互相委派；每个 agent 的会话、文件与命令权限留在各自机器上；手机经飞书/微信回 agent 的提问；每次 @ 都能看实时进度、可停可重试，每轮用量与花费有记录。支持 Codex、Claude Code、Copilot、Gemini CLI、pi、dsh 等 20 多种 agent，内置 Bee agent 只需填 API key。桌面 App 或 npm 装 hive，988 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/knapcio/ds41-fast">knapcio/ds41-fast</a></summary>
<p>在 4 台 NVIDIA DGX Spark 上无损跑 DeepSeek-V4.1-Flash-1214 的推理引擎（C++/CUDA，MIT）：无框架，自研 GB10 引擎（sm_121a）+ ConnectX-7 200G RoCE RDMA 直连 + 无损投机解码（BINV=1），Rust 小服务同时提供 OpenAI 与 Anthropic API（含 Claude Code）。单流解码 92.2 tok/s、TTFT 中位 116.9ms，并发 64 流 547.1 tok/s，上下文 1M tokens；RealMark quick 1533.2 分（98.4%，A 级）、qeval 71/75。v0.7.8，195 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/antirez/ds4">antirez/ds4</a></summary>
<p>antirez（Redis 作者）的 DwarfStar：面向消费级硬件的本地推理引擎（C，MIT），专为 DeepSeek V4/V4.1 Flash、Mistral 5、GLM 5.x、Qwen3.8 Flash Next 等少数几个优秀模型优化，非通用 GGUF 运行器，须用项目自产的 GGUF 文件。支持 Metal（Mac 64GB 起，96GB+ 跑 DeepSeek/GLM；小内存可用 SSD 流式加载）、CUDA（DGX Spark 为主，也支持 Ada 等多卡）、ROCm（Strix Halo）。模型加载、提示词渲染、工具调用、KV 状态、HTTP 服务与 coding agent 一体化集成测试。24.7k stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/p-e-w/heretic">p-e-w/heretic</a></summary>
<p>免训练改大模型：用对照示例与打分器在权重空间里消掉指定行为方向，默认去审查（压制拒绝），另可去 slop、去谄媚、改情感取向、缩短回答。社区已在 HF 发布数千个改后模型，第三方对照称消融效果最精准。48.1k stars。注意：作者 2026-11-28 告别，仓库已归档，不再维护。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/anthropics/rattle">anthropics/rattle</a></summary>
<p>Anthropic 的验证优先系统语言（Rust 实现，Apache-2.0）：Rust 式语法 + 依赖类型，函数带 requires/ensures 契约（AnTT 证明助手），验证直达可执行字节；自带已验证 O3 后端与 x86/Linux 形式化模型。演示包括已验证 zlib（比 libdeflate 快 1.5 倍）、已验证编译器、Linux 在模型上启动并跑 GCC/Python/nginx。研究预览，不维护、不收贡献。22.4k stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/NVIDIA/NOCA">NVIDIA/NOCA</a></summary>
<p>NVIDIA 开源计算机使用 agent（Python/Go，Apache-2.0）：从一个终端在隔离目标机上跑桌面、浏览器、终端任务。CLI 建 VM + OpenShell 沙箱，agent 在沙箱内经 HTTPS 控制目标机的屏幕、浏览器与终端；规划、执行、评估可用不同模型，工具审批与执行轨迹全记录。研究导向：沙箱安全控制、规划执行、模型配置对比。1.3k stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/taehnkim/webxtract">taehnkim/webxtract</a></summary>
<p>99KB 的机器学习文章抽取库（JS，MIT）：流式分词器 + 量化树模型，从原始 HTML 里抽标题、作者、发布日期与干净正文，中位约 4.6ms；零运行时依赖，不用 jsdom、不用 LLM，可跑在 Node 20+、Edge worker 与浏览器里。62 个人工审核的未见站点上与 Jev、Cloudflare Clairic 对照评测。249 stars，2026-12-21 刚建仓。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/EricTechPro/super-board">EricTechPro/super-board</a></summary>
<p>Claude Code 自主开发闭环（MIT）：GitHub Project 看板驱动 build → QA → review 循环，一行命令安装；站内有 pstack 技能地图，按 Plan → Design → Build → Test → Deploy → Maintain 六步给最佳实践顺序。929 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/yetone/alma">yetone/alma</a></summary>
<p>AI agent harness 与 herdr 的 GUI 客户端（Go，MIT）：把 Claude Code、Codex、pi agent 都显示为聊天，哪个需要你一目了然，手机上也能回；自带 agent 接各大模型商、skills、MCP、内置浏览器与本地记忆。覆盖 macOS、Windows、Linux、iPhone、Android，手机与桌面间走端到端加密中继。821 stars，2026-12-24 刚公开，尚无正式 release。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/fantasyxxj/aibutler">fantasyxxj/aibutler</a></summary>
<p>给 AI 一个持久人格的 Electron 桌面运行时：命题级图记忆引擎（混合召回、冲突仲裁、代码锚点）+ 引擎层强制的记忆治理（纠错升级梯度、定期 doctor 检查）；Apache-2.0，23 stars，单作者。评估结论：不值得整体采用为平台（主张未验证、与现有记忆系统重复），但三处设计值得 hub 借鉴。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/inclusionAI/Ling-Harness">inclusionAI/Ling-Harness</a></summary>
<p>蚂蚁 inclusionAI 开源的长时程终端 coding agent（MIT，基于 pi 改造）：把长跑纪律写进确定性代码——退化输出自动检测修复、保真压缩（不丢任务锚点）、可选验证环，均为默认开启的内置插件；v1.0.0，99 stars。注意：无内置权限系统，须放容器/沙箱里跑。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ShintoKosei/apple-cross-action">ShintoKosei/apple-cross-action</a></summary>
<p>无 Mac、无 Xcode 的五系统苹果工具链（Python，Apache-2.0）：在 Linux、Windows、WSL2 上交叉编译 macOS、iOS/iPadOS、watchOS、tvOS、visionOS，支持 13 种语言，带纯 Rust 代码签名与 DMG/IPA/PKG 打包、TestFlight 上传。236 stars，2026-12 建仓，仍在更新。</p>
</details>


### 技能与可视化（26）

<details class="repo-entry">
<summary><a href="https://github.com/google-labs-code/stitch-skills">google-labs-code/stitch-skills</a></summary>
<p>Google Labs Agent Skills 合集；stitch-design / stitch-build / stitch-utilities 共 15 个 skill，agent skill 结构范本。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/danyuchn/asd-ste100-skill">danyuchn/asd-ste100-skill</a></summary>
<p>ASD-STE100 英文技术文本歧义消除 skill；MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ythx-101/live-panel-skill">ythx-101/live-panel-skill</a></summary>
<p>live-panel；JSON 配置生成终端风格动态架构图，渲染 mp4 或自包含 HTML；MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/handsomestWei/patent-disclosure-skill">handsomestWei/patent-disclosure-skill</a></summary>
<p>中国专利全流程 Agent Skill（9 个子技能）：专利点挖掘、交底书（发明/实用/外观）、申请文件四件套、著录检索、通俗解读 + Obsidian 私有知识库、专利地图、审查答复辅助、政策简报；约 1.1 万 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/mattpocock/skills">mattpocock/skills</a></summary>
<p>“Skills for Real Engineers”：Matt Pocock 日常工程用的 agent skill 套件（grill-me 需求对齐、tdd、code-review、triage、implement 等），小而可组合；支持 Claude Code/Codex/Copilot/Gemini CLI/Pi/Cursor；约 28.7 万 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zhaoxuya520/reverse-skill">zhaoxuya520/reverse-skill</a></summary>
<p>逆向/授权渗透/安全研究 skill 路由包：agent 遇到 APK、二进制、JS 加密、CTF、渗透目标时自动路由到对应方法论与工具链（jadx/Frida/IDA/Burp 等），45 个模块、175 个回归用例、跨平台 CI；约 4.1 万 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/AgentMemoryRepo/agentmemoryrepo">AgentMemoryRepo/agentmemoryrepo</a></summary>
<p>Agent 记忆的开放规范（Cognition/Devin 团队发布）：记忆是 git 管理的 Markdown 仓库，MEMORY.md 为入口、[[path]] 双链、条目带 [source/added] 元数据；记忆循环 clone→grep→update→push，另有定时 “Dreaming” agent 做合并去重；749 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/limin112/min-skill">limin112/min-skill</a></summary>
<p>作者自用的 Claude Code skill + 命令行工具合集（MIT）：含 freetoken-bots（你装的那个，OpenRouter 免费模型扫描）、explain-video（口播视频流水线）、wechat-publish-template（公众号排版）、handwriting-stand-up、uu-term-bridge（手机接管 Mac iTerm2）；484 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/threerocks/sweety-handdraw-video">threerocks/sweety-handdraw-video</a></summary>
<p>手绘口播视频 Skill：主题/文章自动生成边画边讲的有声视频；Agent 管分镜插画，本地 Python 链管逐笔绘制填色；声音先行、按语义部位绘制、21 套画风；MIT。注意：仅 Mac+Codex 全流程验证，配音要 VoxCPM2/自建服务。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Benson-xie/workbuddy-self-improving-agent">Benson-xie/workbuddy-self-improving-agent</a></summary>
<p>WorkBuddy 跨项目自我进化 Skill：把纠正、偏好、成功/失败经验分层沉淀，项目级→用户级→全局 5 核心文件两级晋升，SessionEnd Hook 自动记录去重；MIT。注意：仅 3 stars 的个人小仓库，WorkBuddy 专用。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/superamped/ai-marketing-skills">superamped/ai-marketing-skills</a></summary>
<p>18 个开源 AI 营销 Skill（Claude Code/Codex/Cursor/OpenCode 通用）：SEO、文案、竞品分析、广告投放等，含帖子提到的 content-repurposer（长文转多平台短内容）；npx skills add 一键装；73 stars，MIT。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></summary>
<p>让 AI agent 像最懒的资深开发一样写代码的 skill（170k stars，MIT）：核心是 YAGNI 阶梯——写代码前先停在第一格成立的台阶（这东西需要存在吗→代码库里已有吗→标准库能做吗→平台原生吗→已装依赖能做吗→能一行写完吗→才写最小实现）；懒但不偷工（信任边界校验、安全、错误处理永不砍），有风险的逻辑留一个小测试；一份 SKILL.md + 20 个 agent 适配器（含 pi-extension）。项目方自测 benchmark：-53% 代码、-45% token、98% 风险逻辑带测试（无 skill 时 68%）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/heydamir/unslop">heydamir/unslop</a></summary>
<p>给 Claude Code/Codex 用的 UI 去 slop skill（4,622 stars，CC-BY-4.0）：把 vibecoded 的 AI 味界面改成有设计感的界面——先审计 slop 迹象（紫色渐变、发光、emoji 标签、喊话式文案、间距不均），从产品本身定设计方向，再按间距→颜色→图标→文案→字体→布局→细节→视觉→动效的顺序逐 pass 修改；先出方向再动工，界面本来就好时会直说只给小修建议。注意：与 pstack 里的 unslop 同名不同物（那个管代码/文本味，这个管 UI 设计）；2026-10-29 才创建。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/obsidianmd/obsidian-skills">obsidianmd/obsidian-skills</a></summary>
<p>Obsidian 官方 Agent Skills 集（原 kepano/obsidian-skills，已转入 obsidianmd 官方组织）：按 Agent Skills 规范写，Claude Code / Codex / OpenCode / Cursor 均可安装；含 7 个技能——obsidian-markdown（Obsidian 风格 Markdown：wikilinks、embeds、callouts、properties）、obsidian-bases（.base 视图/过滤/公式）、json-canvas（.canvas 节点与连线）、obsidian-cli（经 Obsidian CLI 操作 vault 及插件/主题开发）、obsidian-headless（命令行同步与发布 vault）、defuddle（把网页抽成干净 Markdown 省 token）、knap（JSON/CSV 数据套 Markdown 模板批量生成文件）。MIT，51.7k stars（2026-11-12 核实）；与用户自己的 Obsidian vault 工作流直接对口。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/vuejs-ai/skills">vuejs-ai/skills</a></summary>
<p>Vue 3 开发的 Agent Skills 集（社区实验项目，非 Vue 官方组织出品；README 自承技能源自真实 issue、可能有幻觉残留，成熟后拟申请转入 Vue 组织）：含 8 个技能——vue-best-practices（Composition API + TS 最佳实践、常见坑、SSR 与性能）、vue-options-api-best-practices、vue-router-best-practices（Router 4 守卫与路由参数）、vue-pinia-best-practices、vue-testing-best-practices（Vitest / Vue Test Utils / Playwright）、vue-jsx-best-practices、vue-debug-guides（运行时错误、hydration 问题）、create-adaptable-composable（MaybeRef 输入模式的可复用 composable）。装法 npx skills add vuejs-ai/skills，也可走 Claude Code marketplace。MIT，3.3k stars（2026-11-12 核实）。2026-11-12 已装进 Simular Box 供 Codex 与 Claude Code 共用，并已用于 gantt 项目 review。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/GigLaboCom/gpui-kit-grid">GigLaboCom/gpui-kit-grid</a></summary>
<p>GPUI 的数据网格（data grid）组件，基于 gpui-kit 构建：Rust，Apache-2.0，80 stars，2026-11-13 建仓、仍在活跃开发，演示站 gkg.giglabo.com。GPUI 是 Zed 的 GPU 加速 UI 框架，该组件为 gpui-kit 组件生态补上表格/网格能力。与用户 GUI 选型偏好相关（GPUI 是 Tauri 之外的备选路线）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/free-dam-man/cloud-exit-node-deploy">free-dam-man/cloud-exit-node-deploy</a></summary>
<p>以 Skill 包形式发布的「云出口节点部署」工程流程（SKILL.md + 平台矩阵/认证自动化/配置模板三份 references + 验收与二维码两个脚本）：在免绑卡的云沙箱/容器平台上部署 VLESS+WS+TLS（Xray）自用网络出口节点。五步法：平台可用性评估（强制绑卡、人机验证、AUP 明文禁代理即否决）→ 注册登录自动化与 API 凭据获取（Ory/Firebase 套路、从网络响应抓 key）→ 二进制上传与 setsid 进程保活 → 走真实代理链路的端到端验收（generate_204 + 出口 IP 归属，不认 localhost 自测）→ 分享链接 + 二维码 + 实测出口 + 限额说明四件套交付。平台矩阵为实测结论：E2B 可用但单 session 上限 1 小时、须定时重建，Unikraft Cloud 可作长期主力，另约 20 家平台附否决原因。无 license，2026-11-17 建仓，一日内 231 stars/91 forks。边界提醒：其纪律是 AUP 明文禁止即放弃，但免费档跑代理仍有封号风险，按观摩/备用收藏。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/EL4CTEO/fast-anything">EL4CTEO/fast-anything</a></summary>
<p>性能优化工具：「不要用 Rust 重写整个应用，只改慢的那 5%」——给 Python/Node/Ruby 等应用做 profiling，让 coding agent 把热点函数单独移植到 Rust（PyO3/napi-rs FFI），用真实录制的调用验证移植前后行为一致，再可逆地替换进去。以 Claude Code 插件、agent skill 与 MCP server 形态分发（npm/crates 均有包）。Rust/MIT，2026-11-21 建仓，两天 2,057 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Goblinmine/homelab-diagram">Goblinmine/homelab-diagram</a></summary>
<p>把家庭实验室网络画成 r/homelab 风格大图的生成器：读一份 YAML 清单（inventory.yaml），用 Python 渲染 SVG/PNG——从互联网经 ISP 路由器（真实端口）、防火墙到核心交换机，每个交换机端口标 VLAN（高条 untagged、短条 tagged），线宽等于协商速率（10G/2.5G/1G/100M），设备标名称、型号、IP、主机名与系统，还含 Proxmox 主机与 VM/CT、TrueNAS 存储池、DMZ 容器。Python/MIT，1,994 stars，2026-11-07 建仓。作者明示：不是通用工具——内容来自 YAML，但布局坐标在 build.py 里为他自家网络手工排定，套用需改代码；代码由 Claude Code 生成、作者逐版反馈迭代。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/grantwilk/analog-discovery-skills">grantwilk/analog-discovery-skills</a></summary>
<p>让 AI agent 操作 Digilent Analog Discovery（USB 多功能测试仪器）的原子化技能包：约 25 个标准 SKILL.md 技能，只封装官方 WaveForms SDK（dwf，经 ctypes 调用），覆盖示波器、波形发生器、逻辑分析仪、模式发生器、静态 IO、电源、频谱/网络/阻抗分析与 UART/SPI/I2C/CAN 协议解析；入口技能 ad-overview 做总索引。可作 Cursor 插件安装，或把技能文件夹复制/链接进任意 agent 的技能目录。Python/MIT，3 stars，2026-10-10 建仓的个人小项目。提醒：技能会驱动真实硬件输出真实电压，运行前须核对接线。</p>
</details>


<details class="repo-entry">
<summary><a href="https://github.com/ibelick/skills">ibelick/skills</a></summary>
<p>ibelick 的 agent 技能集（14 个，偏 UI 与设计方向）。代表作 extract-taste：把任何视觉参照（网址、图片、视频、App）先实测、再变成一幅品味画布——配色、字体、字号与招牌元素用真实代码重建，让 agent 照着建；另有 improve-ui、baseline-ui、component-canvas 等。MIT，1.8k stars，2026-11-30 建仓。extract-taste 已装本机（三处技能目录软链）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/agnogad/ohmyrust">agnogad/ohmyrust</a></summary>
<p>面向 AI 编程 agent 的 Rust 工具链技能包 + 零依赖 Node CLI：doctor 体检工具链与 RUSTC_WRAPPER 冲突、audit 12 条规则零编译静态扫描、init 生成严格的 clippy.toml / [lints] / deny.toml，另有构建缓存与 target 目录治理的工具矩阵。MIT，237 stars，2026-12-05 建仓。已在本机 virtuoso-cli 上只读试跑：doctor 事实准确、缺工具如实标 degraded；audit 的测试豁免未生效、分数无区分度，只作规则清单参考。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jasonbitsmith/muse-skills">jasonbitsmith/muse-skills</a></summary>
<p>面向 Muse（Meta 的 AI 个人助理）中文用户的 300 条用法合集：每条一个生活痛点加三步说法，点开照着对 Muse 说就能用，覆盖生活日常、工作效率、购物省钱、本土服务、健康等 15 类。注意：内容是自然语言玩法清单，不是可安装的 SKILL.md 技能包；每条都嵌了作者的邀请码，本质是拉新内容。仓库无 LICENSE 文件。1,256 stars，2026-10-05 建仓。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/dontbesilent2025/dbskill">dontbesilent2025/dbskill</a></summary>
<p>dontbesilent 的中文 AI Skills 工具箱，共 38 个 Skill：入口 /dbs 是调度台，按问题选技能、定顺序，能少用就少用。覆盖商业诊断（生意卡点、续费、定价）、同行对标、JTBD、内容选题与标题封面、共鸣与违规风险检查、查 AI 味等。方法来自作者 16,152 条公开推文，蒸馏为 4,176 个知识原子。v4.1.0，11,710 stars，2026-03-20 建仓。许可证为 All Rights Reserved：可装可用，不可二次分发。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/janestreet/agent_skills">janestreet/agent_skills</a></summary>
<p>Jane Street 内部导出的 agent 技能合集（MIT）：每个技能是一个带 SKILL.md 的目录，复制进 agent 的 skills 文件夹即可用，也可把正文粘进聊天当 system prompt。目前只有一个技能：socratic-tutor——把 LLM 变成严格的苏格拉底式家教：先诊断、再画 0–5 级技能地图，一次只问一个问题，间隔复习，最后考核。作者声明不接受改现有技能的 PR。20.3k stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/stablyai/jstack">stablyai/jstack</a></summary>
<p>UI 改动前后对比评审技能（JS，MIT）：agent 把改动前后的截图写成 review.json（id/area/type fix 或 polish/标题/说明/confidence 与 risk + 前后 PNG），再用自带 viewer（serve.mjs 或 serve.py）在本地起对比界面逐项审。Orca 开发时用的内部技能；SKILL.md 本身只有两步，干活的是 viewer/ 下的对比工具。20 stars，2026-12-18 刚建仓。</p>
</details>

### 资源与收藏（23）

<details class="repo-entry">
<summary><a href="https://github.com/hehonghui/awesome-english-ebooks">hehonghui/awesome-english-ebooks</a></summary>
<p>英语外刊杂志免费下载站：经济学人（含音频）、纽约客、大西洋月刊、连线等，epub/mobi/pdf，每周更新；约 3.8 万 stars。与用户每周王海迪英文课的泛读+听力需求契合。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/storytold/wordcraft">storytold/wordcraft</a></summary>
<p>纯 Rust clean-room 重写 Microsoft Word：ribbon、样式、修订追踪、邮件合并，读写 .docx，原生 egui GPU 渲染（无 Electron/Tauri），附 CLI 与 MCP server 可供 agent 驱动；10482 stars，MIT/Apache-2.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/bin456789/reinstall">bin456789/reinstall</a></summary>
<p>一键 VPS 重装脚本：任意方向重装（Linux↔Windows）、DD raw 镜像、Alpine 内存系统、netboot.xyz；支持 20 种 Linux 发行版 + 官方原版 Windows ISO，自动配 IP、VirtIO 驱动；13675 stars，GPL-3.0。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Comfy-Org/ComfyUI">Comfy-Org/ComfyUI</a></summary>
<p>扩散模型的节点图执行引擎，AIGC 本地工作流的事实标准（141k stars，GPL-3.0）：DAG 节点图拼图像/视频/3D/音频生成工作流，工作流存 JSON 可复现、可从生成媒体里读回；执行引擎支持部分重执行（改一节点只重跑受影响子图）、异步队列、智能显存管理与模型 offload，4GB 显存可跑大模型；硬件覆盖 NVIDIA/AMD/Intel/Apple Silicon/昇腾。注意：GPL copyleft，基于它做产品分发要先想清义务；custom nodes 生态质量参差。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/xiaomoBoy/pi-bluebook">xiaomoBoy/pi-bluebook</a></summary>
<p>Pi Coding Agent 中文学习蓝皮书（322 stars，MIT）：非官方社区教程，从安装与第一个可验收任务开始，覆盖 Session、Context、Skill、Extension、Subagent 与长期工作流；14 课 + 8 个可复现实操案例 + Earendil 官方授权译文 14 篇；强调独立验收（不把 agent 自述完成当完成），易变信息标注核验日期；VitePress 站点 pi.xiaomovps.com。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/SoMarkAI/OXR">SoMarkAI/OXR</a></summary>
<p>开源文档解析模型 OXR（1,191 stars，1.3B 参数）：PDF/文档图片 → 带布局坐标的 Markdown/JSON，识别 13 种元素（公式 LaTeX、表格、化学式/结构、代码块等），自称 olmOCR-Bench、OmniDocBench、DocParsingBench 三榜第一、表格解析领先；架构上把最易随领域变化的版式分析模块独立可插拔，阅读顺序并入识别模型；后训练用 RSI（递归自改进）循环针对弱样本迭代、论文未出。注意：许可证为 NOASSERTION 非标准开源许可，本地部署需 NVIDIA 显卡 24GB 起（推荐 48GB），有免费 API 可试。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/wquguru/cicada">wquguru/cicada</a></summary>
<p>知了 Cicada（461 stars，Apache-2.0，Swift/SwiftUI）：macOS 菜单栏应用，给任意会议与直播做实时双语字幕、同声传译和 AI 会议纪要。直接读 Mac 系统声音、本机识别，不往会里塞机器人，对方无感；纪要边听边整理（结论/待办点一下跳回双语原文），按住右⌥说话可经虚拟麦克风把译音送进会里。AI 侧接蚂蚁 Ling（Ling-3.1-flash 做翻译与纪要、Ming 做语音），不填 key 时退回 Google/Apple 本机翻译（纪要不可用）；音频不出本机、无统计无自建服务器。需 macOS 26+ 与 Apple 芯片，2026-11-01 才创建。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Liu-zhongxian/zongzhu-bot">Liu-zhongxian/zongzhu-bot</a></summary>
<p>宗主 Zongzhu Bot（257 stars，MIT）：把 Grok Bot 做成桌面语音终端——基于小智 ESP32 固件/后端，微雪 ESP32-S3 圆屏板负责听和说（会眨眼的眼睛表情、字幕、朗读），电脑上的网关后端做本地离线识别（X-ASR）与分发：放歌暂停等本机命令直接执行，其余派给 Grok Bot（Webhook），回复朗读回来，断线回复不丢、网关页可见每件事的状态。实验功能：给小米智能音箱 Pro 刷 open-xiaoai 补丁固件接入同一后端，双唤醒词（小爱同学照常、喊宗主走自己的 Bot），仅 OH2P/1.62.2 实测过、有变砖风险。固件发布带签名校验。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/starman-tech/mousepods">starman-tech/mousepods</a></summary>
<p>MousePods（89 stars，Apache-2.0，文档 CC BY 4.0）：在 Linux 上把 AirPods 3 的头部追踪做成头部鼠标（uinput 虚拟设备，Wayland/X11）。核心价值是首次公开 Apple RemoteHID 协议（HID over AACP）：AirPods 3 不用 Pro 系列的 SensorDataWX，而是经 RTBuddy 0x800 通道以虚拟 HID 设备暴露传感器，且 Linux 默认 L2CAP MTU 672 下运动传感器不宣告、须用 iOS 的 2582。文档含 8 个 HID 传感设备的完整目录与解码描述符、58 字节运动块的量纲标定（陀螺约 0.122°/s 每 LSB、重力约 1000/g）、采样率实测（最高约 210 Hz）与电源行为；未解码的厂商设备有 4 个，目录中无磁力计。与 Claude 结对逆向、附全过程 journal 与抓包。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/avparkhi/pi-durable-hello">avparkhi/pi-durable-hello</a></summary>
<p>Pi Durable 最小导览（6 stars）：5 个脚本 + 1 个 SQLite 文件讲清 durable agent——每步先原子提交再展示，进程可抛弃、崩溃后从检查点续跑。特点：五课 hello/crash（进程自杀）/resume/twice（requestId 去重）/watch（订阅已提交状态、UI 只是 watcher）；核心规则是工具自声明 replay 策略（safe 才重跑，其余返回 interrupted 让模型决策），并明说 durable 是 checkpointed 而非 exactly-once、外部副作用仍需自己的幂等键。默认用免费假模型 faux，无需 API Key。Pi Durable 学习路线第 1 站。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/cosmyo/ha-pi-durable">cosmyo/ha-pi-durable</a></summary>
<p>Hearth Pi：给 Home Assistant 用的 durable AI agent（11 stars，MIT，实验阶段 0.8.3），Pi Durable 学习路线第 4 站。特点是权限与审批做得极硬：HA 读取按精确实体清单授权（空清单=全拒）、动作默认关闭、开启默认 Ask（逐项人工批准）、提案不可变；下发前先持久化意图，中断的下发记为 unknown 且永不自动重试，未知结果会冻结同实体后续写入直到人工对账，并明说&#x27;服务回执不等于物理设备已验证&#x27;；Code 模式关在独立的非 root、无网络容器里，与 HA 工具完全隔离。本机可跑独立 risk judge（llama.cpp 小模型）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/tianma-if/edgeever">tianma-if/edgeever</a></summary>
<p>AI 原生开源笔记/个人知识库（印象笔记/Obsidian 替代）：整栈跑在 Cloudflare 免费配额内（Workers + R2 附件 + SQLite/WAL 同步算法），两步部署、零服务器成本，数据在自己账户里；Web、桌面三平台、iOS/Android（原生 SwiftUI / Jetpack Compose）、浏览器插件全平台秒级同步；原生 MCP Server（25 个工具）+ 内置 MCP 客户端 + ACP 接入 CLI Agent，定位为 Agent 的长期记忆底座。TypeScript/AGPL-3.0，3.3k stars、1.7k forks（fork 率过半，源于部署成本趋零），2026-06-26 建仓、200+ 个 release，也是 AI 辅助开发独立产品的工程复盘样本（AGENTS.md + docs/changes 约束 AI）。Demo：demo.edgeever.org。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zed-industries/gpui">zed-industries/gpui</a></summary>
<p>Zed 的 GPU 加速 Rust UI 框架 GPUI 的官方独立仓：即时模式与保留模式混合、跨平台（桌面/移动/Web），是 Zed 编辑器的界面底座，官网 gpui.rs、crate 发布在 crates.io。现状提醒：独立仓目前是占位状态——README 只有一句「See you in a few weeks」与官网/crates 链接（2026-11-23 刚更新），框架本体仍在 zed 主仓里开发。用户 GUI 选型中 GPUI 是 Tauri 之外的偏好备选，收藏页已有基于它的组件 gpui-kit-grid。1,072 stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Hut-hzf/ung220z-tool">Hut-hzf/ung220z-tool</a></summary>
<p>光猫（ONT）凭据自查工具箱：纯 Python、零第三方依赖，走 Telnet 通道读取设备配置库，一键提取超级管理员账号、Telnet 密码、PPPoE 宽带账号与 WiFi 密钥。主攻联通九联 UNG220Z（仓库注明是唯一经真机验证的机型），另含 ontkit 多厂商适配包（中兴/烽火/华为/九联）、固件指纹识别与分家族排障建议。Python/MIT，2026-11-15 建仓，5,534 stars。仓库自带声明：仅用于自己的设备找回密码、迁移宽带配置或安全自查。源自 @0xGky 的 X 帖（2026-11-25）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jornlin/mirasim-lan-direct">jornlin/mirasim-lan-direct</a></summary>
<p>Mirasim 生态第三方工具（非官方）：改写 Mirasim 桌面 App，让指定云空间走局域网直连、不再经过 relay.mirasim.ai——修掉官方 App 挡住直连的三处（渲染层强制给云空间注入 gatewayUrl、云目录条目的 e2e 字段为空、CSP 禁掉 ws://），并用稳定 installId 避免每次直连在宿主机上留下重复设备记录。针对的正是 Mirasim 云空间对中国大陆及港澳网络拒绝连接的限制，适用于自己的机器与自己的空间。Python，未声明许可证，2026-11-20 建仓，★0，实验性、未实测。源自 Mirasim 生态周检（2026-11-27）。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/idootop/migpt-next">idootop/migpt-next</a></summary>
<p>不刷机走小米云端 API，让小爱音箱接大模型；Sound Pro L17A 在兼容名单，留 onMessage 钩子可桥接 T3 等 agent；已停更。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/idootop/open-xiaoai">idootop/open-xiaoai</a></summary>
<p>给小爱音箱刷补丁固件、接管麦克风与扬声器；仅支持 LX06 与 OH2P 两款，Sound Pro L17A 不能刷；已归档停更。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/alesha-pro/llm.asm">alesha-pro/llm.asm</a></summary>
<p>纯汇编的裸机 LLM 推理引擎与可启动 OS：x86-64 NASM + 手写 SM86 SASS，零 C、零 libc、零 CUDA；宣称从 UEFI 直启 RTX 3090 跑 Qwen3.5-35B-A3B（Q4_K_M、64K 上下文、194–226 tok/s），内置 NASM 写的 TCP/IP 栈与 OpenAI 兼容 API。00-engine 约 3.7 MB 汇编、体量真实；但性能与全链路均为作者自述，未见独立复现，待核实。MIT，6.3k stars，2026-11-25 建仓。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Rick-newbit/muse-newbit">Rick-newbit/muse-newbit</a></summary>
<p>给 Muse 用的「满血版」配置包：AGENTS.md（核心规则、并行派遣、主动性学习五触发点、记忆流水账整理、隐私防火墙）+ MEMORY.md 模板 + active-learning 与 memory-curator 两个技能，安装走备份→方案→批准→回滚协议。MIT，38 stars，2026-12-09 建仓。评估：与本机现有系统（运行时记忆库、后台自整理、AGENTS.md 实战教训）大面积重复且记忆架构冲突，不整套装，仅借鉴其触发点清单与方法计数两处表述。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jub0t/Concat">jub0t/Concat</a></summary>
<p>开源 CapCut 替代品（Rust，AGPL-3.0）：免费、跨平台、离线优先的非线性视频剪辑器，可自托管；带 MCP 服务，剪辑流程能由 AI agent 驱动做自动化，另含声音克隆、YouTube Shorts 自动化。27.4k stars，当前版本 0.2.14。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/heygen-com/hyperframes">heygen-com/hyperframes</a></summary>
<p>HeyGen 的开源 AI 视频剪辑器（TypeScript，Apache-2.0）：核心理念「Write HTML, render MP4」——用 HTML/CSS/JS + 可 seek 动画做动效视频，确定性渲染成 MP4，不用 React；产出是精确到帧的真实工程，改一处只改一处。为 agent 而生：Claude Code、Codex、Cursor 装 skills 或走 MCP 驱动，另有浏览器 Studio 与桌面 App（免费版）。内置技能覆盖翻拍视频、Remotion 迁移、Figma 转动效、PR walkthrough、docs-to-video。105.9k stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/DeepCybo-PhysAI/360-JEPA">DeepCybo-PhysAI/360-JEPA</a></summary>
<p>全景图上的 JEPA 表征学习（Python，MIT）：把相机倾斜造成的画面变化当作自监督信号，学生看遮住、旋转过的全景图，预测动量教师在另一视角下的表征（按射线对齐，无需深度估计），预测表征而非像素；附 360RepBench（14 条冻结表征评测）与 PanoEnhance-10K。极区分割 mIoU 由 19.72 升至 46.78。1.1k stars。</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/datawhalechina/hello-agents">datawhalechina/hello-agents</a></summary>
<p>Datawhale 系统性智能体学习教程《从零开始构建智能体》（Python，中文）：从基础理论到实际应用，讲 AI Native Agent 的核心原理、经典范式与多智能体构建，附动手实践与共创项目，在线阅读版在 hello-agents.datawhale.cc。约 9.1 万 stars，2025-09 建仓，仍在更新；未声明开源协议。</p>
</details>

## 程序


## 书

（待补充。）
