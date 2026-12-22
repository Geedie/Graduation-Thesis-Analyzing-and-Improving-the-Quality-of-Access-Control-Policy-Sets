# TASKS.md — Mục lục Tác vụ Dự án (Đề tài 1 — Path 1)

> Cập nhật trạng thái bởi **Claude**. Quy ước trạng thái: `PLANNED` → `READY` → `IN_PROGRESS` → `IN_REVIEW` → `DONE` → `ARCHIVED`.

| Task ID | Giai đoạn | Mô tả Ngắn | Phụ trách Chính | Reviewer | Trạng thái | Thư mục |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| `TASK-00-setup` | Phase 0 | Tổng hợp 48+2 tài liệu, kiểm định Research Gaps `RG1`–`RG5`, ma trận MUST/WANT & dựng khung 3 AI | Claude + Gemini | — | `ARCHIVED` | [`_ai/archive/TASK-00-setup/`](./archive/TASK-00-setup/) |
| `TASK-01-ir-parser-and-benchmark` | Phase 1 | Định nghĩa `PolicyIR` (`contracts/`), parser `.abac`/JSON-ABAC, bộ tiêm đột biến `ABAC-AnomalyBench` | Claude (`contracts`) + Gemini/Codex | Chéo | `READY` | [`_ai/tasks/TASK-01-ir-parser-and-benchmark/`](./tasks/TASK-01-ir-parser-and-benchmark/) |
| `TASK-02-z3-detector-and-pruner` | Phase 2 | Mã hóa `Z3 SMT`, bộ cắt tỉa phụ thuộc thuộc tính (`LEOPARD`-inspired), phát hiện Tầng 1–2 & kiểm chứng *H1* | Codex / Gemini | Claude | `READY` | [`_ai/tasks/TASK-02-z3-detector-and-pruner/`](./tasks/TASK-02-z3-detector-and-pruner/) |
| `TASK-03-optimizer-and-repair` | Phase 3 | Cài đặt **Lớp A** (tối ưu `WSC`, khử dư thừa, chứng chỉ `UNSAT`) & **Lớp B** (`must-allow`, `minimal perturbation`) | Claude + Gemini | Codex | `PLANNED` | — |
| `TASK-04-metrics-and-experiments` | Phase 4 | Cài đặt 6 nhóm tiêu chí chất lượng, chạy thực nghiệm Trước vs. Sau & xuất bảng khóa luận | Gemini + Codex | Claude | `PLANNED` | — |
