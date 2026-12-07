# Agent Profile & 按需扩展指南

**AgentHUD Lite** 默认仅启用 **5 大主力智能体家族**（共 7 个客户端条目 + 自定义中转站读取器），通过 Cargo Feature `full-agents` 实现零侵入、可随时按需加回其他上游智能体的模块化裁剪。

---

## 默认启用的 5 大主力智能体（Lite Profile）

| 家族 | 对应标识 (`id`) | 覆盖形态 | 账号 / 额度读取 | 跨智能体通信 & MCP |
| :--- | :--- | :--- | :--- | :--- |
| **GPT (OpenAI)** | `codex` | Codex CLI / Codex Desktop | ChatGPT / Codex 额度 + 自定义 Relay | `list_sessions` / `send_message` / `start_session` / 权限钩子 |
| **Gemini (Google)** | `antigravity` | Antigravity Desktop / IDE / `agy` CLI | Antigravity 额度 | `list_sessions` / `send_message` / `start_session` / 完成钩子 |
| **Claude (Anthropic)** | `claude` | Claude Code CLI / Claude Desktop | Claude 额度 + 第三方 API | `list_sessions` / `send_message` / `start_session` / 插件 & 权限钩子 |
| **DeepSeek** | `deepseek` | DeepSeek Harness / DeepSeek API | DeepSeek 官网余额 | `list_sessions` / `send_message` / `start_session` / 实时插件 |
| **Qoder (Alibaba)** | `qoder` · `qoder-cn` · `qoder-work` | Qoder / Qoder CN / Qoder Work | Qoder 额度 | `list_sessions` / `send_message` / 权限与完成钩子 |
| **API 中转站（辅助）** | `relays` | 兼容自定义 OpenAI / Claude 中转 API | 中转余额与倍率统计 | 为上述主力智能体的第三方中转提供余额显示 |

---

## 裁剪量化对比

| 维度 | 上游全量版 (`v0.7.5`) | AgentHUD Lite（默认） | 缩减幅度 |
| :--- | :---: | :---: | :---: |
| 注册客户端 (`agent::ALL`) | 36 | **7**（5 大家族） | **-80.6%** |
| 品牌与引擎表 (`brand::ALL`) | 36 | **7**（5 大家族） | **-80.6%** |
| 账号额度轮询器 (`agent::ACCOUNTS`) | 28 | **8**（5 大家族 + Relays） | **-71.4%** |
| 跨智能体投递通道 (`delivery::Provider`) | 12 | **5** | **-58.3%** |
| MCP 自动挂载目标 (`hud_tools::CLIENTS`) | 13 | **5** | **-61.5%** |
| 权限 / 完成钩子来源 (`PERMISSION` / `COMPLETION`) | 12 / 17 | **5 / 4** | **-58.3% / -76.5%** |

---

## 后续如何按需新增智能体？

### 方式一：精准追加单个智能体（推荐）
所有上游解析器模块均完整保留在 `src/crates/agents/src/` 中。若后续需要加回某个智能体（例如 `cursor`、`kimi`、`trae`、`workbuddy`、`opencode` 等），只需移除对应条目前的 `#[cfg(feature = "full-agents")]` 门控即可：

1. `src/crates/agents/src/agent.rs`：在 `ALL` 与 `ACCOUNTS` 中取消该智能体的 `#[cfg(feature = "full-agents")]`；
2. `src/crates/agents/src/brand/mod.rs`：在 `brand::ALL` 中取消对应 `BRAND` 的门控；
3. `src/crates/agents/src/lib.rs`：若支持钩子，在 `PERMISSION_SOURCES` / `COMPLETION_SOURCES` 中同步启用；
4. `src/crates/platform/src/delivery/provider.rs` 与 `src/crates/platform/src/hud_tools/mod.rs`：若需跨智能体发消息或自动安装 MCP，将其加入默认 `ALL` / `CLIENTS`；
5. `src/packages/app/src/settings/agent-plugins/services.ts`：在前端 `knownClients` 中补充对应行。

### 方式二：一键切回全量 36 智能体构建
如需临时编译包含全部 36 款上游智能体的版本，构建时开启 `full-agents` 特性即可：

```powershell
cargo check --workspace --features agent-hud-platform/full-agents
```
