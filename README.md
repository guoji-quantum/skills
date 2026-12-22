# GuoJi Quantum AI Skills

[![License Apache 2.0](https://img.shields.io/badge/License-Apache--2.0-green)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)

中文 | [English](README_en.md)

面向[国基量子计算云平台（天工量子云）](https://www.tiangongqs.com/)与本地量子模拟器的官方 **Agent Skills** 集合，遵循 [Agent Skills 标准](https://agentskills.io/)，支持 Codex、Cursor、Claude Code、Antigravity、WorkBuddy 等主流 AI 客户端自动按需加载。

---

## 可用技能（Skills）

| Skill | 适用场景 | 配套组件 |
| --- | --- | --- |
| [`gjq-quantum-runtime`](skills/gjq-quantum-runtime/SKILL.md) | 驱动国基/天工量子云与离线本地模拟器 `FAS-LOCAL`：账号检查、线路后端推荐、MPS 风险预检、预转译、采样/期望值估计、作业查询与独占会话（Session）管理 | [gjq-runtime-mcp-server](https://github.com/guoji-quantum/gjq-runtime-mcp-server) |

> [!TIP]
> - 使用 `gjq-quantum-runtime` 前，请先按 [gjq-runtime-mcp-server](https://github.com/guoji-quantum/gjq-runtime-mcp-server) 的配置说明连接 MCP 服务器。
> - 仅在离线本地模拟器 `FAS-LOCAL`（≤ 20 比特）试跑无需账号；使用云端模拟器或真机时，请前往[国基量子云平台](https://www.tiangongqs.com/cloud/circuit)获取 API Key。

---

## 安装方式

### 1. 使用 Skills CLI 一键安装（推荐）

使用 [skills CLI](https://github.com/vercel-labs/skills) 安装到你正在使用的 AI 客户端：

```bash
# 安装仓库内的全部 Skill
npx skills add guoji-quantum/skills

# 仅安装指定 Skill
npx skills add guoji-quantum/skills --skill gjq-quantum-runtime

# 更新已安装的 Skill
npx skills update
```

### 2. 按 AI 客户端安装

**点击左侧小三角展开**你使用的客户端，按步骤完成安装即可。

> [!TIP]
> - 本仓库内置 Claude Code、Codex、Antigravity、Cursor 原生插件清单（插件包名统一为 `gjq-skills`），也支持任意兼容 `.agents/skills/` 标准的客户端手动复制安装。
> - 安装完成后若未立即生效，重启客户端或新建对话即可加载。

<details>
<summary><strong>Codex</strong></summary>

**方式 A：通过插件市场安装（推荐）**

```bash
codex plugin marketplace add guoji-quantum/skills
codex plugin add gjq-skills@guoji-quantum
```

**方式 B：手动复制 Skill 目录**

克隆本仓库后，将 `skills/gjq-quantum-runtime/` 复制到 `~/.codex/skills/`（Windows 为 `%USERPROFILE%\.codex\skills\`）。

</details>

<details>
<summary><strong>Cursor</strong></summary>

**方式 A：通过 Skills CLI 安装（推荐）**

```bash
npx skills add guoji-quantum/skills --agent cursor
```

**方式 B：插件导入或手动复制**

- 可在 Cursor 插件管理中导入本仓库（仓库内置 `.cursor-plugin/plugin.json`）。
- 或克隆本仓库后，将 `skills/gjq-quantum-runtime/` 复制到 `~/.cursor/skills/`（Windows 为 `%USERPROFILE%\.cursor\skills\`）。

</details>

<details>
<summary><strong>Claude Code</strong></summary>

**方式 A：通过插件市场安装（推荐）**

```bash
/plugin marketplace add guoji-quantum/skills
/plugin install gjq-skills@guoji-quantum
```

**方式 B：手动复制 Skill 目录**

克隆本仓库后，将 `skills/gjq-quantum-runtime/` 复制到 `~/.claude/skills/`（Windows 为 `%USERPROFILE%\.claude\skills\`）。

</details>

<details>
<summary><strong>Antigravity</strong></summary>

本仓库内置原生 Antigravity 插件清单（`.antigravity-plugin/plugin.json`），支持以下任一方式安装：

**方式 A：通过 `agy` CLI 安装插件包（推荐）**

```bash
git clone https://github.com/guoji-quantum/skills.git gjq-skills
agy plugin install ./gjq-skills
```

**方式 B：直接克隆到全局插件目录**

**Windows (PowerShell)**
```powershell
git clone https://github.com/guoji-quantum/skills.git "$env:USERPROFILE\.gemini\config\plugins\gjq-skills"
```

**macOS / Linux**
```bash
git clone https://github.com/guoji-quantum/skills.git ~/.gemini/config/plugins/gjq-skills
```

> [!TIP]
> 也可以执行 `npx skills add guoji-quantum/skills --agent antigravity`，或在已在 Claude Code 安装后运行 `agy plugin import claude`；仅需单 Skill 时也可将 `skills/gjq-quantum-runtime/` 复制到 `~/.gemini/config/skills/` 或项目内 `.agents/skills/`。

</details>

<details>
<summary><strong>WorkBuddy / 其他客户端</strong></summary>

1. 优先使用通用 CLI 安装：
   ```bash
   npx skills add guoji-quantum/skills
   ```
2. 若客户端暂不支持 CLI，克隆本仓库后将 `skills/<skill-name>/` 整个文件夹复制到对应目录即可：

   | 客户端 | 全局 Skill / 插件目录 |
   | --- | --- |
   | WorkBuddy / 通用标准 | `~/.agents/skills/`（或项目内 `.agents/skills/`） |
   | Codex | `~/.codex/skills/` |
   | Cursor | `~/.cursor/skills/` |
   | Claude Code | `~/.claude/skills/` |
   | Antigravity | `~/.gemini/config/plugins/gjq-skills/` 或 `~/.gemini/config/skills/` |

</details>

---

## 快速体验

安装并连接 MCP 服务器后，点击下方任意示例右上角的 **复制** 按钮发送给 AI，即可自动触发 `gjq-quantum-runtime`：

**1. 查看可用设备与空闲队列**

```text
帮我列出当前天工量子云可用的量子设备和模拟器，按空闲程度排序。
```

**2. 离线本地试跑贝尔态**（无需 API Key）

```text
用离线本地模拟器 FAS-LOCAL 跑一个贝尔态线路，采样 256 次。
```

**3. 提交前选后端与 MPS 风险预检**

```text
先别提交，帮我评估这条 OpenQASM 2.0 线路适合哪个后端，并检查有没有 MPS 风险。
```

---

## 技能路线图（Skills Roadmap）

> [!NOTE]
> 免责声明：路线图仅用于说明规划方向，不构成正式发布承诺。

- ✅ `gjq-quantum-runtime`：基于 MCP 的云端/本地执行、后端推荐与 MPS 预警工作流
- 🚧 `gjq-client-sdk`：面向纯 Python `gjq-client` SDK 开发的编写、调参与版本迁移 Skill
- 🚧 `select-gjq-backend`：独立于 MCP 的通用线路后端选型与 MPS 收缩风险评估 Skill（MCP & Python SDK 通用）
- 🚧 `gjq-hardware-optimization`：面向国基系列量子超导真机的转译映射与深度压缩优化
- 🚧 `gjq-algorithm-workflows`：基于天工量子云与 Session 的 VQE / QAOA 迭代工作流

---

## 相关链接

- MCP 服务器：[guoji-quantum/gjq-runtime-mcp-server](https://github.com/guoji-quantum/gjq-runtime-mcp-server)
- 贡献指南：[CONTRIBUTING.md](CONTRIBUTING.md)
- 国基量子云平台：<https://www.tiangongqs.com/cloud/circuit>
- GJQ-Client 文档：<https://tiangongqs.com/docs/zh_CN/framework/index.html>

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 许可。

<p>
  <a href="https://www.tiangongqs.com/"><img src="assets/logo-guoji-quantum.png" alt="CETC 国基量子" height="40"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.tiangongqs.com/cloud/circuit"><img src="assets/logo-quantum-cloud.png" alt="量子计算云平台" height="40"></a>
</p>
