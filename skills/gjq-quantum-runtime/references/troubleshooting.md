# 高频报错与确定性排障手册 / Troubleshooting Guide

工具调用返回 `{"ok": false, ...}` 或结果与预期不符时查阅本页。Consult this guide when a tool fails or returns unexpected state.

| 现象 / Symptom | 根本原因 / Cause | 确定性修复动作 / Deterministic Fix |
| --- | --- | --- |
| `get_account_info()` 返回 `ok: true`，但调用云端工具报未鉴权 | `ok: true` 只代表查询本身成功，实际 `account.configured` 为 `false` | 检查 `account.configured`；指引用户到 `account.api_key_url`（`https://www.tiangongqs.com/cloud/circuit`）获取 Key 并设 `GJQ_API_KEY` 或调 `configure_account`，或改用离线 `FAS-LOCAL` |
| `FAS-LOCAL` / `FAS-CPU` / `FAS-GPU` 报 `circuit must contain at least one measure operation` | 全振幅模拟器要求电路末尾包含 `measure` 门（包括 `run_estimator`） | 在 OpenQASM 2.0 末尾补齐 `creg` 与 `measure`；若需要无测量线路做 Estimator，改用 `MPS` 或 `Guoji08` |
| `FAS-*` `run_estimator` 报 `each observable term must act on at least one qubit` 或拒绝 `X`/`Y` | `FAS-*` / `Baihua` 仅支持非纯 `I` 的 `I`/`Z` 观测量且不支持命名列表 | 去掉纯 `"II"` 常数项（常数偏移可客户端直接相加）；若含 `X`/`Y` 或命名列表，改用 `MPS`、`Guoji04` 或 `Guoji08` |
| 云端后端报 `local_seed is only supported for backend_name='FAS-LOCAL'` | 将本地专属参数 `local_seed` 或 `local_engine` 传给了云端后端或 `session_id` | 移除 `local_seed` 和 `local_engine` 参数后重试 |
| `MPS` 报缺 `simulator_config` 或参数越界 | `MPS` 必须显式提供 `simulator_config` | 传入 `{"preset": "fast", "runtime": {"num_gpus": 1}}`（有预警时用 `"balanced"`）；`expert` 边界见 [`mps-guide.md`](mps-guide.md) |
| `MPS` 提交被 `APIError` 硬拦截（10 万门 / 测量后门） | 触发 SDK 编译后 `gate_count >= 100,000` 或同比特测量后计算门限制；配额已自动回滚 | 精简电路门数或移除测量后门；先用 `recommend_backend` 复检再提交 |
| `list_jobs(include_local=False)` 里找不到刚刚跑完的云端作业 | 云端 `list_tasks()` 接口仅返回当前 `pending`（排队中）任务，已 `DONE` 作业不在列表内 | 直接用提交时返回的 `job_id` 调用 `get_job(job_id, include_result=True)` 查询历史已完成作业 |
| `wait=True` 返回 `timed_out: true` | 云端作业仍在排队或执行，未在 `wait_timeout` 内完成 | **不要重新提交**；保留响应中的 `job_id`，间隔调用 `get_job(job_id, include_result=True)` |
| `parse_qasm` 报 `unable to find ...`（使用了本地 `include`） | 安全策略禁止从本地磁盘读取自定义 `include` 文件（仅允许内置 `qelib1.inc`） | 将自定义门定义直接内联写进 `qasm2` 字符串中，且确保为合法 OpenQASM 2.0（不支持 OpenQASM 3.0） |
| `configure_account` 拒绝 `base_url` / `backend_url` | 出于安全考虑，已移除工具级端点覆盖参数 | 端点覆盖仅允许通过受信任环境变量 `GJQ_BASE_URL` / `GJQ_BACKEND_URL` 配置，切勿通过工具参数传入 |
| `backend_name` / `job_id` / `session_id` 被 `GuardError` 拒绝 | 包含路径穿越、查询串或换行控制字符（如 `..`、`/`、`?`、`\n`） | 仅传入合法标识符字符（字母、数字、`.`、`_`、`-`，首字符须为字母或数字） |
| `shots` 超过上限报错 | 超出 MCP 安全配额 `GJQ_MAX_SHOTS`（默认 `100000`） | 降低 `shots`，或由用户在启动环境中提高 `GJQ_MAX_SHOTS` |
