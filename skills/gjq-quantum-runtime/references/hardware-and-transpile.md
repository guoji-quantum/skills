# 真实量子硬件、预转译与独占会话 / Hardware, Transpilation & Sessions

在面向超导真机（`Guoji04`、`Guoji08`、`Baihua`）或需要使用独占会话（`Session`）时阅读本页。Read this guide for real QPU execution, transpilation checks, and cloud Sessions.

---

## 1. 真机能力与区别 / Superconducting QPU Differences

- **`Guoji04` / `Guoji08`**：
  - `run_estimator` 原生支持多比特 `I`/`X`/`Y`/`Z`、纯单位项与命名可观测量列表（要求 `shots >= 1`），并自动归一化末端测量与概率计数恢复。
  - 实时可用比特数与 Session 支持情况请先查 `list_backends`。
- **`Baihua`**：
  - 高比特数超导芯片；`run_estimator` 仅支持非纯 `I` 的 `I`/`Z` 观测量（不支持命名列表）。
  - 提交前务必预转译（默认 `transpile=True`）。

---

## 2. 真机提交前标准检查 / Pre-Flight Checklist for QPUs

1. **查看队列与设备状态**：调用 `list_backends(simulator=False, least_busy_first=True)`；如需校准参数（T1/T2、门错误率、拓扑耦合），调用 `get_backend_info(backend_name, include_properties=True)`。
2. **先做只读预转译（0 配额）**：
   ```text
   transpile_circuit(qasm2=..., backend_name="Guoji08", optimization_level=2)
   ```
   向用户汇报 `input_stats` vs `transpiled_stats`（特别是路由 SWAP 引起的双比特门与深度增长）以及 `final_index_layout`。
3. **获得用户确认后异步提交**：
   - 真机排队时间不确定，默认保持 **`wait=False`**，立即返回 `job_id`。
   - 后续轮询使用 `get_job(job_id, include_result=False)`，确认 `job_status == "DONE"` 后再设 `include_result=True` 取结果。
   - 若用户要求同步等待且 `wait=True` 返回 `timed_out: true`，**继续使用该 `job_id` 调用 `get_job`，严禁重新提交**。

---

## 3. 独占会话完整流程 / Cloud Session Lifecycle

适用于需要连续提交多批作业（如 VQE/QAOA 迭代优化）并减少每次排队的场景：

1. **筛选支持 Session 的后端**：`list_backends(session_capable=True)`（常见为 `MPS`、`Guoji08` 等，以实时返回为准）。
2. **创建会话**：`create_session(backend_name="MPS", max_time_seconds=1800)`（允许范围 `60..28800` 秒），保存返回的 `session_id`。
3. **在会话内提交作业**：调用 `run_sampler(qasm2=..., session_id=session_id, ...)` 或 `run_estimator(qasm2=..., observable=..., session_id=session_id, ...)`（传入 `session_id` 时勿再混传 `local_seed` / `local_engine`）。
4. **查看会话与内部作业**：
   - `list_sessions()` 列出当前待生效/运行中的会话（注意：`list_jobs` **不包含** Session 列表）。
   - `get_session(session_id, include_jobs=True)` 查看会话状态及其中的作业列表；再把任意条目的 `job_id`（即云端 `instanceId`）传给 `get_job(job_id)` 获取单个作业结果或日志。
5. **结束会话（需先与用户确认）**：
   - `close_session(session_id)` 会**停止接收新作业、在服务端取消排队中的作业，并允许正在运行的作业执行完毕**（SDK 已移除 `Session.cancel()`，统一使用 `close_session`）。
