<div align="center">

# AgentHUD Lite

**A streamlined desktop HUD & cross-agent MCP workbench focused on the 5 core AI coding agent families: GPT (Codex), Gemini (Antigravity), Claude, DeepSeek, and Qoder.**

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6)](#build-from-source)
[![Stack](https://img.shields.io/badge/Stack-Rust%20%7C%20Tauri%202%20%7C%20React%20%7C%20MCP-F97316)](#architecture)
[![Profile](https://img.shields.io/badge/Core%20Agents-GPT%20%C2%B7%20Gemini%20%C2%B7%20Claude%20%C2%B7%20DS%20%C2%B7%20Qoder-10B981)](#core-5-agent-families)
[![Upstream](https://img.shields.io/badge/Upstream-agent--hud--open%20v0.7.5-6366F1)](https://github.com/jazzenchen/agent-hud-open)
[![License](https://img.shields.io/badge/License-Apache--2.0-F59E0B)](LICENSE)

[简体中文](README.md) · **English** · [Agent Profile Guide](docs/AGENTS_PROFILE.md) · [Derivative Notice](NOTICE)

> Built upon **[jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)** (`v0.7.5`, Apache-2.0).
> AgentHUD Lite narrows the default 36-agent surface down to 5 core agent families at the Rust registry level, applies low-overhead desktop rendering defaults, and keeps all upstream agent modules gated behind `--features full-agents` so any agent can be re-enabled on demand.

</div>

---

## Core 5 Agent Families

| Family | Client IDs | Coverage |
| :--- | :--- | :--- |
| **GPT (OpenAI)** | `codex` | Codex CLI & Codex Desktop |
| **Gemini (Google)** | `antigravity` | Antigravity Desktop / IDE / `agy` CLI |
| **Claude (Anthropic)** | `claude` | Claude Code CLI & Claude Desktop |
| **DeepSeek** | `deepseek` | DeepSeek Harness & DeepSeek API |
| **Qoder (Alibaba)** | `qoder`, `qoder-cn`, `qoder-work` | Qoder / Qoder CN / Qoder Work |
| **Custom Relays** | `relays` | Third-party OpenAI/Claude API relay balance tracking |

## Slimming & Performance Summary

| Registry / Surface | Upstream (`v0.7.5`) | AgentHUD Lite (Default) | Delta |
| :--- | :---: | :---: | :---: |
| Client discovery & ingestion (`agent::ALL`) | 36 | **7** (5 families) | **-80.6%** |
| Brand & engine descriptors (`brand::ALL`) | 36 | **7** (5 families) | **-80.6%** |
| Quota & balance pollers (`agent::ACCOUNTS`) | 28 | **8** (5 families + relays) | **-71.4%** |
| Cross-agent delivery providers (`delivery::Provider`) | 12 | **5** | **-58.3%** |
| MCP auto-setup targets (`hud_tools::CLIENTS`) | 13 | **5** | **-61.5%** |
| Permission / Completion hook sources | 12 / 17 | **5 / 4** | **-58.3% / -76.5%** |

In addition, Lite ships with lightweight desktop defaults (`animations: false`, `glowEnabled: false`, `botLogos: false`, `hidesFlights: true`, `launchAtLogin: false`, zero Acrylic transparency) to keep WebView2 and DWM overhead minimal on Windows.

## Build from Source

Requires **Node.js 24+**, **pnpm 11+**, **Rust 1.90+**, and [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/).

```sh
git clone https://github.com/knight9lin/AgentHUD-Lite.git
cd AgentHUD-Lite
pnpm install
pnpm run typecheck && pnpm run build && pnpm run test:ts
cargo check --workspace
pnpm run build:windows -- --bundle   # or build:macos / build:linux
```

To re-enable all 36 upstream agents at compile time:

```sh
cargo check --workspace --features agent-hud-platform/full-agents
```

See [docs/AGENTS_PROFILE.md](docs/AGENTS_PROFILE.md) for adding individual agents back one by one.

## License & Attribution

Licensed under the [Apache License 2.0](LICENSE). See [NOTICE](NOTICE) for full upstream attribution to [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open).
