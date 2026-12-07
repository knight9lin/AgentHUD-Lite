<div align="center">

# AgentHUD Lite · 五大主力 AI 智能体极速协同工作台

**聚焦 GPT (Codex) × Gemini (Antigravity) × Claude × DeepSeek × Qoder 的轻量化桌面 HUD 与跨智能体 MCP 协作中枢**

[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6?logo=windows11&logoColor=white)](#-从源码构建与开发)
[![Stack](https://img.shields.io/badge/Stack-Rust%20%7C%20Tauri%202%20%7C%20React%20%7C%20MCP-F97316?logo=rust&logoColor=white)](#️-架构与裁剪设计)
[![Profile](https://img.shields.io/badge/Core%20Agents-GPT%20%C2%B7%20Gemini%20%C2%B7%20Claude%20%C2%B7%20DS%20%C2%B7%20Qoder-10B981)](#-五大主力智能体能力矩阵)
[![Upstream](https://img.shields.io/badge/Upstream-agent--hud--open%20v0.7.5-6366F1)](https://github.com/jazzenchen/agent-hud-open)
[![License](https://img.shields.io/badge/License-Apache--2.0-F59E0B)](LICENSE)

**简体中文** · [English](README.en.md) · [🧩 智能体扩展指南](docs/AGENTS_PROFILE.md) · [📜 衍生声明](NOTICE)

> 本项目基于优秀开源项目 **[jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)**（`v0.7.5`，Apache-2.0 License）深度精简定制。
> 在完整保留上游跨智能体 MCP 通信引擎、额度监控与桌面工作台能力的前提下，将默认全量 36 款智能体收敛至 **5 大核心主力家族**，并内置面向 Windows/多浮窗环境的低开销渲染默认配置；同时通过 Cargo Feature `full-agents` 保留零成本按需扩展能力。

</div>

<p align="center">
  <img src="docs/art/workbench.zh-CN.png" width="840" alt="AgentHUD Lite 统一协同工作台"><br>
  <sub>多智能体会话总览 · 跨智能体派发时间线 · 实时额度监控与工具审批（示例数据）</sub>
</p>

---

## 🎯 为什么做 AgentHUD Lite？

原版 Agent HUD 覆盖了 36 款 AI Coding Agent，功能非常全面，但在日常只主力使用少数头部模型的开发场景下，存在三个明显的体验痛点：

1. **后台扫描与轮询冗余**：默认同时加载 36 个客户端发现器、28 个账号轮询器与 13 套 MCP 挂载目标，会持续扫描早已闲置的历史工具目录与账号配置；
2. **桌面渲染与动画开销偏高**：在 Windows 透明 WebView2 顶层窗口环境下，默认开启的 WebGPU 光晕着色器、24fps 机器人画布动画与消息飞行特效容易与其他桌面美化/浮窗叠加产生卡顿；
3. **MCP 工具上下文臃肿**：跨智能体通信协议的描述与枚举列出十余个未安装客户端，白白占用主对话的 System Prompt Token。

**AgentHUD Lite** 通过**编译期 Feature 门控 + 中心注册表收敛 + 轻量化渲染默认项**，打造一个“只留你真正在用的主力智能体、低占用、后续随时可一键扩展”的极速协同版本。

---

## 🧠 五大主力智能体能力矩阵

默认 Lite 构建仅激活以下 **5 大核心家族**（共 7 个客户端条目 + `relays` 自定义 API 中转站支持）：

| 主力家族 | 对应客户端 (`id`) | 支持形态 | 额度 / 余额监控 | 跨智能体协作（MCP & Hooks） |
| :--- | :--- | :--- | :--- | :--- |
| **GPT (OpenAI)** | `codex` | Codex CLI / Codex Desktop | ChatGPT / Codex 额度 + 自定义中转 | `list_sessions` · `send_message`（队列/转向）· `start_session` · 权限钩子 |
| **Gemini (Google)** | `antigravity` | Antigravity Desktop / IDE / `agy` CLI | Antigravity 额度 | `list_sessions` · `send_message` · `start_session` · 完成钩子 |
| **Claude (Anthropic)** | `claude` | Claude Code CLI / Claude Desktop | Claude 额度 + 第三方 API | `list_sessions` · `send_message` · `start_session` · 插件与权限钩子 |
| **DeepSeek** | `deepseek` | DeepSeek Harness / DeepSeek API | DeepSeek 官网余额 | `list_sessions` · `send_message`（队列/转向）· `start_session` · 实时插件 |
| **Qoder (Alibaba)** | `qoder` · `qoder-cn` · `qoder-work` | Qoder / Qoder CN / Qoder Work | Qoder 额度 | `list_sessions` · `send_message`（含 CLI 唤醒）· 权限与完成钩子 |
| **自定义 API 中转** | `relays` | 兼容自定义 OpenAI / Claude 中转服务 | 中转余额与倍率换算 | 配合 GPT / Claude / DeepSeek 账号使用 |

---

## ⚡ 精简与性能优化亮点

### 1. 注册表级深度裁剪（非单纯前端隐藏）
在 Rust 底层 `agent-hud-agents` 与 `agent-hud-platform` 直接收敛注册表，未启用的 29 个智能体**不会进入文件监听、账号轮询、钩子注入、MCP 枚举或 UI 渲染管线**：

| 模块维度 | 上游全量版 (`v0.7.5`) | AgentHUD Lite（默认） | 缩减比例 |
| :--- | :---: | :---: | :---: |
| 客户端发现与日志采集 (`agent::ALL`) | 36 | **7**（5 大家族） | **-80.6%** |
| 品牌引擎与设置项 (`brand::ALL`) | 36 | **7**（5 大家族） | **-80.6%** |
| 账号与额度轮询器 (`agent::ACCOUNTS`) | 28 | **8**（5 大家族 + Relays） | **-71.4%** |
| 跨智能体投递通道 (`delivery::Provider`) | 12 | **5** | **-58.3%** |
| MCP 自动挂载目标 (`hud_tools::CLIENTS` & UI) | 13 | **5** | **-61.5%** |
| 权限 / 完成钩子来源 (`PERMISSION` / `COMPLETION`) | 12 / 17 | **5 / 4** | **-58.3% / -76.5%** |
| 套餐价格目录 (`plans::CATALOGS`) | 6 | **3**（Antigravity / Claude / Codex） | **-50.0%** |

### 2. 开箱即用的低开销桌面渲染默认项
- **默认关闭重型 GPU 动效**：在 `src/crates/core/src/lib.rs` 与 `src/packages/protocol/hud-defaults.json` 中默认关闭 `animations`、`glowEnabled`（避免创建常驻 WebGPU 上下文）、`botLogos`（避免 24/12/6 fps 画布帧循环）以及 `hidesFlights: true`（禁用消息飞行动画）；
- **零亚克力合成负担**：默认 `solidTransparency: 0`、`dockTransparency: 0`，避免 Windows 透明 WebView2 + `ACCENT_ENABLE_ACRYLICBLURBEHIND` 带来的 DWM 掉帧；
- **不强制开机自启**：默认 `launchAtLogin: false`，需要多智能体协同干活时按需启动，平时零常驻占用；
- **完整继承上游 `v0.7.5` 核心性能修复**：增量日志读取、停止启动时全量重读 Antigravity 数据库、核心锁 400ms 单轮上限、修复 Antigravity 容器写入挤占 Codex 快速监听。

---

## 🏗️ 架构与裁剪设计

```mermaid
flowchart TB
    subgraph Core5["Lite 默认 5 大主力智能体 (Default Profile)"]
        GPT["GPT · Codex\n(CLI / Desktop)"]
        Gem["Gemini · Antigravity\n(Desktop / IDE / CLI)"]
        Cla["Claude\n(Code CLI / Desktop)"]
        DS["DeepSeek\n(Harness / API)"]
        Qod["Qoder\n(Global / CN / Work)"]
    end

    subgraph Gate["编译期裁剪门控 · Cargo Feature"]
        LiteReg["agent::ALL (7) · ACCOUNTS (8)\nbrand::ALL (7) · Provider::ALL (5)\nhud_tools::CLIENTS (5)"]
        FullOpt["可选扩展池 (29 Agents)\n#[cfg(feature = 'full-agents')]"]
    end

    subgraph Engine["Rust 核心与通信层 (agent-hud-core / platform / messaging)"]
        Ingest["增量日志采集 & SQLite 统计\n(400ms 核心锁上限)"]
        MCP["跨智能体 MCP 协同总线\nlist_sessions · send_message · start_session"]
        Quota["账号额度 & Relay 余额轮询"]
    end

    subgraph UI["轻量化桌面层 (Tauri 2 + React)"]
        HUD["低开销边缘 HUD\n(默认关闭 WebGPU 光晕 / 24fps 动画 / 亚克力)"]
        Workbench["本机 Web 工作台 & 统计面板"]
    end

    GPT & Gem & Cla & DS & Qod <--> LiteReg
    FullOpt -. "按需单行加回或开启特性" .-> LiteReg
    LiteReg --> Ingest & MCP & Quota
    Ingest & MCP & Quota --> HUD & Workbench
```

---

## 🤝 跨智能体 MCP 协同工作流

借助内置 MCP 服务，不同智能体可以直接在同一台电脑上分工协作（只传递精准任务文本，不污染彼此完整上下文）：

- **`list_sessions`**：列出当前活跃的 Claude Code、Codex、Antigravity、DeepSeek Harness、Qoder 主会话状态与可投递项目目录；
- **`list_models`**：查询各主力客户端可用模型、剩余额度与默认配置；
- **`send_message`**：将代码 Review、子任务交接或回复精准投递到另一智能体的会话队列（Codex 与 DeepSeek Harness 还支持显式转向 `steer`）；
- **`start_session`**：在授权工作目录下直接拉起另一个主力智能体的新会话执行并行任务；
- **`list_sent_messages` / `get_replies`**：追踪已发任务与异步拾取回复，避免重复派单。

---

## 🧩 后续如何按需加回其他智能体？

上游全部 36 款智能体的解析器代码均完整保留在仓库中，**扩展零重构成本**：

- **追加单个智能体**（例如后续想加入 Cursor、Kimi、TRAE、WorkBuddy 等）：按 [docs/AGENTS_PROFILE.md](docs/AGENTS_PROFILE.md) 去掉对应条目的 `#[cfg(feature = "full-agents")]` 门控即可；
- **一键构建全量 36 智能体版本**：
  ```powershell
  cargo check --workspace --features agent-hud-platform/full-agents
  ```

---

## 🚀 从源码构建与开发

### 环境要求
- **Node.js** `24+` 与 **pnpm** `11+`
- **Rust** `1.90+` 工具链与对应系统的 [Tauri 2 前置依赖](https://v2.tauri.app/start/prerequisites/)（Windows 需 MSVC Build Tools + WebView2）

### 构建与验证命令

```powershell
# 1. 克隆仓库并安装前端依赖
git clone https://github.com/knight9lin/AgentHUD-Lite.git
cd AgentHUD-Lite
pnpm install

# 2. 前端类型检查、打包与单元测试
pnpm run typecheck
pnpm run build
pnpm run test:ts

# 3. Rust 工作区编译检查（默认 Lite 5 智能体模式）
cargo check --workspace

# 4. 运行核心测试（Lite 模式 & 全量回归）
cargo test -p agent-hud-hud
cargo test -p agent-hud-agents --lib --features full-agents

# 5. 编译当前平台客户端（Windows / macOS / Linux）
pnpm run build:windows -- --bundle   # Windows
# pnpm run build:macos -- --bundle   # macOS
# pnpm run build:linux -- --bundle   # Linux
```

> **提示**：想在未安装本地智能体的环境下预览界面，可使用 `--demo` 参数启动示例模式。源码自编译版暂不含上游商业发行版的客户端自动回调安装与 iCloud Remote 中转，详情见 [docs/build-from-source.zh-CN.md](docs/build-from-source.zh-CN.md)。

---

## 📜 上游致谢与开源协议

- 本项目遵循 **[Apache License 2.0](LICENSE)** 开源协议，修改记录与版权归属说明详见 **[NOTICE](NOTICE)**。
- 衷心感谢上游项目 **[jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)**（作者 [@Jazzen_Chen](https://x.com/Jazzen_Chen)）提供的卓越多智能体 HUD 与跨智能体 MCP 协同架构。
