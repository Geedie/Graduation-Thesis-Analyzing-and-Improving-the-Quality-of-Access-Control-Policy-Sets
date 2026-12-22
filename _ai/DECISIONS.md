# DECISIONS.md — Nhật ký Quyết định Kỹ thuật & Nghiên cứu Cấp Dự án

> Chỉ **Claude** cập nhật trạng thái (`ACCEPTED`, `RECOMMENDED`, `OPEN`, `SUPERSEDED`) sau khi đối chiếu tài liệu hoặc chốt với người nghiên cứu.

---

## `DEC-001` — Phạm vi Đề tài 1, Hệ Phân loại Bất thường & 6 Nhóm Tiêu chí
- **Trạng thái:** `ACCEPTED`
- **Bối cảnh:** Triển khai **Đề tài 1: Phân tích và nâng cao chất lượng tập luật chính sách kiểm soát truy cập**.
- **Quyết định:**
  - Chuẩn hóa hệ phân loại **2 tầng, 10 lớp bất thường** (Tầng 1 Cấu trúc & Logic nội tại: Conflict, Shadowing, Full/Partial Redundancy, Correlation & Generalization, Unsatisfiable/Irrelevant, Combining/Indeterminate; Tầng 2 Ngữ nghĩa & Tư thế Bảo mật: Incompleteness, Over-permissiveness, Under-privilege, Multi-step Escalation).
  - Chuẩn hóa **6 nhóm tiêu chí đánh giá** Trước vs. Sau: Consistency ($N_{\text{conf}}, N_{\text{shad}}$), Minimality ($WSC, \Delta WSC_\pi$), Least-Privilege ($\llbracket P \rrbracket$, FPR/FNR), Completeness, Semantic Preservation ($\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$ / relative patch size), và Testing & Latency (Mutation Score, PDP Latency).
- **Nguồn cơ sở:** `docs/Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md` (Mục 3 & Mục 7).

## `DEC-002` — Lựa chọn Hướng Nghiên cứu Chủ đạo: Path 1 (`RG1 + RG3 + RG5`)
- **Trạng thái:** `RECOMMENDED (ACTIVE)`
- **Bối cảnh:** Sau kiểm định phủ định (`falsify`) trên 48+2 công trình đến 12/2026 và chấm điểm Kepner–Tregoe (MUST/WANT), 4 hướng tiềm năng đạt điểm: `Path 1` (302.5/340), `Path 2` (294.5/340), `Path 3` (272.5/340), `Path 4` (269.0/340).
- **Quyết định:** Triển khai chính theo **Path 1**: *Khung Phân tích & Tối ưu Hóa Tập luật ABAC Đa mục tiêu Bảo toàn Ngữ nghĩa bằng Z3 SMT (có Cắt tỉa Phụ thuộc Thuộc tính & Bộ Kiểm chuẩn Đột biến `ABAC-AnomalyBench`)*.
- **Giả thuyết kiểm định & Kill Criteria:**
  - *H1:* Cắt tỉa theo đồ thị phụ thuộc thuộc tính giảm thời gian Z3 `>= 25%` trên tập đa thuộc tính/quy mô lớn (`E-Document`, `Workforce`, `>= 500` luật) với `Recall = 100%`. **Kill Criteria:** Nếu không cải thiện tốc độ hoặc gây âm tính giả dù chỉ 1 ca → bỏ mô-đun cắt tỉa, chuyển tối ưu trực tiếp trên FDD/phân đoạn.
  - *H2:* Đường ống Lớp A giảm `WSC` và số luật dư thừa trên tập tiêm lỗi trong khi giữ `100%` tương đương ngữ nghĩa $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$.
- **Nguồn cơ sở:** `docs/Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md` (Mục 3.1–3.3).

## `DEC-003` — Ngăn xếp Công nghệ Thực nghiệm (Tech Stack)
- **Trạng thái:** `ACCEPTED`
- **Quyết định:** Sử dụng **Python 3.11+**, **`z3-solver`** (SMT), và **`pytest`** (kiểm thử tự động). Không phụ thuộc API trả phí cho đường ống cốt lõi `Path 1`, bảo đảm 100% khả năng tái lặp cục bộ.

## `DEC-004` — Tách bạch Nghiêm ngặt Lớp A và Lớp B
- **Trạng thái:** `ACCEPTED`
- **Quyết định:** Mọi thuật toán tối ưu cấu trúc (`Lớp A`) không được phép làm thay đổi quyết định của bất kỳ yêu cầu nào (chứng minh `UNSAT` bắt buộc). Mọi thuật toán sửa xung đột / thu hẹp đặc quyền (`Lớp B`) phải tách module/chế độ riêng, có tập ràng buộc `must-allow` và đo `minimal perturbation`.

## `DEC-005` — Hai Tham số Mở Cần Người Nghiên cứu Chốt
- **Trạng thái:** `OPEN`
- **Nội dung cần chốt (theo Mục 4 `Nghien_Cuu_Research_Gap_Va_Dinh_Huong.md`):**
  1. **(a) Ngôn ngữ chính sách đích chính thức:** Mặc định thiết kế `PolicyIR` cho `.abac` (`ABAC Lab`) + JSON-ABAC; giữ khả năng mở rộng sang `XACML 3.0`, `AWS IAM/Cedar`, hoặc `OPA/Rego` nếu người nghiên cứu đổi trọng tâm.
  2. **(b) Có mở rộng sang `Path 2` (`LLM + SMT` Neuro-Symbolic) ở giai đoạn sau hay không:** Chỉ kích hoạt nếu có sẵn LLM API, môi trường `Quacky/ABC` (WSL/Docker) và ngân sách thực nghiệm.
