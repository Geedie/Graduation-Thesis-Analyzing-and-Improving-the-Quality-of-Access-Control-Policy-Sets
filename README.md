# Phân tích và Nâng cao Chất lượng Tập luật Chính sách Kiểm soát Truy cập

Kho lưu trữ nghiên cứu phục vụ **Đề tài 1: Phân tích và nâng cao chất lượng tập luật chính sách kiểm soát truy cập** (*Analysis and Quality Improvement of Access Control Policy Rule Sets*), được tổ chức theo mô hình cộng tác 3 AI (`Claude`, `Gemini`, `ChatGPT/Codex`) với ranh giới điều phối, hợp đồng dữ liệu và kiểm chứng thực nghiệm rõ ràng.

## Mục tiêu & Phạm vi

- **Bốn mục tiêu nghiên cứu & năm kết quả dự kiến:** làm rõ cấu trúc mô hình ABAC và các ngôn ngữ biểu diễn chính sách (`XACML 3.0`/`4.0`, `NGAC`, `AWS IAM`, `Cedar`, `OPA/Rego`, `Casbin`); khảo sát, phân loại bất thường (2 tầng, 10 lớp) và xây dựng bộ 6 nhóm tiêu chí đánh giá chất lượng tập luật; nghiên cứu phương pháp phát hiện bất thường, xung đột và kiểm chứng hình thức; thiết kế giải pháp xử lý, cải thiện tập luật (Lớp A bảo toàn ngữ nghĩa 100% & Lớp B sửa chữa bảo toàn ý định); và triển khai chương trình thử nghiệm thực nghiệm so sánh Trước vs. Sau.
- **Hướng kỹ thuật trọng tâm (`Path 1`):** Khung Python + `z3-solver` 3 lớp kết hợp cắt tỉa phụ thuộc thuộc tính và bộ kiểm chuẩn đột biến `ABAC-AnomalyBench` (đánh vào `RG1 + RG3 + RG5`).
- **Hệ thống tài liệu tham khảo (2004–2026):** 48 công trình bình duyệt ngang hàng + 2 tiền ấn phẩm arXiv tham khảo mở rộng.

## Điều hướng Tài liệu & Giao diện

| Nội dung | Tệp tin | Mô tả |
| :--- | :--- | :--- |
| **Nghiên cứu Research Gap & Định hướng** | [`docs/Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md`](./docs/Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md) | Phân tích 5 khoảng trống (`RG1`–`RG5`), sổ kiểm định phủ định (`falsify`), ma trận MUST/WANT và 4 hướng nghiên cứu (`Path 1`–`Path 4`). |
| **Danh mục Tài liệu Nghiên cứu Trọng tâm** | [`docs/Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md`](./docs/Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md) | Tổng hợp 7 phần: lộ trình 3 thế hệ, 4 nhóm tài liệu, phân loại bất thường, 6 nhóm tiêu chí, công cụ/dataset, 8 bài trọng tâm và công thức 3 lớp. |
| **Tổng quan Kiến trúc Hệ thống** | [`docs/arch/system_overview.md`](./docs/arch/system_overview.md) | Sơ đồ đường ống Z3 SMT 3 lớp, ranh giới module, lộ trình `TASK-01`–`TASK-04` và phân công 3 AI. |
| **Dashboard Tương tác Nghiên cứu** | [`index.html`](./index.html) | Giao diện trực quan hóa lộ trình 2004–2026, kho 48+2 tài liệu (lọc, tìm kiếm & BibTeX), mô phỏng 10 loại bất thường và kiến trúc 3 lớp. |

## Cấu trúc Thư mục Dự án

- `CLAUDE.md`, `GEMINI.md`, `AGENTS.md`: Tệp khởi động (*prime files*) định nghĩa vai trò và trình tự đọc cho từng AI.
- `_ai/`: Hệ thống điều phối chung (`RULES.md`, `DECISIONS.md`, `TASKS.md`, `ARCHITECTURE.md`), bản đồ kiến trúc cho AI (`graphify/`), quy trình chuẩn (`skills/`), thư mục tác vụ (`tasks/`), lưu trữ (`archive/`) và vùng nháp bỏ qua Git (`sandbox/`).
- `src/`: Mã nguồn chính thức (`contracts/` chỉ Claude sửa; `core/` lõi & seed; `modules/` gồm `parser`, `benchmark`, `smt_detector`, `optimizer`, `evaluator`).
- `tests/`: Bộ kiểm thử tự động (`pytest`) cho từng module và chứng minh bất biến SMT.
- `references/`: Kho mã mẫu và dataset đọc-chỉ (đưa vào `.gitignore`, chỉ đọc khi `spec.md` chỉ định).
- `docs/`: Toàn bộ tài liệu nghiên cứu và sơ đồ kiến trúc cho con người đọc.
