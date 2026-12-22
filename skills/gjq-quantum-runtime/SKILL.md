---
name: gjq-quantum-runtime
description: >-
  通过 gjq-runtime MCP 服务器驱动国基量子计算云平台（天工量子云 / tiangongqs.com）与离线本地模拟器
  FAS-LOCAL，完成账号检查与配置、线路后端推荐、MPS 风险预检、预转译、采样/期望值估计、作业查询与独占会话（Session）管理。
  Drive the GuoJi / CETC-ICQ Tiangong Quantum Cloud Platform and offline FAS-LOCAL simulator via
  the gjq-runtime MCP server. Use when the user wants to configure a GJQ/Tiangong API key,
  list or choose quantum backends (FAS-LOCAL, FAS-CPU/GPU, SAS-CPU/GPU, MPS, Guoji04/Guoji08, Baihua),
  check MPS workload guardrails or presets, transpile OpenQASM 2.0 circuits, run Sampler/Estimator jobs,
  manage cloud Sessions, or inspect job results — even when no tool name is mentioned.
  不适用于 IBM Quantum、qiskit-ibm-runtime 或与国基/天工云及 FAS-LOCAL 无关的纯本地 Qiskit 教学问题。
  Not for IBM Quantum, qiskit-ibm-runtime, or generic Qiskit tasks unrelated to GJQ/Tiangong or FAS-LOCAL.
---

# GJQ Quantum Runtime（国基量子运行时）

<!--
  Maintainer note: keep this file compact (~100 lines) with the decision workflow and summary matrix.
  Put detailed backend rules, MPS tuning, observable formats, and troubleshooting in backends.yaml
  and references/*.md using paths relative to this skill directory. Do not hardcode SDK patch versions.
-->

## 默认假设 / Default Assumptions

- **语言 / Language**：使用用户提问的语言回复；中英混用时保持工具名、后端名与参数名准确。Reply in the user's language while preserving exact tool, backend, and parameter names.
- **线路格式 / Circuit format**：所有线路必须为合法 **OpenQASM 2.0**（参数名 `qasm2`）；严禁依赖本地 `include` 文件（仅内置 `qelib1.inc` 可用）。
- **事实来源 / Grounded truth**：实时可用比特数、排队长度、SDK 版本与当前限额一律以工具返回（`get_account_info`、`list_backends`、`recommend_backend`、`gjq://guide`）为准，禁止凭记忆猜测。
- **离线优先 / Local first**：未指定云端或真机且线路 `<= 20` 比特时，优先在离线 `FAS-LOCAL` 试跑（无需 API Key、0 云端配额、同步秒回、支持 `local_seed` 复现）。

---

## 执行流程 / Execution Phases

### Phase 0 — 账号与运行态检查 / Account & Runtime Check
1. 所有工具均返回 `{"ok": true | false, ...}`。调用 `get_account_info()` 时，**`ok: true` 仅代表查询成功，必须检查 `account.configured` 判断是否已配置云端 API Key**。
2. 若 `account.configured` 为 `false` 且任务需要云端：指引用户前往 `account.api_key_url`（`https://www.tiangongqs.com/cloud/circuit`）获取密钥并通过环境变量 `GJQ_API_KEY` 或 `configure_account` 配置；或改用离线 `FAS-LOCAL`。

### Phase 1 — 选后端与提交前预检 / Backend Selection & Pre-flight
1. 当用户**未指定后端**，或准备向云端 / `MPS` 提交较复杂线路时，**先调用只读工具 `recommend_backend(qasm2=..., primitive=..., observable=..., shots=..., goal=...)`**（0 配额），基于原始 QASM 估算指标、过滤硬约束并获取 MPS 预警与实时排队排序。
2. 粗筛后端静态能力可读 [`backends.yaml`](backends.yaml)；如需完整约束或最新阈值，读 MCP 资源 `gjq://guide`。
3. **尊重显式指定 / Respect explicit choice**：用户已明确指定 `backend_name` 时，不要静默替换为其他后端；如风险较高，先用 `recommend_backend` 评估并提示。

### Phase 2 — 人工确认门禁 / Human Confirmation Gate
- **自动执行（只读）**：`get_account_info`、`list_backends`、`get_backend_info`、`recommend_backend`、`transpile_circuit`、`list_jobs`、`get_job`、`list_sessions`、`get_session`。
- **必须先向用户说明并确认后再执行**：
  - `recommend_backend` 返回 `needs_user_confirmation: true`（首选为真机、触发 MPS 预警、或无可用后端）；
  - 向真实量子硬件提交作业；
  - 调用破坏性操作 `close_session`（会取消队列中未执行的会话作业）。

### Phase 3 — 预转译与提交 / Transpile & Submit
1. 向真实硬件（`Guoji04`、`Guoji08`、`Baihua`）提交前，先调用 `transpile_circuit` 检查映射后门数、深度与比特布局。
2. 提交 `run_sampler` / `run_estimator`：
   - 快速模拟器（`FAS-CPU`、`MPS`）可传 `wait=True, wait_timeout=60` 单次拿结果；
   - 排队真机默认 `wait=False`，记录 `job_id` 后用 `get_job(job_id)` 轮询；
   - 若返回 `timed_out: true`，**复用同一个 `job_id` 继续查 `get_job`，严禁重复提交**。

### Phase 4 — 查询、会话与排障 / Inspection, Sessions & Recovery
- `list_jobs` 云端仅返回**排队中（`pending`）**作业；已完成的云端作业必须用 `get_job(job_id)` 查询。
- 禁止将 `local_seed` / `local_engine` 传给云端后端；`configure_account` 不接受 URL 覆盖参数。
- 遇到报错或边界情况时，查阅 [`references/troubleshooting.md`](references/troubleshooting.md)。

---

## 后端速查矩阵 / Quick Backend Matrix

详细结构化能力见 [`backends.yaml`](backends.yaml)，实时比特与排队数以 `list_backends` 为准：

| 后端 / Backend | 类型 | 核心适用场景与关键约束 | 深入参考 |
| --- | --- | --- | --- |
| `FAS-LOCAL` | 离线本地 | `<= 20` 比特、0 配额、同步、`local_seed`；需 `measure`；仅非纯 `I` 的 `I/Z` 观测量 | [`backends.yaml`](backends.yaml) |
| `FAS-CPU` / `FAS-GPU` | 云端全振幅 | 中等规模（如 `<= 32` 比特）高纠缠无截断误差；需 `measure`；仅 `I/Z` 观测量 | [`references/observables.md`](references/observables.md) |
| `SAS-CPU` / `SAS-GPU` | 云端单振幅 | 仅计算单个基态振幅；必填单元素 `amplitude_index`（如 `[0]`） | [`references/observables.md`](references/observables.md) |
| `MPS` | 云端 MPS | `2–1000` 比特；必填 `simulator_config`；Estimator 支持 `shots=0`、无测量、`X/Y/Z` 与命名列表；含 5 条门数/深度/纠缠预警 | [`references/mps-guide.md`](references/mps-guide.md) |
| `Guoji04` / `Guoji08` | 超导真机 | 支持原生 `X/Y/Z` 命名观测量与自动末端测量归一化；提交前预转译 | [`references/hardware-and-transpile.md`](references/hardware-and-transpile.md) |
| `Baihua` | 超导真机 | 高比特数超导芯片；提交前预转译；Estimator 仅 `I/Z` 观测量 | [`references/hardware-and-transpile.md`](references/hardware-and-transpile.md) |

---

## 工具（14）与资源（3）/ Tools & Resources

| 类别 / Category | 工具 / Tools |
| --- | --- |
| 账号 / Account | `configure_account`, `get_account_info` |
| 设备与预检 / Discovery | `list_backends`, `get_backend_info`, `recommend_backend`, `transpile_circuit` |
| 计算 / Execution | `run_sampler`, `run_estimator` |
| 作业 / Jobs | `list_jobs`, `get_job` |
| 会话 / Sessions | `list_sessions`, `create_session`, `get_session`, `close_session` |

内置资源 / Resources：`gjq://guide`、`circuits://list`、`circuits://{name}`（`bell-state`、`bell-state-no-measure`、`ghz-state`、`superposition`、`random`、`mps-ghz-10`）。

---

## 按需查阅 / On-Demand References

- [`backends.yaml`](backends.yaml) — 后端能力注册表与 MPS 预警阈值 / Structured backend registry & MPS thresholds
- [`references/mps-guide.md`](references/mps-guide.md) — MPS 预设、`expert` 参数边界与 5 条预警处理 / MPS tuning & guardrails
- [`references/hardware-and-transpile.md`](references/hardware-and-transpile.md) — 真机转译、校准与 Session 完整生命周期 / Hardware, transpile & Sessions
- [`references/observables.md`](references/observables.md) — Estimator 3 种观测量格式与 `SAS` 振幅索引 / Observable formats & `SAS` amplitude index
- [`references/troubleshooting.md`](references/troubleshooting.md) — 高频报错与确定性修复手册 / Common errors & deterministic fixes
