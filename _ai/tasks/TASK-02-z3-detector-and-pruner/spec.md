# TASK-02: Động cơ Phát hiện Bất thường `Z3 SMT` & Bộ Cắt tỉa Phụ thuộc Thuộc tính

- **Giai đoạn:** Phase 2 (theo Lộ trình Path 1 trong `docs/Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md`)
- **Trạng thái:** `READY` *(Phụ thuộc schema `PolicyIR` từ `TASK-01`)*
- **Phụ trách:** ChatGPT/Codex & Gemini (`src/modules/smt_detector/`, `tests/`) + Claude (Review & `src/core/`)

## 1. Yêu cầu (Requirements)
1. Cài đặt bộ mã hóa `PolicyIR` → ràng buộc `z3-solver` trong `src/modules/smt_detector/`.
2. Cài đặt mô-đun **cắt tỉa công thức theo đồ thị phụ thuộc thuộc tính** (lấy cảm hứng từ `LEOPARD`, IEEE IWQoS 2025) để loại bỏ ràng buộc không giao nhau trước khi gọi Z3.
3. Cài đặt bộ phát hiện bất thường Tầng 1 (`Shadowing`, `Conflict`, `Full/Partial Redundancy` đơn & đa luật, `Correlation/Generalization`, `Unsatisfiable`) và Tầng 2 (`Incompleteness`).
4. Chạy đối chứng **có vs. không cắt tỉa** trên `ABAC-AnomalyBench` (`5` tập `ABAC Lab` + tập tổng hợp `500–2,000` luật).

## 2. Phạm vi Đọc & Ghi
- **Read Scope:** `_ai/RULES.md`, `_ai/ARCHITECTURE.md`, `_ai/DECISIONS.md` (`DEC-002`), `src/contracts/*.py`, `docs/Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md` (`RG3` & `Path 1`).
- **Target Files:** `src/modules/smt_detector/*.py`, `tests/test_smt_detector.py`, `tests/test_pruner_benchmark.py`.
- **Out of Scope:** `src/contracts/` (chỉ đọc), `src/modules/optimizer/`, `src/modules/evaluator/`, `_ai/archive/`.

## 3. Skills Cần dùng
- [`_ai/skills/task-handoff.md`](../../skills/task-handoff.md)
- [`_ai/skills/experiment-verification.md`](../../skills/experiment-verification.md)

## 4. Tiêu chí Nghiệm thu & Giả thuyết Kiểm định (*H1*)
- **Giả thuyết *H1*:** Tiền cắt tỉa theo đồ thị phụ thuộc thuộc tính giảm thời gian kiểm chứng Z3 **ít nhất `25%`** trên tập nhiều thuộc tính không giao nhau (`E-Document`, `Workforce`, và tập tổng hợp `>= 500` luật) mà giữ **`Recall = 100%`** so với Z3 không cắt tỉa.
- **Kill Criteria:** Nếu bước cắt tỉa không cải thiện tốc độ giải Z3 hoặc gây **âm tính giả dù chỉ 1 ca** (`Recall < 100%`) → loại bỏ mô-đun cắt tỉa theo đúng `DEC-002`, chuyển sang tối ưu trực tiếp trên phân đoạn/FDD.
