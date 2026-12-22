<p>
  <a href="https://www.tiangongqs.com/"><img src="assets/logo-guoji-quantum.png" alt="CETC GuoJi Quantum" height="40"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.tiangongqs.com/cloud/circuit"><img src="assets/logo-quantum-cloud.png" alt="Quantum Computing Platform" height="40"></a>
</p>

# GuoJi Quantum AI Skills

[中文](README.md) | English

[![License Apache 2.0](https://img.shields.io/badge/License-Apache--2.0-green)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)

Official **Agent Skills** for the [GuoJi / Tiangong Quantum Cloud Platform](https://www.tiangongqs.com/) and offline local quantum simulation, following the [Agent Skills specification](https://agentskills.io/) for Codex, Cursor, Claude Code, Antigravity, WorkBuddy, and other compatible coding agents.

---

## Available Skills

| Skill | Useful for | Companion |
| --- | --- | --- |
| [`gjq-quantum-runtime`](skills/gjq-quantum-runtime/SKILL.md) | Driving GuoJi / Tiangong Quantum Cloud and offline `FAS-LOCAL` simulator: account checks, circuit-aware backend recommendation, MPS pre-flight guardrails, transpilation, Sampler/Estimator execution, job inspection, and Session management. | [gjq-runtime-mcp-server](https://github.com/guoji-quantum/gjq-runtime-mcp-server) |

> [!TIP]
> - Connect [gjq-runtime-mcp-server](https://github.com/guoji-quantum/gjq-runtime-mcp-server) before using `gjq-quantum-runtime`.
> - Offline prototyping on `FAS-LOCAL` (<= 20 qubits) requires no account; obtain an API key from the [GuoJi Quantum Cloud Platform](https://www.tiangongqs.com/cloud/circuit) to run cloud simulators or superconducting QPUs.

---

## Installation

### 1. Quick Start via Skills CLI (Recommended)

Install with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
# Install all skills in this repository
npx skills add guoji-quantum/skills

# Install a single skill
npx skills add guoji-quantum/skills --skill gjq-quantum-runtime

# Update installed skills
npx skills update
```

### 2. Install by AI Client

**Click the arrow on the left to expand** your client and follow the steps.

> [!TIP]
> - This repository ships native plugin manifests for Claude Code, Codex, Antigravity, and Cursor (unified plugin name: `gjq-skills`), and also works via manual copy for any `.agents/skills/`-compatible client.
> - If newly installed skills do not appear immediately, restart the client or open a new conversation.

<details>
<summary><strong>Codex</strong></summary>

**Option A: Plugin marketplace (Recommended)**

```bash
codex plugin marketplace add guoji-quantum/skills
codex plugin add gjq-skills@guoji-quantum
```

**Option B: Copy skill directory manually**

Clone this repository and copy `skills/gjq-quantum-runtime/` into `~/.codex/skills/` (`%USERPROFILE%\.codex\skills\` on Windows).

</details>

<details>
<summary><strong>Cursor</strong></summary>

**Option A: Skills CLI (Recommended)**

```bash
npx skills add guoji-quantum/skills --agent cursor
```

**Option B: Plugin import or manual copy**

- Import this repository via Cursor plugins (ships `.cursor-plugin/plugin.json`).
- Or clone this repository and copy `skills/gjq-quantum-runtime/` into `~/.cursor/skills/` (`%USERPROFILE%\.cursor\skills\` on Windows).

</details>

<details>
<summary><strong>Claude Code</strong></summary>

**Option A: Plugin marketplace (Recommended)**

```bash
/plugin marketplace add guoji-quantum/skills
/plugin install gjq-skills@guoji-quantum
```

**Option B: Copy skill directory manually**

Clone this repository and copy `skills/gjq-quantum-runtime/` into `~/.claude/skills/` (`%USERPROFILE%\.claude\skills\` on Windows).

</details>

<details>
<summary><strong>Antigravity</strong></summary>

This repository ships a native Antigravity plugin manifest (`.antigravity-plugin/plugin.json`). Choose either method:

**Option A: Install bundle via `agy` CLI (Recommended)**

```bash
git clone https://github.com/guoji-quantum/skills.git gjq-skills
agy plugin install ./gjq-skills
```

**Option B: Clone directly into the global plugins folder**

**Windows (PowerShell)**
```powershell
git clone https://github.com/guoji-quantum/skills.git "$env:USERPROFILE\.gemini\config\plugins\gjq-skills"
```

**macOS / Linux**
```bash
git clone https://github.com/guoji-quantum/skills.git ~/.gemini/config/plugins/gjq-skills
```

> [!TIP]
> You can also run `npx skills add guoji-quantum/skills --agent antigravity`, or `agy plugin import claude` if already installed in Claude Code. For a standalone skill, copy `skills/gjq-quantum-runtime/` into `~/.gemini/config/skills/` or project `.agents/skills/`.

</details>

<details>
<summary><strong>WorkBuddy / Other Clients</strong></summary>

1. Install with the universal CLI:
   ```bash
   npx skills add guoji-quantum/skills
   ```
2. Or clone this repository and copy `skills/<skill-name>/` into your client's skill folder:

   | Client | Global Skill / Plugin Directory |
   | --- | --- |
   | WorkBuddy / Standard | `~/.agents/skills/` (or project `.agents/skills/`) |
   | Codex | `~/.codex/skills/` |
   | Cursor | `~/.cursor/skills/` |
   | Claude Code | `~/.claude/skills/` |
   | Antigravity | `~/.gemini/config/plugins/gjq-skills/` or `~/.gemini/config/skills/` |

</details>

---

## Quick Try

Once installed with the MCP server connected, copy any prompt below to verify `gjq-quantum-runtime`:

**1. List available backends by queue depth**

```text
List all currently available Tiangong Quantum Cloud QPUs and simulators, sorted by least busy.
```

**2. Run an offline Bell state** (no API key required)

```text
Run a 2-qubit Bell state offline on FAS-LOCAL with 256 shots.
```

**3. Pre-flight backend selection & MPS risk check**

```text
Do not submit yet — evaluate which backend fits this OpenQASM 2.0 circuit and check for any MPS guardrail warnings.
```

---

## Skills Roadmap

> [!NOTE]
> Disclaimer: This roadmap provides directional guidance and does not constitute a delivery commitment.

- ✅ `gjq-quantum-runtime`: MCP-driven cloud/local execution, backend recommendation, and MPS guardrail workflow
- 🚧 `gjq-client-sdk`: Pure-Python `gjq-client` SDK development, tuning, and version migration skill
- 🚧 `select-gjq-backend`: Standalone backend selection & MPS contraction risk advisor (shared by MCP and Python SDK users)
- 🚧 `gjq-hardware-optimization`: Transpilation, layout selection, and depth reduction for GuoJi-series superconducting QPUs
- 🚧 `gjq-algorithm-workflows`: Iterative VQE / QAOA workflows over Tiangong Cloud Sessions

---

## Links

- MCP Server: [guoji-quantum/gjq-runtime-mcp-server](https://github.com/guoji-quantum/gjq-runtime-mcp-server)
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md)
- GuoJi Quantum Cloud: <https://www.tiangongqs.com/cloud/circuit>
- GJQ-Client Docs: <https://tiangongqs.com/docs/zh_CN/framework/index.html>

## License

Apache License 2.0 — see [LICENSE](LICENSE).
