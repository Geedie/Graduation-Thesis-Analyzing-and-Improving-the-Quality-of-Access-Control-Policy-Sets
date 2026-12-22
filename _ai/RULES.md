# RULES.md — Luật Chung Duy Nhất cho 3 AI (Claude, Gemini, ChatGPT/Codex)

Tài liệu này là hiến chương vận hành duy nhất của toàn bộ hệ thống `_ai/`. Mọi AI phải tuân thủ tuyệt đối.

---

## 1. Phạm vi Đọc & Ghi (Read / Write Scope)

1. **Tuân thủ `spec.md`:** Chỉ đọc các tệp nằm trong `Read Scope` và chỉ chỉnh sửa các tệp trong `Target Files` của task đang làm. Tuyệt đối không chạm `Out of Scope`.
2. **Cấm đọc tự ý `_ai/archive/` và `references/`:** Chỉ được phép đọc khi `spec.md` liệt kê tường minh đường dẫn cần đọc.
3. **Vùng nháp cách ly:** Mọi log thử nghiệm, script nháp, kết quả chạy tạm phải đặt trong `_ai/sandbox/{claude,gemini,gpt}/` (không commit vào Git).

## 2. Quyền Sở hữu Theo Vai trò (Ownership)

| Thư mục / Tệp | Claude | Gemini | ChatGPT / Codex |
| :--- | :---: | :---: | :---: |
| `src/contracts/` | **Ghi (Độc quyền)** | Chỉ đọc | Chỉ đọc |
| `src/core/` | **Ghi (Ưu tiên)** | Theo `spec.md` | Theo `spec.md` |
| `src/modules/<assigned>/` | Theo `spec.md` | Theo `spec.md` | Theo `spec.md` |
| `tests/` | Ghi | Ghi | Ghi |
| `_ai/RULES.md`, `DECISIONS.md`, `TASKS.md`, `ARCHITECTURE.md` | **Ghi (Độc quyền)** | Chỉ đọc | Chỉ đọc |
| `_ai/archive/` | **Quản lý chuyển DONE** | Cấm tự ý đọc | Cấm tự ý đọc |
| `_ai/tasks/<id>/{HANDOFF,discuss,review}.md` | Ghi | Ghi | Ghi |

## 3. Giao thức Giao tiếp & Bàn giao

- **`discuss.md`:** Thảo luận giải pháp kỹ thuật theo chủ đề. **Tối đa 1 lượt / mỗi AI / mỗi chủ đề** để tránh vòng lặp vô tận; Claude chốt phương án cuối cùng (hoặc ghi vào `DECISIONS.md` nếu là quyết định cấp dự án).
- **`review.md`:** Kiểm chéo code/test bắt buộc gắn đúng 1 trong 3 nhãn:
  - `[BLOCKER]`: Lỗi logic, vi phạm `contracts/`, sai ngữ nghĩa SMT/thuật toán, thiếu test kiểm chứng bắt buộc → Không được phép `DONE`.
  - `[WARN]`: Rủi ro hiệu năng, edge-case chưa phủ, thiếu docstring/xử lý lỗi → Nên sửa trước khi đóng task.
  - `[NIT]`: Góp ý đặt tên, format, tối ưu nhỏ → Tùy chọn.
- **`HANDOFF.md`:** Trước khi kết thúc mỗi phiên làm việc, AI phải ghi 1 mục mới gồm: `(1) Đã làm gì`, `(2) Lệnh test/kiểm chứng đã chạy & kết quả thực tế`, `(3) Bước tiếp theo & ai nhận`.

## 4. Quy tắc Liêm chính Nghiên cứu (Đề tài 1)

1. **Phân tầng nguồn tài liệu (Source Tiering):**
   - *Tier 1 (Primary):* Chuẩn NIST/OASIS và bài báo bình duyệt (48 công trình trong `docs/Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md` + `ABAC Lab` SACMAT 2025).
   - *Tier 2 (Secondary):* Đối chiếu web học thuật/kỹ thuật 2024–2026.
   - *Tier 3 (Preprint):* Tiền ấn phẩm arXiv (`PolicySummarizer` 2025, `RegoMender` 2026) và ghi chú đơn nguồn (`FLoC 2026`). **Không** trích dẫn Tier 3 như chân lý đã bình duyệt.
2. **Tách bạch Lớp A vs. Lớp B:**
   - **Lớp A (Bảo toàn ngữ nghĩa 100%):** Bắt buộc có chứng minh $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$ bằng Z3 cho mọi phép khử dư thừa / tái cấu trúc.
   - **Lớp B (Bảo toàn ý định bảo mật):** Bắt buộc kiểm chứng 100% tập `must-allow`, đo `minimal perturbation` và độ giảm `Permissiveness`.
3. **Tính tái lặp (Reproducibility):** Mọi bộ sinh đột biến (`ABAC-AnomalyBench`) và thực nghiệm phải khóa random seed cố định, ghi rõ phiên bản Python/`z3-solver`, và không được báo cáo số liệu ước lượng như kết quả chạy thật.
4. **Quy ước ngôn ngữ:** Tài liệu nghiên cứu & điều phối (`docs/`, `_ai/`) dùng **tiếng Việt** chuẩn thuật ngữ; mã nguồn Python, tên lớp/hàm, docstring và test (`src/`, `tests/`) dùng **tiếng Anh**.
