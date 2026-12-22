# `src/contracts/` — Giao ước Dùng chung (Claude-Only Write)

> **Quy tắc bắt buộc:** Chỉ **Claude** được phép tạo hoặc chỉnh sửa tệp trong thư mục này. **Gemini** và **ChatGPT/Codex** chỉ được đọc (`READ-ONLY`). Nếu cần thay đổi schema, đề xuất trong `_ai/tasks/<TASK-ID>/discuss.md`.

## Các Giao ước Dự kiến (`TASK-01`)

- `PolicyIR`: Biểu diễn trung gian chuẩn hóa cho một tập luật ABAC (metadata, danh sách `Rule`, thuật toán kết hợp / mức ưu tiên).
- `Rule`: `(rule_id, priority, subject_expr, resource_expr, action_expr, condition_expr, effect)`.
- `Anomaly`: Kết quả phát hiện bất thường theo hệ phân loại 2 tầng, 10 lớp (`Conflict`, `Shadowing`, `Redundancy`, `Correlation`, `Unsatisfiable`, `Incompleteness`, ...).
- `RepairResult`: Kết quả tối ưu Lớp A (kèm chứng chỉ `UNSAT`) hoặc sửa chữa Lớp B (kèm `must_allow_verified` và `perturbation_score`).
- `QualityReport`: Báo cáo 6 nhóm chỉ số chất lượng Trước vs. Sau.
