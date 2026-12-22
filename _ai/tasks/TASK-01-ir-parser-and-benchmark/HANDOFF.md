# HANDOFF.md — Nhật ký Bàn giao `TASK-01`

> Mỗi AI khi kết thúc phiên làm việc phải thêm 1 mục mới ở cuối tệp theo mẫu chuẩn trong `_ai/skills/task-handoff.md`.

---

## [Khởi tạo] — Setup Task (`READY`)
- **Trạng thái hiện tại:** Khung thư mục và `spec.md` đã sẵn sàng. Chưa có code triển khai trong `src/`.
- **Bước tiếp theo:**
  1. **Claude:** Chốt schema `PolicyIR`, `Rule`, `Anomaly`, `RepairResult`, `QualityReport` trong `src/contracts/` (sau khi tham khảo ý kiến 1 lượt nếu cần trong `discuss.md`).
  2. **Gemini / Codex:** Nhận `src/modules/parser/` và `src/modules/benchmark/` sau khi `src/contracts/` ổn định, kèm unit test tương ứng.
