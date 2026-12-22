# Tổng quan Kiến trúc Hệ thống — Đề tài 1

> **Tên đề tài:** Phân tích và nâng cao chất lượng tập luật chính sách kiểm soát truy cập (*Analysis and Quality Improvement of Access Control Policy Rule Sets*).  
> **Hướng nghiên cứu chủ đạo:** **Path 1** (`RG1 + RG3 + RG5`) — Khung Phân tích & Tối ưu Hóa Tập luật ABAC Đa mục tiêu Bảo toàn Ngữ nghĩa bằng Z3 SMT (có Cắt tỉa Phụ thuộc Thuộc tính & Bộ Kiểm chuẩn Đột biến `ABAC-AnomalyBench`).

---

## 1. Đường ống Xử lý 3 Lớp (3-Layer Z3 SMT Pipeline)

```mermaid
flowchart LR
    P["Tập luật gốc P<br/>(.abac / JSON-ABAC)"] --> Parser["1. Parser<br/>src/modules/parser"]
    Parser --> IR["PolicyIR<br/>(src/contracts)"]
    IR --> Pruner["2. Dependency Pruner<br/>& Z3 Encoder<br/>src/modules/smt_detector"]
    Pruner --> Det["Phát hiện Bất thường<br/>Tầng 1 & Tầng 2"]
    Det --> OptA["3a. Lớp A: Tối ưu WSC<br/>& Khử Dư thừa<br/>(UNSAT ⟦P⟧ ⊕ ⟦P'⟧)"]
    Det --> OptB["3b. Lớp B: Sửa Xung đột<br/>& Siết Đặc quyền<br/>(must-allow + min perturb)"]
    OptA --> Pprime["Tập luật cải thiện P'"]
    OptB --> Pprime
    Pprime --> Eval["4. Evaluator<br/>6 Nhóm Tiêu chí<br/>src/modules/evaluator"]
    Bench["ABAC-AnomalyBench<br/>src/modules/benchmark"] --> Parser
```

## 2. Phân tách Chức năng & Hợp đồng Dữ liệu

| Thành phần | Thư mục | Vai trò trong Nghiên cứu |
| :--- | :--- | :--- |
| **Contracts** | `src/contracts/` | Định nghĩa `PolicyIR`, `Rule`, `Anomaly`, `RepairResult`, `QualityReport`. Chỉ Claude chỉnh sửa để tránh xung đột schema giữa 3 AI. |
| **Core** | `src/core/` | Điều phối pipeline, quản lý seed cố định (reproducibility), cấu hình thực nghiệm và factory khởi tạo `z3.Solver`. |
| **Parser** | `src/modules/parser/` | Chuẩn hóa tập luật `.abac` (`ABAC Lab`) và JSON-ABAC về `PolicyIR`. |
| **Benchmark** | `src/modules/benchmark/` | Tiêm đột biến có kiểm soát (`Shadowing`, `Conflict`, `Redundancy` đơn/đa luật, `Correlation`, `Unsatisfiable`) lên 5 tập `ABAC Lab` + sinh tập tổng hợp `500–2,000` luật (`ABAC-AnomalyBench`). |
| **SMT Detector** | `src/modules/smt_detector/` | Mã hóa `PolicyIR` sang `Z3`, cắt tỉa công thức theo đồ thị phụ thuộc thuộc tính (cảm hứng `LEOPARD`, IWQoS '25), phát hiện bất thường Tầng 1 & Tầng 2. |
| **Optimizer** | `src/modules/optimizer/` | **Lớp A:** khử dư thừa đơn/đa luật, chuẩn hóa độc lập thứ tự, chứng minh $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket) = 100\%$. **Lớp B:** tách miền / đảo ưu tiên bảo toàn `must-allow` với nhiễu tối thiểu (`minimal perturbation`). |
| **Evaluator** | `src/modules/evaluator/` | Đo 6 nhóm tiêu chí (`N_conf`, `N_shad`, `WSC`, `ΔWSC_π`, `Permissiveness`, `Completeness`, `Mutation Score`, `PDP Latency`) và xuất bảng Trước vs. Sau. |

## 3. Lộ trình Thực nghiệm 4 Giai đoạn (`TASK-01` → `TASK-04`)

1. **`TASK-01` (Mô hình hóa & Bộ kiểm chuẩn):** Xây `PolicyIR`, parser `.abac`/JSON-ABAC, và `ABAC-AnomalyBench`.
2. **`TASK-02` (Động cơ Z3 SMT + Cắt tỉa):** Chứng minh giả thuyết *H1* (tăng tốc `>= 25%`, `Recall = 100%` so với Z3 không cắt tỉa).
3. **`TASK-03` (Cải thiện Lớp A & Lớp B):** Chứng minh giả thuyết *H2* (giảm `WSC`, `UNSAT(⟦P⟧ ⊕ ⟦P'⟧)` đạt `100%` ở Lớp A; bảo toàn `must-allow` ở Lớp B).
4. **`TASK-04` (Thực nghiệm Trước vs. Sau):** Đo toàn bộ 6 nhóm tiêu chí, kiểm định thống kê và xuất bảng cho khóa luận.

## 4. Phân công 3 AI trong Kho Nghiên cứu

- **Claude (Điều phối + Reviewer + Coder):** Quản lý `_ai/TASKS.md`, `_ai/DECISIONS.md`, `src/contracts/`, ưu tiên `src/core/`, tổng hợp review và đóng gói kết quả.
- **Gemini (Coder + Reviewer):** Phát triển các module được giao trong `src/modules/`, đối chiếu tài liệu/thống kê (`docs/`), viết test và kiểm chéo `review.md`.
- **ChatGPT/Codex (Coder + Reviewer):** Phát triển các module được giao song song trong `src/modules/`, viết unit/property tests trong `tests/` và kiểm chéo `review.md`.
