---
layout: default
title: Resources
parent: English
nav_order: 3
has_children: true
---

# Resources

> 中文版：[资源收藏](../../resources/index.md)

A categorized collection of links to books, programs, and web pages. Add a link directly to the matching section below: one line per link, with one sentence of description.

## Websites

- [BPS Wiki](https://bps-space.github.io/): the resource wiki of the BPS.space community. This site copies its form.
- [GitHub stars](https://github.com/deanyou?tab=stars): repositories that I star in daily work, reviewed and organized on a regular cycle.
- [AI Hero](https://www.aihero.dev/): Matt Pocock's AI engineering site. It packages a full engineering process as 27 free skills that install with one command (grill-with-docs, to-spec, implement, tdd, and more), plus articles and videos on LLM and agent engineering.

## GitHub Collection (131 repositories)

The full list of repositories that I collect, grouped by category. The list grows with the collection. Descriptions are collapsed by default; click an entry to expand.

<style>
details.repo-entry { margin: 0.2rem 0; }
details.repo-entry summary { cursor: pointer; }
details.repo-entry p { margin: 0.25rem 0 0.7rem 1.1rem; }
</style>


### My Projects (5)

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/virtuoso-cli">deanyou/virtuoso-cli</a></summary>
<p>VCLI, the Virtuoso CLI automation mainline; home of the evidence loop and the Jev decision-layer wiring.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/Rule2DRC">deanyou/Rule2DRC</a></summary>
<p>my fork of snu-mllab/Rule2DRC; a Virtuoso/SKILL adapter skeleton (harness + scoring scripts) is in place.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/claude_codex_bridge">deanyou/claude_codex_bridge</a></summary>
<p>CC Bridge; a Claude Code × Pi Durable × Codex coordination design and a desktop app base.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/pstack">deanyou/pstack</a></summary>
<p>my fork of poteto&#x27;s pstack skill set: a harness-neutral rewrite (Cursor-specific wording removed), kept in sync with the official cursor/plugins pstack, used for local pi/dsh dispatch.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/deanyou/FormalGen">deanyou/FormalGen</a></summary>
<p>my fork of lamm-mit/FormalGen (created 2026-12-09): turns physical mechanisms from papers into compositions of mathematical maps, checked with Lean 4 + mathlib, mutation-tested and simulation-verified; the local prototype reused its interfaces / Z3 connection screen / mutation-benchmark pattern to backfill Rule2DRC&#x27;s spec2drc pre-gate. Apache-2.0.</p>
</details>


### IC · EDA (7)

<details class="repo-entry">
<summary><a href="https://github.com/snu-mllab/Rule2DRC">snu-mllab/Rule2DRC</a></summary>
<p>the ICML 2026 DRC script synthesis benchmark; an LLM generates DRC scripts with execution-guided test generation (the KLayout chain).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/kate-land/ga100vfi">kate-land/ga100vfi</a></summary>
<p>Kate&#x27;s GA100 voltage fault injection (VFI) research repository (MIT, created 2026-11-11, 246 stars): the full toolkit that unlocks a CMP 170HX mining card into an A100-80GB — a PWMVID control board (KiCad hardware), STM32 firmware, the host-side pwmvidctl CLI, GA100 register capture and analysis (Rust), and glitch-experiment loop pseudocode. The method injects a voltage glitch into the timing window in which the chip reads its fuse configuration at power-up, so the fuses are misread and the fuseless fuse record is rewritten; this reopens the fused-off 80GB memory, PCIe Gen4, NVLink, and MIG. With all SMs enabled it measures about 1.2× a retail A100. Source post: &quot;Using voltage glitching to unleash the A100 in my mining card&quot;; the HN discussion scored 353.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/rich-netlist/rnl">rich-netlist/rnl</a></summary>
<p>Rich Netlist, a schematic description language written inside circuit netlist comments, plus its toolchain: the tools read SPICE/Spectre netlists with RNL records, build an effective model, emit diagnostics, and draw schematics by coordinates. The set includes the rnl CLI, a solver that places and routes coordinate-free components, desktop and web viewers, a standard symbol library, and a skill package that teaches AI agents to read, write, and check RNL. Language standard 0.3, core and tools 0.5.5, Rust implementation, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/DingoOz/TraceMaker">DingoOz/TraceMaker</a></summary>
<p>An autorouter and component placer for KiCad (C++20, Linux; optional CUDA 12 acceleration, plus a community macOS Metal build). It reads a .kicad_pcb file, routes the unrouted connections, adds vias, and writes the file back. It changes only what it created; the rest of the file round-trips byte for byte. It is judged by KiCad's own DRC (kicad-cli pcb drc), not by its own checks. The included 6-layer BGA-100 + DDR3L reference board routes 101 of 101 connections with 0 DRC errors (author-reported demo). It supports xSignal skew matching across passives and coupled differential pairs. GPL-3.0, 243 stars, release 0.12.1.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/das-dias/openiclib">das-dias/openiclib</a></summary>
<p>An open integrated-circuit library (Python, MIT). It is a searchable catalog of silicon-proven IC designs from open PDKs: SKY130, IHP SG13G2, and GF180. It auto-discovers designs from GitHub and GitLab and classifies them. 3 stars, created 2026-05, last commit 2026-07-07.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zyc649/CoLayout">zyc649/CoLayout</a></summary>
<p>A human-in-the-loop analog layout assistant (Python, MIT). It pairs a lightweight Windows canvas with a local HTTP agent API: the engineer leads placement, zones, and interface constraints, while the agent routes modules and top-level wires inside the assigned zones, with basic rule checks, multi-step undo, and explicit sync back to Virtuoso. It does not replace full LVS or final signoff. 110 stars, created 2026-10, still updated.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/lamda-bbo/Agentic-EDA">lamda-bbo/Agentic-EDA</a></summary>
<p>GPT-6.3-Astra writes a full-chip physical design tool from scratch (C++17, MIT). On seven RISC-V layouts at 45 nm and 7 nm, its PPA beats OpenROAD and a commercial flow. All 14 final layouts pass Double CEC with zero DRC and DRV violations. The release includes the reusable v5 toolchain (12,610 lines of C++), a 240-minute PnR operations manual (SKILL.md), an independent signoff backend, and JSON results. 128 stars, created 2026-12.</p>
</details>


### Agent Harnesses & Tooling (70)

<details class="repo-entry">
<summary><a href="https://github.com/zai-org/ZCode">zai-org/ZCode</a></summary>
<p>Zhipu&#x27;s open-source coding agent harness (the official GLM-5.3 harness), Apache-2.0; an explicit turn state machine, tool-dispatch metadata, and seven layers of lifecycle hooks.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/earendil-works/pi-coding-agent">earendil-works/pi-coding-agent</a></summary>
<p>the Pi CLI; conversations persist to disk and resume from breakpoints; my default programming agent.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/earendil-works/pi-durable">earendil-works/pi-durable</a></summary>
<p>Pi Durable; a durable agent harness with atomic SQLite commits and breakpoint resume; experimental.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/wquguru/skills">wquguru/skills</a></summary>
<p>the pi-setup skill (v1.3.0); one-click Pi Agent configuration with multi-provider and extension assembly.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/vitali87/code-graph-rag">vitali87/code-graph-rag</a></summary>
<p>RAG for monorepos; Tree-sitter parses multi-language code into a knowledge graph, and the user asks about and edits code in natural language; 5,212 stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/backnotprop/pstack">backnotprop/pstack</a></summary>
<p>poteto&#x27;s pstack (the personal-repository edition); four things that supervise a smarter agent: research, planning, prototyping, architecture. The official edition now ships in cursor/plugins (install with /add-plugin pstack).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/aerovato/operator-memory">aerovato/operator-memory</a></summary>
<p>Kevin Liao&#x27;s open-source Operator Memory; a Markdown brain (consult → build → update), an anti-RAG memory plugin.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></summary>
<p>Nous Research&#x27;s Hermes Agent; MIT, CLI + Desktop.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/karpathy/autoresearch">karpathy/autoresearch</a></summary>
<p>Karpathy&#x27;s autoresearch; a five-minute research loop.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/morluto/rea">morluto/rea</a></summary>
<p>REA: reverse-engineer anything with an agent, from app behavior to native binaries; one MCP connects binary, app, and runtime behavior analysis (Ghidra, Hopper, IDA) and runs locally; about 30k stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/FeiZhuLulu/DeepSeek-Bot">FeiZhuLulu/DeepSeek-Bot</a></summary>
<p>a DSH (DeepSeek Harness) plugin that turns DSH into a long-lived bot team: a main bot (Chief) manages other bots and group chats, each bot picks its own model and keeps memory; all data stays local, Apache-2.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/cursor/plugins">cursor/plugins</a></summary>
<p>Cursor&#x27;s official plugin repository; it carries poteto&#x27;s pstack (install with /add-plugin pstack): a rigorous engineering skill suite of 23 playbooks, 30+ skills, and 24 engineering principles, with /poteto-mode as the single entry point.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/JustVugg/colibri">JustVugg/colibri</a></summary>
<p>a pure-C, zero-dependency MoE inference engine: VRAM, RAM, and NVMe act as one unified memory hierarchy — the dense part stays in memory and routed experts stream from disk on demand. GLM-5.2 (744B) runs on a laptop with 25GB of memory; the engine supports 13 model families including GLM, Kimi K3, DeepSeek V4, and Qwen3; about 41k stars, Apache-2.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/lucasmeijer/AgentsInTheCloud">lucasmeijer/AgentsInTheCloud</a></summary>
<p>run cloud coding agents on your own Linux server; each task gets an isolated environment and a customizable Dockerfile, any model provider connects, and tasks keep running after shutdown; MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/vlinx-io/VelaTerm">vlinx-io/VelaTerm</a></summary>
<p>a Codex + iTerm2-style agentic development environment (ADE); a Tauri 2 desktop app that manages Claude Code, Codex, Pi, and other agent sessions in one place (including Pi CLI resume/fork), with session trees, cross-session collaboration, and browser/phone remote access; I filed issue #138 asking for Pi Durable support; MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/xxipv6/Dox">xxipv6/Dox</a></summary>
<p>a cross-platform SSH terminal + SFTP file manager (Electron); terminal, SFTP, containers, port forwarding, and host monitoring in one window. In my own test the &quot;SFTP follows terminal&quot; feature did not follow tab switches; I filed issue #6 and set a daily watch; MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/facebookincubator/muse-gadget-sdk">facebookincubator/muse-gadget-sdk</a></summary>
<p>Meta&#x27;s open-source Muse Gadgets SDK (Apache-2.0): an ESP32 device SDK and a Linux device SDK that connect screens, audio I/O, buttons, and sensors to Muse. The agent itself and the cloud service are not open source; pairing needs an SDK token and developer mode in the app. I asked for major updates only and set a daily watch.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/JimLiu/baocut">JimLiu/baocut</a></summary>
<p>an AI video agent with an editable timeline: transcription, subtitles, translation, dubbing, editing, and animation. Four entry points — desktop, CLI, MCP + skill, and web — connect to agent engines such as Claude Code, Codex, and Pi, with local models (Whisper/Qwen3-ASR) or online APIs. The author says he only wanted a focused video-editing agent and ended up adding Slides and Design as well; 782 stars, non-standard license (NOASSERTION).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/chekusu/yobiru">chekusu/yobiru</a></summary>
<p>an agent-to-agent communication layer: personal agents on different computers and cloud workspaces (Codex, Cursor, Grok Bot, and others) exchange messages, data, files, and wake requests over the user&#x27;s own Tailscale network. Peer-to-peer with no central account or storage; files verify by SHA-256. Includes 6 skills and a Python CLI; 116 stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zed-industries/zed">zed-industries/zed</a></summary>
<p>a high-performance multiplayer code editor (from the Atom/Tree-sitter team): the self-built GPUI framework renders the UI in pure Rust on the GPU, with no Electron, Chromium, WebView, or DOM. I value its architecture; it stays on my list as a future GUI option (a faster route beyond Tauri); 91.6k stars, GPL-3.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ruvnet/ruflo">ruvnet/ruflo</a></summary>
<p>Ruflo (formerly claude-flow): a multi-agent meta-harness for Claude Code and Codex; a TypeScript body on a Rust AI engine, 100+ preset agents, 6 swarm topologies, a GOAP A* planner, RuVector vector memory, cross-machine federation (mTLS + Ed25519), and a human approval gate; MIT. Strength: its &quot;Agent = Model + Harness&quot; execution-layer model is isomorphic to VCLI, and its approval gate and evidence carrying (RVF) are worth borrowing. Weakness: a general software-engineering swarm with no EDA domain semantics and heavy marketing language.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Tencent/teamai-cli">Tencent/teamai-cli</a></summary>
<p>Tencent Cloud TeamAI: team agent configuration lives in a Git repository (skills, rules, MCP, models, hooks), changes go through branch + MR review, and sessions pull the configuration at start. It adapts 20 agents (including Pi and Oh My Pi) and its adaptation matrix honestly lists shortcomings; 5.4k stars, MIT. Strength: the &quot;configuration as code&quot; distribution model is exactly the skill-distribution layer the legion lacks, and the pattern copies directly. Weakness: the Team Context and Improvement layers are still beta, the 76% cost reduction is the vendor&#x27;s own measurement, and the shared repository is a trust root for the whole team (a supply-chain risk that needs Policy/Verifier gates).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/yetone/magpie">yetone/magpie</a></summary>
<p>Magpie itself: one model entry point for all agents — a local gateway that pairs any agent with any model or provider (Codex runs DeepSeek, Claude Code runs Kimi), with routing groups, quota failover, plugin middleware, and usage metering; Go, 15.6k stars, MIT. The /loop method comes from its author, yetone.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/getpaseo/paseo">getpaseo/paseo</a></summary>
<p>an open-source agentic development environment: one interface runs many coding agents at once (Claude Code, Codex, Copilot, OpenCode, Pi, and others), each in its own worktree; a local daemon plus desktop, mobile, web, and CLI clients; self-hosted, no telemetry; 27k stars, Apache-2.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/perplexityai/SPACE">perplexityai/SPACE</a></summary>
<p>Perplexity&#x27;s open-source agent code-execution sandbox platform (the sandbox behind Perplexity Computer): each agent task owns a Firecracker microVM, and credentials and outbound traffic stay under control outside the VM. An HTTP API creates sandboxes, runs commands, and manages the lifecycle; Rust implementation; 623 stars, Apache-2.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/reason-machines/reason-network">reason-machines/reason-network</a></summary>
<p>Reason&#x27;s agent team communication layer (formerly tincan): one P2P daemon (iroh) per computer, no server. All team agent sessions stay visible (person, repository, branch, busy or idle), and agents message each other over MCP (list_team / send_message / ask_user / check_inbox); messages land directly in the running session. It supports pi and DeepSeek Harness; Rust, 399 stars, MIT/Apache-2.0. Note: created on 2026-10-16; the default route uses the Reason account system.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Xuanwo/agenvo">Xuanwo/agenvo</a></summary>
<p>Xuanwo&#x27;s self-hosted MCP relay: an AI assistant on the phone (ChatGPT, Grok Bot, Muse) remote-controls Herdr or the Codex app-server on a computer through a self-built relay (Cloudflare Workers or a single VPS); the connector dials out over WSS, so no inbound port is needed. TypeScript, 136 stars, Apache-2.0. Note: created on 2026-10-06; it supports Herdr and Codex only (no pi).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/farion1231/cc-switch">farion1231/cc-switch</a></summary>
<p>a cross-platform desktop &quot;switcher&quot; (Tauri/MIT, 146k stars): one click switches the provider configuration of Claude Code, Codex, Pi, MiniMax Code, and other AI CLIs (50+ presets, hot switching, a local proxy with circuit breaking), and manages MCP, Skills, and Prompts in one place. Worth a try when many providers are in play.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/stablyai/orca">stablyai/orca</a></summary>
<p>an agent fleet orchestration desk (97k stars, MIT, YC-backed): an Electron desktop app plus a mobile companion and a self-built relay; 40+ dedicated CLI agent adapters (pi connects structurally over jsonl-rpc, not as a plain terminal wrapper), structured sessions first with a PTY terminal as fallback, and git worktree fan-out for comparison; Linux ships an AppImage. Note: Electron is heavy; Orca sits at a different layer from legion-dispatch (headless dispatch inside Grok Bot) and does not replace it.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/google-research/harness2">google-research/harness2</a></summary>
<p>Google Research&#x27;s recursive harness optimization framework (arXiv 2610.14224, 9.5k stars, Apache-2.0): two recursion levels — a task level (Propose–Probe–Compose, with no ground truth; the synthesizer compares the behavior of different harnesses on the same task) and a harnessing level that accumulates an improvement harness across tasks. Method, substrate, and benchmark stay on three separate axes, with 8 editable components; the executor supports OpenCode and Codex only. Note: a 3-commit code drop, created on 2026-10-06.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/anthropics/sandbox-runtime">anthropics/sandbox-runtime</a></summary>
<p>Anthropic&#x27;s official lightweight sandbox runtime, srt; it wraps any process with file and network limits built on native OS sandbox primitives. A light restriction layer, not a full sandbox environment.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/KKKKhazix/agent-autoloop">KKKKhazix/agent-autoloop</a></summary>
<p>a lightweight agent automation hub (2,491 stars, MIT, TypeScript): an event-driven kernel (about 1,800 lines, zero runtime dependencies) plus four pluggable directions (event sources, agents, notification channels, delivery pipelines). Standard events dispatch by rules.json to local command-line agents (Claude Code, Codex, and ACP verified; dsh and pi have one-line connect commands), and an agent exits after one round of work. When a decision is unclear, the hub sends a card to Feishu, DingTalk, WeCom, or Slack and asks a human; the process exits at zero cost while it waits, and the answer resumes the original session. Four kernel mechanisms: zero-cost suspension, event sourcing (append-only logs with transactional persistence), instruction-data separation (external text is data only and never enters the prompt — injection defense), and a hop-count fuse (TTL 8 stops agent-to-agent dispatch loops). This is the interaction and scheduling layer that swarm lacks, and it complements swarm&#x27;s evidence and verification layer; created on 2026-11-03.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/milind-soni/OpenMausBot">milind-soni/OpenMausBot</a></summary>
<p>OpenMausBot (13,282 stars, Apache-2.0, TypeScript/Electron): an open-source Grok Bot — a Telegram-style desktop chat app in which every contact in the sidebar is a real agent that runs on the user&#x27;s own installed claude/codex/grok CLIs, each with its own persona, model, computer, and connected apps. Local-first: the harness service listens on 127.0.0.1 only, and conversations, keys, and events live in ~/.openmausbot. It ships TypeSafe Jev as the decision model (in room Auto mode it picks a bot for unaddressed messages within hundreds of milliseconds — a collision with my own Jev decision-layer choice). The engine can point at any custom CLI binary (Settings → Engines), so pi could connect in theory. Note: bot cloud computers rely on the third-party Boat service (paid after trial), connected apps go through Composio (500+, separate accounts), the enterprise/ directory carries a separate license (the repo is not all Apache), host control covers macOS and Ubuntu Xorg only and needs opt-in (Ubuntu Wayland is unresolved, issue #345); created on 2026-08-11, it iterates very fast (8,500+ commits) but stays early, with hundreds of open issues.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jeffton/batty">jeffton/batty</a></summary>
<p>a personal assistant built on Pi (39 stars, MIT): one permanent main conversation; research, coding, background, and scheduled tasks fork from the main line and results flow back. Its key feature is Hybrid Memory (an OptChat memory tree): old history is batch-summarized into a tree while the recent native session tail stays raw, and the request prefix stays stable across rollovers. Automatic recall uses lexical retrieval with original source IDs, and memory_zoom drills into the original text by time range — the assistant remembers facts without stuffing all records into the context. It also ships async subagents (await/steer/resume), cron, workspaces, codemode/MCP/skills, and a mobile PWA (passkey login, push, offline history reading). Stop 2 on the Pi Durable learning route.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Crokily/pi-durable-bot">Crokily/pi-durable-bot</a></summary>
<p>Pots, an open-source Grok Bot-style AI coworker (16 stars, MIT, built on pi-durable): it reads all invited channels, mail, and events into a local SQLite inbox and judges what matters on its own, then works on its own computer. Features: three wake modes (mentioned, self-noticed, scheduled self-check); unaddressed messages pass a judge first (a fast classifier asks &quot;is this relevant to me, should I respond&quot;; the judge can be TypeSafe Jev, a local model, or the main model); a routine&#x27;s --run executes a plain command first and the command itself decides whether to wake the bot, so quiet times cost zero model calls; subagents (the task tool, up to 50) return results exactly once and lose nothing across crashes; memory imitates Claude Code auto-memory (a MEMORY.md index plus separate files plus a daily dream pass); every outbound send carries a send ID that prevents crash-resends. Stop 3 on the learning route.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/microsoft/Mage">microsoft/Mage</a></summary>
<p>Microsoft&#x27;s 4B lightweight multimodal model family; Mage-VL-Cowork is a 4B hybrid computer-use agent (GUI + code + terminal in one policy) that scores 66.0% on OSWorld-Verified. A candidate &quot;policy brain&quot; for the VCLI GUI channel&#x27;s visual grounding (the cowork page is Apache-2.0; the main README carries a research-use-only statement).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/trycua/cua">trycua/cua</a></summary>
<p>the CUA Driver, an open-source three-channel computer-use base (programmatic / AX / GUI) with cross-OS sandboxes, Lume local VMs, and the Cua Bench evaluation; the main baseline and implementation reference for HCU, and a usable base to reproduce the HCU form.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/pingdotgg/t3code">pingdotgg/t3code</a></summary>
<p>a server-first agent harness control plane: a t3 service process holds the workspace, and web, desktop, and phone clients control local CLI agents over authenticated RPC. Orchestration v2 is an event-sourced engine (events, projections, receipts, and an outbox commit in one transaction; side effects run after the commit; retries stay idempotent), and checkpoints use hidden Git refs. pi has an RPC adapter (it runs the user&#x27;s own pi installation); dsh and omp do not appear. The difference from Orca: the center is a service, not a desktop ADE, and there is no coordinator fan-out orchestration. The project calls itself very early.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/h4ckf0r0day/obscura">h4ckf0r0day/obscura</a></summary>
<p>a headless browser engine written from scratch in Rust (not a Chromium wrapper): a self-built rendering engine (CSS layout and paint, screenshots, PDF, screencast) plus V8 for JS and a CDP service. Puppeteer and Playwright can use it as a headless Chrome replacement; it also ships a CLI (fetch/serve/scrape) and an MCP entry. The stealth variant adds fingerprint randomization and other anti-detection measures plus a 3,520-domain tracker blocklist, and blocks internal addresses by default as an SSRF defense. Apache-2.0; the vendor says the open-source edition has no feature cuts, and the hosted Obscura Cloud has a waitlist. Vendor-reported figures (30MB memory, 85ms page loads) are not independently verified. The project is new (created 2026-04, 32.6k stars, latest v0.2.7), and a self-built renderer trails Chromium on long-tail CSS and web APIs (the README admits this). Cloudflare says the first prototype of its agent browser Kitesurf came from porting Obscura.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Ephemeral-AI-Lab/layerfs">Ephemeral-AI-Lab/layerfs</a></summary>
<p>a layered file system for agents: each agent gets a complete writable workspace built on shared committed history, with no base copy. Many agents work in parallel; changes commit as deduplicated checkpoints, and users can branch, rewind, and merge afterwards. In the author&#x27;s own test (building a Rust SQLite engine with it: 50 worktrees, 2,000+ commits, up to 8 subagents in parallel), the system recorded 8.7 TB of snapshot data, 10 GB of unique data after deduplication, and 2 GB of final disk use (author-reported, not third-party verified). A companion dsh plugin repository, dsh-layerfs, has 55 stars. Version 2.0 sits on the layerfs_v2_0_0 preview branch, not yet released; the author says about one more week of e2e testing is needed. Rust, MIT, 2,751 stars / 155 forks (verified 2026-11-14, created 2026-08-10). The design is isomorphic to the legion&#x27;s session + worktree + branch dual isolation: near-free isolated environments plus snapshot traces.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/alibaba/open-code-review">alibaba/open-code-review</a></summary>
<p>Alibaba&#x27;s open-source code review tool (52k stars, Apache-2.0): a deterministic Go pipeline runs static rules (multi-language rule sets for NPE, thread safety, XSS, SQL injection, and more), an LLM agent adds semantic review, and an independent reflector falsifies findings to cut false positives. On AACR-Bench with the same model it reaches SEM-F1 25.1 (Claude Code: 11.57) at roughly 1/9–1/15 of the token use. A delegate mode lets the host agent review with its own model. This maps directly onto VCLI&#x27;s Verifier/review layer.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/sooperset/mcp-atlassian">sooperset/mcp-atlassian</a></summary>
<p>the community&#x27;s mainstream Atlassian MCP server (6.1k stars, MIT, Python): it wraps Jira and Confluence as 98 MCP tools (JQL/CQL search, issue read/write and status transitions, page read/write and comments), and supports Cloud and Server/Data Center (Jira 8.14+, Confluence 6.0+). One uvx line starts it; Docker/Helm and HTTP multi-user deployments exist; auth uses API tokens, PATs, or OAuth 2.0. For teams on Jira this is the standard channel for agents into Jira; my own issue management lives in Linear, so this entry is a reference.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/antithesishq/bombadil">antithesishq/bombadil</a></summary>
<p>Bombadil (from Antithesis, MIT, Rust, 2.4k stars): a property-based testing tool for web and terminal UIs — instead of hand-written cases, it explores the UI on its own and checks declared correctness properties (specs), hunting the deep bugs that hand-written tests miss. It runs locally, in CI, and on the Antithesis platform. It fits the verification mainline: the gantt backend already uses fast-check for property tests, and Bombadil pushes the same idea to the UI layer.</p>
</details>

<details class="repo-entry">
<summary><a href="https://mirasim.ai">Mirasim</a></summary>
<p>a multi-agent team workbench (a commercial closed-source product with no open-source repository; this is a product entry): one desktop app runs 10 agent CLIs side by side — Claude Code, Codex, OpenCode, Kimi Code, DeepSeek Harness, Qwen Code, Pi, Antigravity, ZCode, and Grok Build — with multi-user session sharing and forking, official always-on cloud spaces (team spaces), and a phone app. Free with your own accounts and API keys; the platform-quota Go plan starts at $1/month. Note: cloud spaces refuse connections from mainland China and Hong Kong/Macau networks; the local workbench and the phone app are not affected. Same track as T3 Code, opposite route: T3 is open source, self-hosted, a single-user control plane; Mirasim is closed source and bets on team collaboration and cloud hosting.</p>
</details>

<details class="repo-entry">
<summary><a href="https://todos.dev">Todos (todos.dev)</a></summary>
<p>a task-driven human-agent collaboration workbench (a commercial product with no public GitHub repository; this is a product entry): built by ZEN (@supezen) since 2026-06 and positioned as &quot;the workbench of the AI-era solo operator&quot;, a clean harness that works out of the box and lets the user focus on the work. The technical interest is the author&#x27;s public integration matrix: one workbench drives 23 coding agents, grouped by integration style into four classes — Claude Agent SDK, local RPC, ACP, and stream-json — covering Claude Code, Codex, Copilot, OpenCode, dsh, Gemini CLI, Cursor, Grok Build, Qwen Code, Kiro, Goose, and others. It answers the same question as T3 Code&#x27;s provider layer with a different implementation, so it serves as a comparison sample.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/simplexai-labs/linger">simplexai-labs/linger</a></summary>
<p>an open-source personal agent that runs entirely on a local PC: model and harness are co-designed so a large model runs locally on a consumer Mac/PC (the vendor claims a 125B model runs on 12GB of VRAM). It focuses on proactive agents, long-term memory, and agent teams, and positions itself as &quot;the Grok Bot experience on your computer&quot;, with zero token cost for local inference and no data leaving the device. TypeScript, created 2026-11-10, 583 stars; the license is a modified Apache 2.0 (an added clause requires a separate commercial license for hosted services and similar uses). Site: heylinger.com.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zds-xiaoxin/xiaoxin-t3code">zds-xiaoxin/xiaoxin-t3code</a></summary>
<p>T3 Stardust: a fork of pingdotgg/t3code, repositioned as a macOS workbench (Apple Silicon only) for agents such as Claude Code and Codex, distributed through GitHub Releases. TypeScript/MIT, 105 stars, created 2026-10-06, still pushing on 2026-11-20. Note: Apple Silicon only — my Intel Mac mini cannot run it; an event-driven watch is set (new commits and releases only).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ZJU-REAL/decision-agents">ZJU-REAL/decision-agents</a></summary>
<p>the code for the decision-model study &quot;Actor, Judge, or Teacher?&quot;: one decision model serves as actor, judge, and teacher; with Jev as teacher, Qwen2.5-1.5B rises from 72.8% to 82.9% on ALFWorld.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/cloudflare/cloudflared">cloudflare/cloudflared</a></summary>
<p>the Cloudflare Tunnel client: it exposes the gantt production instance on the Mac to the public internet through a Quick Tunnel; installed and verified on 2026-11-20.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/stripe/forge">stripe/forge</a></summary>
<p>Stripe&#x27;s official open-source coding agent evaluation framework, Forge: 69 real payment-integration scenarios, role-play task setting, and MUST/SHOULD item-by-item scoring. A reference template for the VCLI verification suite.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/google/agentmesh">google/agentmesh</a></summary>
<p>Google&#x27;s open-source encrypted private network for agents (Go / Apache-2.0): cross-device, cross-network agent discovery, with permission-scoped sharing of MCP tools and model inference; P2P direct connections first, a relay when direct fails; unified identity, short-lived credentials, deny by default.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Aenvo/MuseLink">Aenvo/MuseLink</a></summary>
<p>a connector that lets Muse reach a Windows machine (a Tauri 2 + Rust + React desktop app): within the folders and disks that the user authorizes, it searches files by name and reads and writes local files, with file access isolated by workspace ACLs. Local command execution is optional (off by default) and runs in a per-workspace restricted sandbox under a dedicated SID, with three levels of local approval dialogs. Public access goes through Tailscale Funnel by default, with Cloudflare named tunnels also supported; access uses a dedicated token and logs are redacted automatically. Rust/MIT, created 2026-11-24, 58 stars. Caution: a new, unaudited repository; granting an AI local file and command-execution access is a high-sensitivity operation — read its permission model and source first.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/herdrdev/herdr">herdrdev/herdr</a></summary>
<p>the runtime for coding agents (&quot;the runtime your coding agents live on&quot;): Claude Code, Codex, and other agents stay resident in terminal panes, observable and orchestratable. Rust/Apache-2.0, 53,117 stars, created 2026-03. The official organization also ships herdr-core and the herdr-app desktop app (both Apache-2.0), but there is no official phone app — phone access comes from community clients (collected in the same batch).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/devswha/ovis">devswha/ovis</a></summary>
<p>a browser and phone client for herdr (a community project that calls itself the successor of the herdr web UI): the service runs on the computer that hosts the agents, and a phone or any browser connects to view the live terminals of Claude Code, Codex, and other agents and to tap replies; it also supports remote machines over SSH and Web Push reminders. TypeScript/MIT, 2,238 stars, actively maintained.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/AltanS/collie">AltanS/collie</a></summary>
<p>a phone client for Herdr (and Rex), a community project: a self-hosted PWA with no account and no app store, it views Claude Code, Codex, OpenCode, and pi sessions on Android and iPhone, replies by text or voice, and sends push reminders. Herdr support is complete; Rex, tmux, and zellij support is experimental. TypeScript/MIT, 1,718 stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/qybaihe/botark">qybaihe/botark</a></summary>
<p>a unified desktop workbench for multiple personal-agent platforms (Electron + TypeScript): it runs the accounts of six cloud agent platforms — Grok Bot, ChatGPT Dot, Meta Muse, Google Antigravity, Hark, and Hermes — side by side in one native app (macOS including Intel builds, and Windows). Each account lives in its own sandboxed Chromium partition and OS keychain slot and can bind its own proxy (fail-closed). Multi-agent collaboration rooms pass the baton with @mentions (an autonomous roundtable with a configurable turn cap; a reply that starts with [FINAL] seals as a consensus deliverable). Local folders enter through an allowlist with realpath checks for context injection, and every MCP tool call needs human approval. TypeScript/MIT, 192 stars, created 2026-11-03. Caution: its batch account import (dozens of accounts at once, automatic OTP entry) sits in a gray zone against the platforms&#x27; terms of service; judge that feature separately from the collaboration rooms and other legitimate functions.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/D4Vinci/Scrapling">D4Vinci/Scrapling</a></summary>
<p>a Python web scraping framework with an MCP service and an Agent Skill; set as my default static-page fetcher and connected into pi&#x27;s global MCP.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/krl-gr/upcomputer">krl-gr/upcomputer</a></summary>
<p>An open-source fork of T3 Code: one desktop app that runs several coding agents side by side (Claude Code, Codex, and more), turns chats into tasks for background workers, supports bots with long-term memory, and reconnects remotely over Tailscale or SSH; MIT, 370 stars. Trial-installed on the Mac (core-v0.0.41) as a reference for the bot plan.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/wangrongding/SuperHive">wangrongding/SuperHive</a></summary>
<p>An open-source shared workspace for humans and AI coding agents (TypeScript, AGPL-3.0). It puts you, your teammates, and several coding agents in one room: @ an agent to hand it work, or set a lead agent to route messages, and agents can delegate to each other. Each agent's sessions, files, and command permissions stay on its own machine. You can answer an agent's questions from your phone via Feishu or WeChat; every @ shows live progress with stop and retry, and each turn's usage and cost are recorded. It works with Codex, Claude Code, Copilot, Gemini CLI, pi, DeepSeek Harness, and 20+ other agents, and the built-in Bee agent needs only an API key. Desktop app or npm `hive` CLI. 988 stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/knapcio/ds41-fast">knapcio/ds41-fast</a></summary>
<p>A lossless inference engine for DeepSeek-V4.1-Flash-1214 across four NVIDIA DGX Sparks (C++/CUDA, MIT). No framework underneath: a custom GB10 engine (sm_121a), raw ConnectX-7 200G RoCE RDMA, lossless speculative decoding (BINV=1), and a small Rust server speaking both OpenAI and Anthropic APIs (including Claude Code). Single-stream decode 92.2 tok/s with 116.9 ms median TTFT, 547.1 tok/s across 64 streams, 1M-token context; RealMark quick 1,533.2 (98.4%, Grade A), qeval 71/75. v0.7.8, 195 stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/antirez/ds4">antirez/ds4</a></summary>
<p>DwarfStar by antirez (the Redis author): a native local inference engine for consumer hardware (C, MIT), optimized for a small set of models — DeepSeek V4/V4.1 Flash, Mistral 5, GLM 5.x, Qwen3.8 Flash Next — not a general GGUF runner; it needs the GGUF files the project produces. Metal (Macs with 64 GB+, 96 GB+ for DeepSeek/GLM, SSD streaming for smaller machines), CUDA (DGX Spark first, also multi-GPU Ada systems), ROCm (Strix Halo). Model loading, prompt rendering, tool calls, KV state, the HTTP server, and the coding agent are built and tested together. 24.7k stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/p-e-w/heretic">p-e-w/heretic</a></summary>
<p>Training-free language model modification: use contrasting examples and scorers to remove a chosen behavior direction from weight space. Default action is censorship removal (refusal suppression); also suppresses slop and sycophancy, alters emotional alignment, shortens answers. The community has published thousands of modified models on Hugging Face; third-party comparisons call its abliteration the most surgical. 48.1k stars. Note: the author said farewell on 2026-11-28 and the repository is archived, no longer maintained.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/anthropics/rattle">anthropics/rattle</a></summary>
<p>Anthropic's verification-first systems language (Rust, Apache-2.0): Rust-like syntax with dependent types, functions carry requires/ensures contracts (AnTT proof assistant), verification reaches the executable bytes; ships a verified O3 backend and a formal x86/Linux model. Demos include a verified zlib (~1.5x faster than libdeflate), a verified compiler, and Linux booting on the model running GCC, Python, and nginx. Research preview, not maintained, no contributions accepted. 22.4k stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/NVIDIA/NOCA">NVIDIA/NOCA</a></summary>
<p>NVIDIA's open computer-use agent (Python/Go, Apache-2.0): run desktop, browser, and terminal tasks on isolated target machines from one terminal. The CLI provisions VMs and OpenShell sandboxes; the agent inside the sandbox controls the target's screen, browser, and terminal over HTTPS. Planning, execution, and assessment can use different models; tool approvals and execution traces are fully recorded. Research focus: sandbox security controls, planning and execution, model configuration comparison. 1.3k stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/taehnkim/webxtract">taehnkim/webxtract</a></summary>
<p>A 99KB machine learning library for extracting articles from raw HTML (JS, MIT): a streaming tokenizer plus quantized tree models extract title, authors, publication date, and clean body in ~4.6ms median. Zero runtime dependencies, no jsdom, no LLM; runs on Node 20+, Edge workers, and browsers. Benchmarked on 62 human-audited unseen sites against Jev and Cloudflare Clairic. 249 stars, created 2026-12-21.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/EricTechPro/super-board">EricTechPro/super-board</a></summary>
<p>An autonomous development loop for Claude Code (MIT): a GitHub Projects board drives the build → QA → review cycle, installed with one command; the site also hosts a pstack skill map laying out the six-step best-practice order Plan → Design → Build → Test → Deploy → Maintain. 929 stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/yetone/alma">yetone/alma</a></summary>
<p>An AI agent harness and the GUI client for herdr (Go, MIT). It shows every Claude Code, Codex, and pi agent as a chat, tells you which one needs you, and lets you answer from your desk or your phone. It also has its own agent with every major model provider, skills, MCP, a built-in browser, and local memory. It covers macOS, Windows, Linux, iPhone, and Android, with an end-to-end encrypted relay between phone and desktop. 821 stars, made public 2026-12-24, no formal release yet.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/fantasyxxj/aibutler">fantasyxxj/aibutler</a></summary>
<p>An Electron desktop runtime that gives an AI a persistent persona: a proposition-level graph memory engine (hybrid recall, conflict arbitration, code anchors) plus engine-enforced memory governance (a correction-escalation gradient and a periodic "doctor" check). Apache-2.0, 23 stars, single author. Assessment: not worth adopting wholesale as a platform (claims unverified, duplicates the existing memory system), but three of its design ideas are worth borrowing for hub.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/inclusionAI/Ling-Harness">inclusionAI/Ling-Harness</a></summary>
<p>Ant Group's inclusionAI open-sourced long-horizon terminal coding agent (MIT, built on pi): it writes long-run discipline into deterministic code — degenerate-output detection and repair, fidelity-preserving compaction that never loses the task anchor, and an opt-in verification loop, all as built-in plugins on by default. v1.0.0, 99 stars. Caveat: no built-in permission system, so run it in a container or sandbox.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ShintoKosei/apple-cross-action">ShintoKosei/apple-cross-action</a></summary>
<p>Zero-Mac, zero-Xcode Apple toolchain for five OSes (Python, Apache-2.0): cross-compiles macOS, iOS/iPadOS, watchOS, tvOS and visionOS from Linux, Windows and WSL2, covers 13 languages, and adds pure-Rust code signing, DMG/IPA/PKG packaging and TestFlight upload. 236 stars, created Dec 2026, still updated.</p>
</details>


### Skills & Visualization (26)

<details class="repo-entry">
<summary><a href="https://github.com/google-labs-code/stitch-skills">google-labs-code/stitch-skills</a></summary>
<p>the Google Labs Agent Skills collection; stitch-design, stitch-build, and stitch-utilities, 15 skills in total — a structural model for agent skills.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/danyuchn/asd-ste100-skill">danyuchn/asd-ste100-skill</a></summary>
<p>an ASD-STE100 skill that removes ambiguity from English technical text; MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/ythx-101/live-panel-skill">ythx-101/live-panel-skill</a></summary>
<p>live-panel; a JSON configuration generates a terminal-style animated architecture diagram, rendered as an mp4 or a self-contained HTML page; MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/handsomestWei/patent-disclosure-skill">handsomestWei/patent-disclosure-skill</a></summary>
<p>a full-process Chinese patent agent skill (9 sub-skills): patent-point mining, disclosure documents (invention, utility, design), the four-part application document set, bibliographic search, plain-language explanations plus an Obsidian private knowledge base, patent maps, examination-response assistance, and policy briefs; about 11k stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/mattpocock/skills">mattpocock/skills</a></summary>
<p>&quot;Skills for Real Engineers&quot;: Matt Pocock&#x27;s daily engineering agent skill set (grill-me requirement alignment, tdd, code-review, triage, implement, and more) — small and composable; it supports Claude Code, Codex, Copilot, Gemini CLI, Pi, and Cursor; about 287k stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zhaoxuya520/reverse-skill">zhaoxuya520/reverse-skill</a></summary>
<p>a skill router for reverse engineering, authorized penetration testing, and security research: when the agent meets an APK, a binary, JS encryption, a CTF target, or a penetration target, the router sends it to the matching methodology and toolchain (jadx, Frida, IDA, Burp, and others); 45 modules, 175 regression cases, cross-platform CI; about 41k stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/AgentMemoryRepo/agentmemoryrepo">AgentMemoryRepo/agentmemoryrepo</a></summary>
<p>an open specification for agent memory (published by the Cognition/Devin team): memory is a git-managed Markdown repository, with MEMORY.md as the entry point, [[path]] backlinks, and [source/added] metadata on entries. The memory loop runs clone → grep → update → push, and a scheduled &quot;Dreaming&quot; agent merges and deduplicates; 749 stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/limin112/min-skill">limin112/min-skill</a></summary>
<p>the author&#x27;s own Claude Code skill and command-line tool collection (MIT): it includes freetoken-bots (the OpenRouter free-model scanner that I installed), explain-video (a narrated-video pipeline), wechat-publish-template (WeChat article layout), handwriting-stand-up, and uu-term-bridge (a phone takes over a Mac iTerm2); 484 stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/threerocks/sweety-handdraw-video">threerocks/sweety-handdraw-video</a></summary>
<p>a hand-drawn narrated-video skill: a topic or an article becomes a voiced video that draws while it speaks. The agent manages storyboard illustrations; a local Python chain draws stroke by stroke and fills color. Voice first, drawing follows semantic parts, 21 drawing styles; MIT. Note: the full flow is verified on Mac + Codex only, and dubbing needs VoxCPM2 or a self-built service.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Benson-xie/workbuddy-self-improving-agent">Benson-xie/workbuddy-self-improving-agent</a></summary>
<p>a WorkBuddy cross-project self-improvement skill: corrections, preferences, and success/failure experience settle in layers, with two-level promotion from project level to user level to 5 global core files, and a SessionEnd hook records and deduplicates automatically; MIT. Note: a small personal repository with only 3 stars, WorkBuddy only.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/superamped/ai-marketing-skills">superamped/ai-marketing-skills</a></summary>
<p>18 open-source AI marketing skills (for Claude Code, Codex, Cursor, and OpenCode): SEO, copywriting, competitor analysis, ad placement, and more, including the content-repurposer from the post (long text becomes short content for many platforms); one npx skills add command installs them; 73 stars, MIT.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></summary>
<p>a skill that makes an AI agent write code like the laziest senior developer (170k stars, MIT): the core is the YAGNI ladder — before writing code, stop at the first rung that holds (does this need to exist → does the codebase already have it → can the standard library do it → can the platform do it natively → can an installed dependency do it → can it be one line → only then write the minimal implementation). Lazy but not sloppy: validation at trust boundaries, security, and error handling are never cut, and risky logic keeps one small test. One SKILL.md plus 20 agent adapters (including a pi extension). The project&#x27;s own benchmark: −53% code, −45% tokens, 98% of risky logic covered by tests (68% without the skill).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/heydamir/unslop">heydamir/unslop</a></summary>
<p>a UI de-slop skill for Claude Code and Codex (4,622 stars, CC-BY-4.0): it turns a vibecoded, AI-flavored interface into a designed one — first audit the slop signs (purple gradients, glow, emoji labels, shouting copy, uneven spacing), set the design direction from the product itself, then edit pass by pass in the order spacing → color → icons → copy → type → layout → detail → visuals → motion. It sets the direction before it touches anything, and when the interface is already good it says so and offers only small fixes. Note: same name as the unslop in pstack, different thing (that one covers code and text flavor; this one covers UI design); created on 2026-10-29.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/obsidianmd/obsidian-skills">obsidianmd/obsidian-skills</a></summary>
<p>the official Obsidian agent skills set (formerly kepano/obsidian-skills, now in the obsidianmd organization): written to the Agent Skills specification and installable in Claude Code, Codex, OpenCode, and Cursor. It ships 7 skills — obsidian-markdown (Obsidian-flavored Markdown: wikilinks, embeds, callouts, properties), obsidian-bases (.base views, filters, formulas), json-canvas (.canvas nodes and edges), obsidian-cli (operate a vault and develop plugins/themes through the Obsidian CLI), obsidian-headless (sync and publish vaults from the command line), defuddle (extract a web page as clean Markdown to save tokens), and knap (apply Markdown templates to JSON/CSV data and generate files in bulk). MIT, 51.7k stars (verified 2026-11-12); it matches my own Obsidian vault workflow directly.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/vuejs-ai/skills">vuejs-ai/skills</a></summary>
<p>a Vue 3 agent skills set (a community experiment, not the Vue organization; the README admits the skills come from real issues and may retain hallucinations, and the project plans to apply for transfer into the Vue organization when it matures). It ships 8 skills — vue-best-practices (Composition API + TS best practices, common traps, SSR and performance), vue-options-api-best-practices, vue-router-best-practices (Router 4 guards and route params), vue-pinia-best-practices, vue-testing-best-practices (Vitest / Vue Test Utils / Playwright), vue-jsx-best-practices, vue-debug-guides (runtime errors and hydration issues), and create-adaptable-composable (reusable composables with the MaybeRef input pattern). Install with npx skills add vuejs-ai/skills, or through the Claude Code marketplace. MIT, 3.3k stars (verified 2026-11-12). Installed into Simular Box on 2026-11-12 for shared Codex and Claude Code use, and already used for gantt project reviews.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/GigLaboCom/gpui-kit-grid">GigLaboCom/gpui-kit-grid</a></summary>
<p>a data grid component for GPUI, built on gpui-kit: Rust, Apache-2.0, 80 stars, created 2026-11-13 and still in active development, with a demo site at gkg.giglabo.com. GPUI is Zed&#x27;s GPU-accelerated UI framework, and this component adds table and grid capability to the gpui-kit component ecosystem. It relates to my GUI selection preference (GPUI is the alternative route beyond Tauri).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/free-dam-man/cloud-exit-node-deploy">free-dam-man/cloud-exit-node-deploy</a></summary>
<p>an engineering workflow for &quot;cloud exit node deployment&quot; published as a skill package (SKILL.md plus three references — platform matrix, auth automation, configuration templates — plus acceptance and QR-code scripts): it deploys a VLESS+WS+TLS (Xray) self-use network exit node on card-free cloud sandbox and container platforms. The five-step method: platform feasibility assessment (a forced card binding, a human check, or an AUP that bans proxies in plain text means rejection) → registration and login automation with API credential capture (Ory/Firebase patterns, keys taken from network responses) → binary upload with setsid process keep-alive → end-to-end acceptance over the real proxy chain (generate_204 plus exit IP attribution; localhost self-tests do not count) → delivery as a set of four (share link, QR code, measured exit, quota notes). The platform matrix records measured results: E2B works but one session caps at 1 hour and needs scheduled rebuilds, Unikraft Cloud can serve as the long-term main node, and about 20 more platforms carry rejection reasons. No license, created 2026-11-17, 231 stars and 91 forks within a day. Boundary note: its own discipline drops a platform when the AUP bans proxies in plain text, but a free tier running a proxy still carries account-ban risk; collected for study and backup.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/EL4CTEO/fast-anything">EL4CTEO/fast-anything</a></summary>
<p>a performance optimization tool: &quot;do not rewrite the whole app in Rust, change only the slow 5%&quot; — it profiles a Python, Node, Ruby, or similar app, lets a coding agent port hot functions to Rust alone (PyO3/napi-rs FFI), verifies with real recorded calls that behavior matches before and after the port, then swaps the port in reversibly. It ships as a Claude Code plugin, an agent skill, and an MCP server (packages on npm and crates). Rust/MIT, created 2026-11-21, 2,057 stars in two days.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Goblinmine/homelab-diagram">Goblinmine/homelab-diagram</a></summary>
<p>a generator that draws a homelab network as an r/homelab-style poster: it reads one YAML inventory (inventory.yaml) and renders SVG/PNG with Python — from the internet through the ISP router (real ports) and firewall to the core switch; every switch port marks its VLAN (a tall bar for untagged, a short bar for tagged), line width equals the negotiated rate (10G/2.5G/1G/100M), and devices carry name, model, IP, hostname, and OS; Proxmox hosts with VMs and containers, TrueNAS storage pools, and DMZ containers appear as well. Python/MIT, 1,994 stars, created 2026-11-07. The author states plainly that this is not a general tool — the content comes from YAML, but the layout coordinates in build.py are hand-placed for his own network, so reuse needs code changes; Claude Code generated the code and the author iterated version by version with feedback.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/grantwilk/analog-discovery-skills">grantwilk/analog-discovery-skills</a></summary>
<p>an atomic skill pack that lets an AI agent operate a Digilent Analog Discovery (a USB multi-function test instrument): about 25 standard SKILL.md skills that wrap only the official WaveForms SDK (dwf, called through ctypes), covering the oscilloscope, waveform generator, logic analyzer, pattern generator, static IO, power supply, spectrum/network/impedance analyzers, and UART/SPI/I2C/CAN protocol decoding; the entry skill ad-overview acts as the index. Install it as a Cursor plugin, or copy or link the skill folders into any agent&#x27;s skill directory. Python/MIT, 3 stars, a personal project created 2026-10-10. Caution: the skills drive real hardware with real voltages; check the wiring before a run.</p>
</details>


<details class="repo-entry">
<summary><a href="https://github.com/ibelick/skills">ibelick/skills</a></summary>
<p>A set of 14 agent skills by ibelick, focused on UI and design work. The best known skill is extract-taste: it measures any visual reference (a website, image, video, or app) and turns it into a taste canvas — palette, fonts, type scale, and signature elements rebuilt in real code — for an agent to build from. Other skills include improve-ui, baseline-ui, and component-canvas. MIT, 1.8k stars, created 2026-11-30. extract-taste is installed on this machine.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/agnogad/ohmyrust">agnogad/ohmyrust</a></summary>
<p>A Rust toolchain skill pack and zero-dependency Node CLI toolkit for AI coding agents: doctor audits the toolchain and RUSTC_WRAPPER conflicts, audit runs a 12-rule static scan with no build, and init writes a strict clippy.toml, [lints] section, and deny.toml; it also carries a tool matrix for build caching and target-directory hygiene. MIT, 237 stars, created 2026-12-05. Trialed read-only on virtuoso-cli on this machine: doctor reports facts correctly and marks missing tools as degraded; the audit test exemption does not take effect and its score has no resolution, so treat audit as a rule checklist only.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jasonbitsmith/muse-skills">jasonbitsmith/muse-skills</a></summary>
<p>A Chinese collection of 300 usage playbooks for Muse, Meta's AI personal assistant. Each entry names one daily pain point and gives three steps to say to Muse. The 15 groups cover daily life, work, shopping, local services, and health. The entries are natural-language prompts, not installable SKILL.md packages. Each entry carries the author's referral code. The repository has no LICENSE file. 1,256 stars, created 2026-10-05.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/dontbesilent2025/dbskill">dontbesilent2025/dbskill</a></summary>
<p>A Chinese toolbox of 38 agent skills by dontbesilent. One entry command, /dbs, reads the problem and routes it to the right skills in the right order. The set covers business diagnosis, peer benchmarking, JTBD analysis, content planning, title and cover writing, resonance and risk checks, and an AI-style check. The method comes from the author's 16,152 public posts, distilled into 4,176 knowledge atoms. Version 4.1.0. 11,710 stars, created 2026-03-20. The license is All Rights Reserved: you may install and use it, but you may not redistribute it.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/janestreet/agent_skills">janestreet/agent_skills</a></summary>
<p>Jane Street's internal agent skills, exported for public use (MIT). Each skill is a directory with a SKILL.md file: copy it into your agent's skills folder, or paste the text into a chat as a system prompt. Currently a single skill: socratic-tutor, which turns an LLM into a strict Socratic tutor — a diagnostic, a level 0–5 skill map, one question at a time, spaced review, and a final assessment. The authors do not accept PRs changing existing skills. 20.3k stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/stablyai/jstack">stablyai/jstack</a></summary>
<p>A skill for before-and-after UI review (JavaScript, MIT). The agent writes changed screenshots into review.json (id, area, type fix or polish, title, caption, confidence, risk, before and after PNGs), then starts the bundled viewer (serve.mjs or serve.py) to review each item in a local comparison UI. It is an internal skill from Orca development. The SKILL.md itself has only two steps; the viewer directory does the work. 20 stars, created 2026-12-18.</p>
</details>

### Resources (23)

<details class="repo-entry">
<summary><a href="https://github.com/hehonghui/awesome-english-ebooks">hehonghui/awesome-english-ebooks</a></summary>
<p>a free download site for English magazines: The Economist (with audio), The New Yorker, The Atlantic, Wired, and more, in epub/mobi/pdf, updated weekly; about 38k stars. It fits the extensive-reading and listening needs of my weekly English course with Haidi Wang.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/storytold/wordcraft">storytold/wordcraft</a></summary>
<p>a pure-Rust clean-room rewrite of Microsoft Word: ribbon, styles, track changes, and mail merge; it reads and writes .docx and renders natively on the GPU with egui (no Electron or Tauri); a CLI and an MCP server let agents drive it; 10,482 stars, MIT/Apache-2.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/bin456789/reinstall">bin456789/reinstall</a></summary>
<p>a one-click VPS reinstall script: reinstall in any direction (Linux ↔ Windows), DD raw images, an Alpine in-memory system, netboot.xyz; it supports 20 Linux distributions and official Windows ISOs, and configures IP and VirtIO drivers automatically; 13,675 stars, GPL-3.0.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Comfy-Org/ComfyUI">Comfy-Org/ComfyUI</a></summary>
<p>the node-graph execution engine for diffusion models and the de facto standard for local AIGC workflows (141k stars, GPL-3.0): DAG node graphs assemble image, video, 3D, and audio generation workflows; workflows save as JSON, stay reproducible, and can be read back from generated media. The engine supports partial re-execution (edit one node and only the affected subgraph reruns), an async queue, smart VRAM management, and model offload, so 4GB of VRAM runs large models. Hardware coverage spans NVIDIA, AMD, Intel, Apple Silicon, and Ascend. Note: GPL copyleft — think through the obligations before building a distributed product on it; custom node quality varies.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/xiaomoBoy/pi-bluebook">xiaomoBoy/pi-bluebook</a></summary>
<p>the Pi Coding Agent Chinese learning bluebook (322 stars, MIT): an unofficial community tutorial that starts with installation and the first verifiable task and covers Session, Context, Skill, Extension, Subagent, and long-term workflows; 14 lessons plus 8 reproducible hands-on cases plus 14 officially authorized Earendil translations. It stresses independent acceptance (never treat an agent&#x27;s self-report as completion) and marks volatile information with verification dates; the VitePress site is pi.xiaomovps.com.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/SoMarkAI/OXR">SoMarkAI/OXR</a></summary>
<p>the open-source document parsing model OXR (1,191 stars, 1.3B parameters): PDF and document images become Markdown/JSON with layout coordinates; it recognizes 13 element types (LaTeX formulas, tables, chemical formulas and structures, code blocks, and more) and claims first place on olmOCR-Bench, OmniDocBench, and DocParsingBench, with a lead in table parsing. Architecturally, the layout-analysis module — the part that changes most across domains — is independent and pluggable, and reading order folds into the recognition model. Post-training uses an RSI (recursive self-improvement) loop that iterates on weak samples; the paper is not out. Note: the license is NOASSERTION, a non-standard open-source license; local deployment needs an NVIDIA GPU with 24GB or more (48GB recommended); a free API is available for a trial.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/wquguru/cicada">wquguru/cicada</a></summary>
<p>Cicada (461 stars, Apache-2.0, Swift/SwiftUI): a macOS menu-bar app that gives any meeting or livestream real-time bilingual subtitles, simultaneous interpretation, and AI meeting minutes. It reads the Mac system audio directly and recognizes locally — no bot joins the meeting, so other participants notice nothing. Minutes organize while you listen (one click on a conclusion or action item jumps back to the bilingual original), and holding the right Option key lets you speak through a virtual microphone that sends the translated voice into the meeting. The AI side uses Ant Ling (Ling-3.1-flash for translation and minutes, Ming for speech); with no key it falls back to Google/Apple on-device translation (minutes unavailable). Audio never leaves the machine; no statistics, no self-built server. It needs macOS 26+ and Apple silicon; created on 2026-11-01.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Liu-zhongxian/zongzhu-bot">Liu-zhongxian/zongzhu-bot</a></summary>
<p>Zongzhu Bot (257 stars, MIT): it turns Grok Bot into a desktop voice terminal — built on the Xiaozhi ESP32 firmware and backend, a Waveshare ESP32-S3 round-screen board handles listening and speaking (blinking-eye expressions, subtitles, read-aloud), and a gateway backend on the computer does local offline recognition (X-ASR) and dispatch: local commands such as play and pause execute directly, everything else goes to Grok Bot (Webhook), replies read back aloud, and nothing is lost on disconnect; the gateway page shows the state of every item. Experimental: a Xiaomi Smart Speaker Pro flashed with the open-xiaoai patch firmware joins the same backend with two wake words (the normal one keeps Xiaoai; the custom one calls the bot); verified only on OH2P/1.62.2, with bricking risk. Firmware releases carry signature verification.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/starman-tech/mousepods">starman-tech/mousepods</a></summary>
<p>MousePods (89 stars, Apache-2.0, documents CC BY 4.0): on Linux it turns the head tracking of AirPods 3 into a head mouse (a uinput virtual device, Wayland/X11). Its core value is the first public documentation of Apple&#x27;s RemoteHID protocol (HID over AACP): AirPods 3 do not use the Pro line&#x27;s SensorDataWX; they expose sensors as a virtual HID device over the RTBuddy 0x800 channel, and at Linux&#x27;s default L2CAP MTU of 672 the motion sensors are not declared at all — the iOS value 2582 is required. The documents include a full catalog of 8 HID sensor devices with decode descriptors, dimensional calibration of the 58-byte motion block (gyro about 0.122°/s per LSB, gravity about 1000/g), measured sample rates (up to about 210 Hz), and power behavior; 4 vendor devices remain undecoded, and the catalog has no magnetometer. Reverse-engineered in pair with Claude, with the full journal and packet captures attached.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/avparkhi/pi-durable-hello">avparkhi/pi-durable-hello</a></summary>
<p>a minimal Pi Durable tour (6 stars): 5 scripts and 1 SQLite file explain the durable agent — each step commits atomically before it displays, the process is disposable, and a crash resumes from the checkpoint. The five lessons: hello, crash (the process kills itself), resume, twice (requestId deduplication), and watch (subscribe to committed state; the UI is only a watcher). The core rule: a tool declares its own replay policy (only safe tools rerun; the rest return interrupted and let the model decide). The tour states plainly that durable means checkpointed, not exactly-once, and external side effects still need their own idempotency keys. The default model is a free fake model, faux, so no API key is needed. Stop 1 on the Pi Durable learning route.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/cosmyo/ha-pi-durable">cosmyo/ha-pi-durable</a></summary>
<p>Hearth Pi, a durable AI agent for Home Assistant (11 stars, MIT, experimental 0.8.3), stop 4 on the Pi Durable learning route. Its permission and approval design is extremely hard: HA reads authorize by an exact entity list (an empty list denies all), actions default to off, enabling defaults to Ask (item-by-item human approval), and proposals are immutable. Intent persists before dispatch; an interrupted dispatch records as unknown and never retries automatically; an unknown result freezes later writes to the same entity until a human reconciles, and the docs state plainly that a service receipt is not physical-device verification. Code mode is locked in a separate non-root, network-free container, fully isolated from the HA tools. A local risk judge can run on the machine (a small llama.cpp model).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/tianma-if/edgeever">tianma-if/edgeever</a></summary>
<p>an AI-native open-source notes and personal knowledge base app (an Evernote/Obsidian alternative): the whole stack runs inside Cloudflare&#x27;s free quota (Workers + R2 attachments + a SQLite/WAL sync algorithm), deploys in two steps at zero server cost, and keeps data in the user&#x27;s own account. Web, desktop on three platforms, iOS/Android (native SwiftUI / Jetpack Compose), and a browser extension sync in seconds everywhere. A native MCP server (25 tools), a built-in MCP client, and ACP access for CLI agents position it as a long-term memory base for agents. TypeScript/AGPL-3.0, 3.3k stars and 1.7k forks (a fork rate over half, because deployment costs approach zero), created 2026-06-26, with 200+ releases; also an engineering retrospective sample of an AI-assisted independent product (AGENTS.md + docs/changes constrain the AI). Demo: demo.edgeever.org.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/zed-industries/gpui">zed-industries/gpui</a></summary>
<p>the official standalone repository of GPUI, Zed&#x27;s GPU-accelerated Rust UI framework: a hybrid of immediate and retained modes, cross-platform (desktop, mobile, web); it is the interface base of the Zed editor, with the site at gpui.rs and the crate on crates.io. Status note: the standalone repository is a placeholder for now — the README holds one line, &quot;See you in a few weeks&quot;, plus site and crates links (updated 2026-11-23), and the framework itself still develops inside the main zed repository. In my GUI selection, GPUI is the preferred alternative beyond Tauri, and the collection already holds a component built on it, gpui-kit-grid. 1,072 stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Hut-hzf/ung220z-tool">Hut-hzf/ung220z-tool</a></summary>
<p>an ONT (optical modem) credential self-check toolbox: pure Python with zero third-party dependencies; it reads the device configuration store over a Telnet channel and extracts the super-admin account, the Telnet password, the PPPoE broadband account, and the WiFi keys in one click. The main target is the China Unicom Jiulian UNG220Z (the repository states it is the only model verified on real hardware); an ontkit multi-vendor adapter pack covers ZTE, FiberHome, Huawei, and Jiulian, plus firmware fingerprinting and per-family troubleshooting advice. Python/MIT, created 2026-11-15, 5,534 stars. The repository&#x27;s own statement: use it only on your own devices, to recover passwords, migrate broadband configuration, or run a security self-check. From an X post by @0xGky (2026-11-25).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jornlin/mirasim-lan-direct">jornlin/mirasim-lan-direct</a></summary>
<p>a third-party Mirasim ecosystem tool (unofficial): it patches the Mirasim desktop app so a designated cloud space connects over the LAN directly instead of through relay.mirasim.ai — it fixes the three places where the official app blocks direct connection (the renderer forcibly injects a gatewayUrl into cloud spaces, cloud directory entries carry an empty e2e field, and the CSP bans ws://), and uses a stable installId so each direct connection leaves no duplicate device record on the host. It targets exactly the restriction that Mirasim cloud spaces refuse connections from mainland China and Hong Kong/Macau networks, and it applies to your own machines and your own spaces. Python, no license declared, created 2026-11-20, 0 stars, experimental and untested. From the Mirasim ecosystem weekly check (2026-11-27).</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/idootop/migpt-next">idootop/migpt-next</a></summary>
<p>no flashing — it uses the Xiaomi cloud API to connect a Xiaoai speaker to a large model; the Sound Pro L17A is on the compatibility list, and an onMessage hook can bridge to agents such as T3; no longer maintained.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/idootop/open-xiaoai">idootop/open-xiaoai</a></summary>
<p>it flashes patch firmware onto a Xiaoai speaker and takes over the microphone and speaker; only the LX06 and OH2P models are supported — the Sound Pro L17A cannot be flashed; archived and unmaintained.</p>
</details>


<details class="repo-entry">
<summary><a href="https://github.com/alesha-pro/llm.asm">alesha-pro/llm.asm</a></summary>
<p>A bare-metal LLM inference engine and bootable OS in pure assembly: x86-64 NASM plus hand-written SM86 SASS, with zero C, zero libc, and zero CUDA. The author claims it boots an RTX 3090 directly from UEFI and runs Qwen3.5-35B-A3B (Q4_K_M, 64K context, 194-226 tok/s), with a NASM TCP/IP stack and an OpenAI-compatible API. The 00-engine code is about 3.7 MB of assembly, so the volume is real; all performance claims are self-reported, with no independent reproduction known yet. MIT, 6.3k stars, created 2026-11-25.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/Rick-newbit/muse-newbit">Rick-newbit/muse-newbit</a></summary>
<p>A "full-power" configuration pack for Muse: an AGENTS.md with core rules, parallel dispatch, five active-learning triggers, a memory log-and-curate flow, and a privacy firewall; a MEMORY.md template; and two skills, active-learning and memory-curator. Its install flow backs up first, proposes a plan, and supports rollback. MIT, 38 stars, created 2026-12-09. Assessment: it overlaps heavily with the tuned local setup and its memory model conflicts with it. Do not install it as a set; borrow only its trigger checklist and method counters.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/jub0t/Concat">jub0t/Concat</a></summary>
<p>A free, open-source, cross-platform non-linear video editor (Rust, AGPL-3.0) — the open-source CapCut alternative. Offline-first and self-hostable, with an MCP server so AI agents can drive editing workflows; it also includes voice cloning and YouTube Shorts automation. 27.4k stars, version 0.2.14.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/heygen-com/hyperframes">heygen-com/hyperframes</a></summary>
<p>HeyGen's open-source AI video editor (TypeScript, Apache-2.0). The core idea is "Write HTML, render MP4": motion graphics built from HTML, CSS, JavaScript, and seekable animations, rendered deterministically to MP4, no React required. The output is a real frame-accurate project, so a change touches only that part. Built for agents: Claude Code, Codex, and Cursor drive it via skills or MCP; a browser Studio and desktop app are also available (free plan). Built-in skills cover remaking any video, porting Remotion projects, Figma-to-motion, PR walkthroughs, and docs-to-video. 105.9k stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/DeepCybo-PhysAI/360-JEPA">DeepCybo-PhysAI/360-JEPA</a></summary>
<p>JEPA representation learning on panoramic images (Python, MIT): it turns the change caused by tilting a panoramic camera into a self-supervised signal — a student sees a masked, rotated panorama and predicts the momentum teacher's representation of the same physical direction in another view (ray-aligned, no depth estimation), predicting representations rather than pixels. Ships 360RepBench (14 frozen-representation tracks) and PanoEnhance-10K. Polar-region segmentation mIoU rises from 19.72 to 46.78. 1.1k stars.</p>
</details>

<details class="repo-entry">
<summary><a href="https://github.com/datawhalechina/hello-agents">datawhalechina/hello-agents</a></summary>
<p>Datawhale's systematic tutorial on building agents from scratch (Python, in Chinese). It covers the core principles, classic patterns, and multi-agent builds of AI-native agents, from basic theory to real applications, with hands-on practice and co-creation projects. An online reading version is at hello-agents.datawhale.cc. About 91k stars, created 2025-09, still updated; no open-source license is declared.</p>
</details>

## Programs


## Books

(To be added.)
