# 观测量格式与单振幅参数 / Observable Formats & SAS Amplitude Index

在调用 `run_estimator` 或使用 `SAS-CPU` / `SAS-GPU` 时阅读本页。Read this guide when formatting `observable` for `run_estimator` or `amplitude_index` for `SAS-*`.

---

## 1. `run_estimator` 支持的 3 种观测量格式 / Three Observable Formats

### 格式 1：泡利字符串（Pauli string）
适用于单个泡利算符，长度须匹配线路比特数：
```json
"ZZ"
```

### 格式 2：`[pauli, coeff]` 系数对列表（Pauli-coefficient pair list）
表示单个哈密顿量线性组合（在 `MPS` / `Guoji04` / `Guoji08` 上打包为名为 `"observable"` 的聚合观测量；在 `FAS-*` 上按 `I/Z` 测量结果客户端求和）：
```json
[
  ["ZZ", 0.5],
  ["XI", 0.8]
]
```

### 格式 3：命名可观测量列表（Named observable list）
**仅支持 `MPS`、`Guoji04`、`Guoji08`**，可单次同时计算多个独立命名的观测量：
```json
[
  {
    "name": "energy",
    "terms": [
      { "coeff": 0.5, "pauli": "ZZ", "qubits": [0, 1] },
      { "coeff": 0.8, "pauli": "X", "qubits": [1] }
    ]
  }
]
```

---

## 2. 各后端 Estimator 兼容矩阵 / Backend Compatibility Matrix

| 后端 / Backend | 允许泡利基 | 纯 `I` 项（如 `"II"`） | 格式 3 命名列表 | 允许无 `measure` 线路 | 允许 `shots=0` |
| --- | --- | --- | --- | --- | --- |
| `FAS-LOCAL` | 仅 `I`, `Z` | 拒绝 | 拒绝 | 否（必须测量覆盖目标比特） | 否 |
| `FAS-CPU` / `FAS-GPU` | 仅 `I`, `Z` | 拒绝 | 拒绝 | 否（必须测量覆盖目标比特） | 否 |
| `SAS-CPU` / `SAS-GPU` | 仅 `I`, `Z` | 拒绝 | 拒绝 | 否 | 否 |
| `Baihua` | 仅 `I`, `Z` | 拒绝 | 拒绝 | 否 | 否 |
| `MPS` | `I`, `X`, `Y`, `Z` | 支持 | 支持 | **支持** | **支持** |
| `Guoji04` / `Guoji08` | `I`, `X`, `Y`, `Z` | 支持 | 支持 | **支持**（自动补末端测量） | 否（须 `>= 1`） |

---

## 3. 单振幅模拟器（`SAS-CPU` / `SAS-GPU`）的 `amplitude_index`

- 使用 `SAS-CPU` / `SAS-GPU` 时**必须**传入长度为 1 的整数列表，例如 `amplitude_index: [0]`。
- 取值范围：`0 <= index < 2**num_qubits`。
- 适用于高比特数、但只需查询某一个计算基态振幅的场景；若需要全分布采样计数，改用 `FAS-*` 或 `MPS`。
