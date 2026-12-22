# 贡献指南 / Contributing Guide

感谢你为 **GuoJi Quantum AI Skills** 贡献或改进 Agent Skills。本仓库遵循 [Agent Skills 标准](https://agentskills.io/)，让同一个 Skill 目录可以被 Claude Code、Codex、Cursor、Antigravity 等客户端直接加载。

Thank you for contributing to **GuoJi Quantum AI Skills**. This repository follows the [Agent Skills specification](https://agentskills.io/) so every skill works directly across Claude Code, Codex, Cursor, Antigravity, and compatible agents.

---

## 1. 目录规范 / Directory Layout

所有 Skill 统一放在 `skills/<skill-name>/` 下：

```text
skills/<skill-name>/
├── SKILL.md           # 必填：YAML frontmatter + 精简主流程（建议 <= 120 行）
├── backends.yaml      # 可选：结构化决策注册表（适用于多选项选型场景）
└── references/        # 可选：一级深度的按需参考页（不要再多层嵌套）
    └── *.md
```

- **相对路径原则 / Relative paths only**：`SKILL.md` 内引用的参考文件必须使用相对路径（如 `backends.yaml`、`references/mps-guide.md`），确保无论安装到全局还是项目目录都能解析。
- **渐进披露 / Progressive disclosure**：遇到多选项决策问题（如后端选型、参数预设、错误缓解），`SKILL.md` 只保留决策流程与紧凑速查表，把详细参数、示例与排障下沉到 `references/*.md`。
- **禁止写死易过时版本号 / Avoid hardcoded patch versions**：不要在 `description` 或标题中写死 SDK 补丁版本；动态状态（版本、可用比特、实时排队）应引导 Agent 调用实时工具查询。

---

## 2. `SKILL.md` 编写要点 / Authoring Checklist

- **Frontmatter `description`（<= 1024 字符）**：
  - 使用第三人称，先说明能力，再写 `Use when ...` 触发场景（同时覆盖中英文高频词与用户真实症状，即使用户没提工具名也能命中）。
  - 必须写出**负触发边界**（`Not for ...` / `不适用于...`），避免与 `Qiskit/skills` 等相邻量子 Skill 冲突。
- **流程化而非静态手册**：明确 `Phase 0 → Phase N` 步骤、默认假设，以及「只读操作自动执行 vs 影响结果/消耗配额/真机/预警必须人工确认」的边界。
- **中英双语清晰无歧义**：关键规则与提示保证中文与英文语义一致、明确，避免含糊措辞。

---

## 3. 提交前真机验证 / Manual End-to-End Agent Testing

Skill 是面向 Agent 的自然语言指令，合入 PR 前请在**真实 AI 客户端**中完成以下人工验证，并在 PR 描述里附上所用客户端/版本、测试提示词与关键结果摘录：

1. **正触发测试（Positive triggers）**：
   - 验证至少 3–5 条中英文真实用户提问能正确触发并加载该 Skill（含不直接提工具名/产品缩写但描述症状的提问）。
   - 示例（以 `gjq-quantum-runtime` 为例）：
     - “帮我在国基量子计算云平台上看看现在哪个设备空闲。”
     - “我有一条 28 比特高纠缠线路，先别提交，看看适合 MPS 还是全振幅模拟器。”
     - “Run a 2-qubit Bell state offline on FAS-LOCAL with seed 42.”
2. **负触发测试（Negative triggers）**：
   - 验证相邻请求**不会**误触发该 Skill：
     - “帮我写一段本地 Qiskit 电路可视化代码。”
     - “Migrate my `qiskit-ibm-runtime` V1 script to V2 on IBM Quantum.”
3. **工具调用与链接校验（Execution & link checks）**：
   - 确认 Skill 引导生成的工具调用参数名、类型与当前 MCP 服务器 / SDK 一致并实际运行通过。
   - 确认 `SKILL.md` 指向的所有相对路径文件（`backends.yaml`、`references/*.md`）均存在且无死链。
4. **插件清单一致性（Plugin manifest checks）**：
   - 如需发版，同步更新 `.antigravity-plugin/plugin.json`、`.claude-plugin/marketplace.json`、`.claude-plugin/plugin.json`、`.codex-plugin/plugin.json`、`.cursor-plugin/plugin.json` 中的 `version`（插件名统一为 `gjq-skills`）。
   - 如已安装 Antigravity CLI，可运行 `agy plugin validate --strict .` 校验插件清单与目录结构。
