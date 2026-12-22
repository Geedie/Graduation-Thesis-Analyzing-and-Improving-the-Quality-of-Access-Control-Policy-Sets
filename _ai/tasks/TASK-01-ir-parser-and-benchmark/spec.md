# TASK-01: Mô hình hóa `PolicyIR`, Parser `.abac`/JSON-ABAC & Bộ Kiểm chuẩn `ABAC-AnomalyBench`

- **Giai đoạn:** Phase 1 (theo Lộ trình Path 1 trong `docs/Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md`)
- **Trạng thái:** `READY`
- **Phụ trách:** Claude (`src/contracts/`, `src/core/`) + Gemini & ChatGPT/Codex (`src/modules/parser/`, `src/modules/benchmark/`, `tests/`)

## 1. Yêu cầu (Requirements)
1. Thiết kế bộ hợp đồng dữ liệu lõi trong `src/contracts/` gồm: `PolicyIR`, `Rule` (`RuleID`, `Priority`, `Subject`, `Resource`, `Action`, `Condition`, `Effect`), `Anomaly` (2 tầng, 10 lớp), `RepairResult`, `QualityReport`.
2. Cài đặt bộ phân tích cú pháp `.abac` (định dạng `ABAC Lab` / `Xu & Stoller`) và JSON-ABAC sang `PolicyIR` trong `src/modules/parser/`.
3. Xây dựng bộ tiêm đột biến có kiểm soát (`ABAC-AnomalyBench`) trong `src/modules/benchmark/`:
   - Tiêm 5 dạng lỗi Tầng 1 có nhãn `ground truth`: `Shadowing`, `Conflict`, `Full/Partial Redundancy`, `Correlation/Generalization`, `Unsatisfiable`.
   - Hỗ trợ 5 tập sạch chuẩn `ABAC Lab` (`University`, `Healthcare`, `Project Mgmt`, `E-Document`, `Workforce`) và sinh tập tổng hợp `500–2,000` luật có khóa seed cố định.

## 2. Phạm vi Đọc & Ghi
- **Read Scope:** `_ai/RULES.md`, `_ai/ARCHITECTURE.md`, `_ai/graphify/architecture_graph.md`, `src/contracts/README.md`, `docs/Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md` (Mục 2, 3, 6). *(Chỉ đọc `references/ABAC-Lab/` nếu đã được đặt vào `references/`.)*
- **Target Files:** `src/contracts/*.py`, `src/core/*.py`, `src/modules/parser/*.py`, `src/modules/benchmark/*.py`, `tests/test_parser.py`, `tests/test_benchmark.py`.
- **Out of Scope:** `src/modules/smt_detector/`, `src/modules/optimizer/`, `src/modules/evaluator/`, `_ai/archive/`.

## 3. Skills Cần dùng
- [`_ai/skills/task-handoff.md`](../../skills/task-handoff.md)

## 4. Tiêu chí Nghiệm thu (Acceptance Criteria) & Kill Criteria
- **Acceptance Criteria:**
  1. `PolicyIR` biểu diễn đầy đủ biểu thức thuộc tính (đẳng thức, bất đẳng thức, tập hợp, điều kiện kết hợp) và `Effect` (`Permit`/`Deny`).
  2. Parser đọc sạch 5 mẫu `.abac` chuẩn và round-trip `PolicyIR` <-> JSON không mất dữ liệu.
  3. `ABAC-AnomalyBench` sinh tập tiêm lỗi tái lặp 100% theo `seed`, kèm nhãn `ground truth` từng cặp/nhóm luật lỗi.
  4. Toàn bộ unit test trong `tests/test_parser.py` và `tests/test_benchmark.py` pass qua `pytest`.
- **Kill Criteria:** Nếu dữ liệu `ABAC Lab` gốc (`5–28` luật) quá nhỏ không đủ kiểm chứng mở rộng → bắt buộc kích hoạt bộ sinh tổng hợp `500–2,000` luật ngay trong `TASK-01`.
