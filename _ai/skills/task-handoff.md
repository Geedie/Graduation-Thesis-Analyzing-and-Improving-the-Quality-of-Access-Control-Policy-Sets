# SOP: Phối hợp Task & Bàn giao (`task-handoff`)

## 1. Quy trình 5 Bước trên Mỗi Task
1. **Nhận việc (`spec.md`):** Đọc kỹ `Read Scope`, `Target Files`, `Out of Scope`, `Acceptance Criteria` và `Kill Criteria`. Không sửa ngoài `Target Files`.
2. **Thảo luận (`discuss.md`):** Nếu phát hiện thiếu trường trong `src/contracts/` hoặc cần chọn thuật toán, mở một mục mới trong `discuss.md`. Mỗi AI chỉ viết **tối đa 1 lượt** cho mỗi chủ đề; Claude chốt và cập nhật `src/contracts/` nếu cần.
3. **Thực thi & Kiểm thử:** Viết code trong `src/` + test trong `tests/`, chạy `pytest` và lưu log nháp nếu cần vào `_ai/sandbox/<ten_ai>/`.
4. **Kiểm chéo (`review.md`):** AI không trực tiếp viết code sẽ review theo 3 nhãn:
   - `[BLOCKER]` — Bắt buộc sửa trước khi `DONE`.
   - `[WARN]` — Nên sửa hoặc ghi nhận rủi ro.
   - `[NIT]` — Góp ý nhỏ.
5. **Bàn giao (`HANDOFF.md`) & Đóng task:** Ghi rõ việc đã làm, lệnh đã chạy + output thật, việc còn lại. Khi mọi `[BLOCKER]` đã đóng và Acceptance Criteria đạt, Claude cập nhật `_ai/TASKS.md` và chuyển thư mục task sang `_ai/archive/`.
