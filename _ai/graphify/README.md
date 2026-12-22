# `_ai/graphify/` — Bản đồ Kiến trúc cho AI Đọc

Thư mục này lưu bản đồ phụ thuộc, luồng dữ liệu và ranh giới hợp đồng dưới dạng cô đọng để các AI (`Claude`, `Gemini`, `ChatGPT/Codex`) định vị nhanh trước khi đọc hoặc sửa code, thay vì quét toàn bộ kho lưu trữ.

## Tệp hiện có

- [`architecture_graph.md`](./architecture_graph.md): Đồ thị luồng dữ liệu 3 lớp, ma trận phụ thuộc `src/` và ánh xạ sang `TASK-01`–`TASK-04`.

## Quy tắc Cập nhật

- Cập nhật lại bản đồ (hoặc chạy lại công cụ/skill `graphify` khi mã nguồn `src/` được triển khai ở `TASK-01`–`TASK-04`) mỗi khi:
  1. Claude thêm hoặc thay đổi kiểu dữ liệu trong `src/contracts/`.
  2. Có module mới hoặc thay đổi cạnh phụ thuộc trong `src/modules/`.
