# MPS 模拟器调参与预警策略 / MPS Simulator Tuning & Guardrails

仅在目标后端可能涉及 `MPS`（2–1000 比特矩阵乘积态模拟器）时阅读本页。Read this guide when evaluating or submitting jobs to the cloud `MPS` simulator.

---

## 1. 必填参数 `simulator_config` / Required `simulator_config`

提交 `MPS` 时**必须**传入 `simulator_config`。优先使用简单预设（`fast`、`balanced`、`accurate`）：

```json
{
  "preset": "fast",
  "runtime": { "num_gpus": 1 }
}
```

- **`fast`**：无预警、浅层近邻线路快速验证首选（`recommend_backend` 默认建议）。
- **`balanced`**：触发 MPS 预警或纠缠适中时的推荐起点（`recommend_backend` 触发预警时建议）。
- **`accurate`**：对截断误差敏感、愿意接受更长收缩耗时时使用。
- **`expert`**：精细调参模式，需严格满足以下边界：

| 字段 / Parameter | 允许范围 / Allowed Bounds |
| --- | --- |
| `dtype` | `"complex64"` \| `"complex128"` |
| `runtime.num_gpus` | `1` – `2` |
| `mps.max_bond_dimension` | `2` – `1024` |
| `mps.abs_cutoff` | `1e-18` – `1e-2` |
| `mps.rel_cutoff` | `1e-18` – `1e-2` |
| `mps.discarded_weight_cutoff` | `1e-18` – `1e-4` |
| `svd.algorithm` | `"gesvd"` \| `"gesvdp"` \| `"gesvdj"` |

---

## 2. Sampler 与 Estimator 行为差异 / Primitive Rules

- **Sampler（`run_sampler`）**：`shots` 必须为正整数（`1..1,000,000`，受服务端 `GJQ_MAX_SHOTS` 约束）；返回整数 `counts` 与 `probabilities`。
- **Estimator（`run_estimator`）**：
  - 支持 **`shots=0`**（精确期望值计算，无采样统计噪声）。
  - 支持**不含 `measure` 的线路**（如内置示例 `circuits://bell-state-no-measure`）。
  - 支持多比特 `I`/`X`/`Y`/`Z` 泡利项、纯单位矩阵项（如 `"II"`）以及命名可观测量列表。

---

## 3. MPS 5 条预警与拦截策略 / Workload Guardrails

提交前先调用 `recommend_backend` 估算原始 OpenQASM 2.0 指标；正式提交时底层 SDK 还会按编译后的 `steps` 执行最终校验：

| 规则类别 / Rule | 触发条件 / Trigger | 处理动作 / Action | 给用户的建议 / Guidance |
| --- | --- | --- | --- |
| **硬拦截 1（总门数）** | 计算门数 `gate_count >= 100,000` | 拒绝提交（`APIError`），回滚配额 | 必须先精简线路或降低深度/展开规模 |
| **硬拦截 2（测量后操作）** | 同一比特 `measure` 后再施加计算门 | 拒绝提交（`APIError`），回滚配额 | 移除测量后门，或改用支持该语义的方案 |
| **预警 1（高门数）** | `50,000 <= gate_count < 100,000` | 预警（`needs_user_confirmation=true`） | 告知运行耗时与资源消耗较高，确认后再提交 |
| **预警 2（宽线路深度）** | `num_qubits >= 100` 且 `compute_depth > 20` | 预警（`needs_user_confirmation=true`） | 大比特近邻线路建议控制在 ~20 层以内；超限时提醒截断误差风险 |
| **预警 3（三比特门 / 深层长程纠缠）** | `three_plus_qubit_gates >= 100`，或（`entangling_depth > 100` 且 `non_local_gates >= 500`） | 预警；若 `num_qubits <= 32`，将 MPS 排序下调至全振幅模拟器之后 | **`<= 32` 比特优先改用 `FAS-GPU` / `FAS-CPU` / `FAS-LOCAL`**（无截断误差）；`> 32` 比特先向用户确认并用 `balanced`/`accurate` |

> 说明：`non_local_gates` 统计满足 `len(qubits) >= 2` 且 `max(qubits) - min(qubits) > 1` 的门；`entangling_depth` 统计包含多比特门的计算层数。
