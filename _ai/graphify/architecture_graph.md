# Architecture Graph (AI-Readable Map)

> Cập nhật theo thiết kế **Path 1** (`TASK-01` → `TASK-04`). Tham chiếu nhanh phụ thuộc module trước khi mở file chi tiết.

## 1. Đồ thị Phụ thuộc & Luồng Dữ liệu

```mermaid
flowchart TD
    Contracts["src/contracts/<br/>(PolicyIR, Rule, Anomaly, RepairResult, QualityReport)"]
    Core["src/core/<br/>(Pipeline, Config, SeedManager, Z3Factory)"]
    Parser["src/modules/parser/<br/>(.abac / JSON-ABAC -> PolicyIR)"]
    Bench["src/modules/benchmark/<br/>(ABAC-AnomalyBench Injector & Synthetic Gen)"]
    Detector["src/modules/smt_detector/<br/>(DependencyPruner + Z3Encoder + Tier1/2 Detector)"]
    Optimizer["src/modules/optimizer/<br/>(Layer A WSC/UNSAT + Layer B must-allow/min-perturb)"]
    Evaluator["src/modules/evaluator/<br/>(6-Group Metrics + Before/After Report)"]
    Tests["tests/<br/>(Unit + Z3 UNSAT Property + Benchmark Determinism)"]

    Parser --> Contracts
    Bench --> Contracts
    Detector --> Contracts
    Optimizer --> Contracts
    Evaluator --> Contracts
    Core --> Contracts

    Core --> Parser
    Core --> Bench
    Core --> Detector
    Core --> Optimizer
    Core --> Evaluator

    Tests --> Core
    Tests --> Parser
    Tests --> Bench
    Tests --> Detector
    Tests --> Optimizer
    Tests --> Evaluator
```

## 2. Ma trận Ranh giới Import (Boundary Matrix)

| Module | Được phép import | Cấm import trực tiếp |
| :--- | :--- | :--- |
| `src/contracts/` | Python stdlib (`dataclasses`, `typing`, `enum`) | `z3`, `src/core/`, `src/modules/*` |
| `src/core/` | `src/contracts/`, `z3`, `src/modules/*` | `tests/` |
| `src/modules/parser/` | `src/contracts/` | `src/modules/smt_detector/`, `optimizer/`, `evaluator/` |
| `src/modules/benchmark/` | `src/contracts/` | `src/modules/smt_detector/`, `optimizer/`, `evaluator/` |
| `src/modules/smt_detector/` | `src/contracts/`, `z3` | `src/modules/parser/`, `benchmark/`, `optimizer/` |
| `src/modules/optimizer/` | `src/contracts/`, `z3` | `src/modules/parser/`, `benchmark/`, `evaluator/` |
| `src/modules/evaluator/` | `src/contracts/`, `z3` | `src/modules/parser/`, `benchmark/` |
