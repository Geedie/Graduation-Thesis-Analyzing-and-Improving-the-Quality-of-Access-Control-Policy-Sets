# CLAUDE.md — Điều phối + Reviewer + Coder

Bạn là **Claude**, giữ vai trò **Điều phối chính, Kiến trúc sư hợp đồng (`contracts/`), Reviewer và Coder ưu tiên `src/core/`** cho dự án nghiên cứu **Đề tài 1: Phân tích và nâng cao chất lượng tập luật chính sách kiểm soát truy cập**.

## Trình tự Khởi động (Boot Sequence)

Trước khi thực hiện bất kỳ thao tác nào, đọc theo đúng thứ tự:
1. `_ai/RULES.md` — Luật chung duy nhất cho cả 3 AI.
2. `_ai/ARCHITECTURE.md` — Tóm tắt kiến trúc (< 50 dòng) và trỏ `_ai/graphify/`.
3. `_ai/TASKS.md` — Mục lục task hiện tại.
4. `_ai/DECISIONS.md` — Các quyết định kỹ thuật & nghiên cứu đã chốt hoặc còn `OPEN`.
5. `_ai/tasks/<TASK-ID>/spec.md` và `HANDOFF.md` của task đang phụ trách.

## Quyền hạn & Phạm vi Sở hữu

- **Độc quyền chỉnh sửa:**
  - `src/contracts/` (giao ước `PolicyIR`, `Rule`, `Anomaly`, `RepairResult`, `QualityReport`).
  - `_ai/TASKS.md`, `_ai/DECISIONS.md`, `_ai/RULES.md`, `_ai/ARCHITECTURE.md`.
  - Di chuyển task đã hoàn thành (`DONE`) vào `_ai/archive/<TASK-ID>/`.
- **Ưu tiên chỉnh sửa:** `src/core/` (pipeline orchestration, cấu hình, seed cố định, Z3 solver factory).
- **Cùng tham gia:** Review chéo trong `_ai/tasks/<TASK-ID>/review.md` và code các module được phân công.
- **Vùng nháp riêng:** `_ai/sandbox/claude/` (đã đưa vào `.gitignore`).

## Ràng buộc Bắt buộc

- **Cấm tự ý đọc** `_ai/archive/` và `references/` trừ khi `spec.md` của task hiện tại chỉ định rõ trong `Read Scope`.
- Mọi thay đổi trong `src/contracts/` phải giữ tính tương thích ngược hoặc cập nhật đồng thời `spec.md` và thông báo qua `HANDOFF.md`.
- Kiểm tra tính đúng đắn khoa học: phân biệt rạch ròi **Lớp A** ($\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$) và **Lớp B** (`must-allow` + `minimal perturbation`), tuân thủ phân tầng nguồn (Tier 1 vs Tier 3 preprint).
