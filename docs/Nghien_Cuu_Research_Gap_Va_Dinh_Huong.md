# Nghiên cứu Khoảng trống Khoa học (Research Gaps) & Định hướng Nghiên cứu cho Đề tài 1

> **Thời điểm tổng hợp & đối soát:** Tháng 12/2026.  
> **Câu hỏi nghiên cứu trung tâm:** *Trong bài toán phân tích, phát hiện bất thường và nâng cao chất lượng tập luật chính sách kiểm soát truy cập (giai đoạn 2004–2026), đâu là những khoảng trống khoa học thực sự còn tồn tại sau khi đối chiếu phản chứng với các công trình mới nhất (2022–2026), và hướng nghiên cứu nào tối ưu nhất về tính mới, độ chặt chẽ toán học và khả năng thực thi cho Đề tài 1?*
>
> - **SQ1:** Các nút thắt cấu trúc nào đang chia cắt cộng đồng nghiên cứu qua 48 công trình bình duyệt + 2 tiền ấn phẩm trọng tâm?
> - **SQ2:** Sau khi kiểm định phủ định (*falsification*) bằng các công bố mới giai đoạn 2024–2026, giả thuyết khoảng trống nào bị thu hẹp hoặc bác bỏ, và biên giới thực sự của từng khoảng trống nằm ở đâu?
> - **SQ3:** Theo khung sàng lọc **MUST / WANT** (Kepner–Tregoe), hướng nghiên cứu tiềm năng nào phù hợp nhất cho phạm vi Đề tài 1 và đâu là tiêu chí bác bỏ (*kill criteria*) của từng hướng?

---

## Kết luận Cốt lõi (Core Conclusions)

1. **Tồn tại 5 khoảng trống nghiên cứu (`RG1`–`RG5`) đã qua kiểm định phủ định** trên giao điểm giữa kiểm chứng hình thức (SMT/BDD), tối ưu hóa cấu trúc ABAC (`WSC`, `minimal perturbation`) và sửa chữa chính sách tự động (`CEGIS`, `MaxSAT+GNN`, `LLM+SMT`).
2. **Khoảng trống ưu tiên cao nhất (`RG1`) là sự đứt gãy giữa Lớp A và Lớp B:** các phương pháp tối ưu cấu trúc bảo toàn ngữ nghĩa 100% (`WSC`, `XEngine`, `AccessRefinery`) không thu hẹp được lỗi thừa đặc quyền, trong khi các công cụ thu hẹp đặc quyền bằng SMT/Model Counting (`Quacky`, `IAM-PolicyRefiner`, `CloudFix`) chỉ nhắm AWS IAM và bỏ qua tối ưu hóa `WSC` lẫn kiểm soát nhiễu cấu trúc trên mô hình ABAC/XACML đa luật.
3. **Hướng khuyến nghị số 1 cho Đề tài 1 là `Path 1`:** *Khung Phân tích & Tối ưu Hóa Tập luật ABAC Đa mục tiêu Bảo toàn Ngữ nghĩa bằng Z3 SMT (có Cắt tỉa Phụ thuộc Thuộc tính & Bộ Kiểm chuẩn Đột biến ABAC)* — kết nối trực tiếp Công thức 3 lớp (`Hu et al.` + `Z3 SMT` + `Xu & Stoller / ABAC Lab`), khả thi 100% bằng Python + `z3-solver` không phụ thuộc API trả phí.
4. **Hướng mở rộng có tiềm năng công bố cao nhất là `Path 2`:** *Sửa chữa Chính sách Neuro-Symbolic (`SMT-Guided LLM Repair`) có Ràng buộc Nhiễu Tối thiểu & Tối ưu `WSC`*, phù hợp nếu đề tài chấp nhận chi phí gọi LLM và thiết kế vòng kiểm chứng chặt để triệt tiêu ảo giác.

---

## 1. Phân tầng Nguồn & Sổ Kiểm định Phủ định (Source Tiering & Falsification Ledger)

### 1.1. Phân tầng độ tin cậy nguồn tài liệu (tính đến 12/2026)

| Tầng nguồn | Định nghĩa | Tài liệu sử dụng trong phân tích này | Quy tắc sử dụng |
| :--- | :--- | :--- | :--- |
| **Tier 1 (Primary — Bình duyệt & Chuẩn)** | Chuẩn kỹ thuật chính thức (NIST, OASIS) và bài báo bình duyệt ngang hàng (ACM, IEEE, USENIX, Springer, Elsevier, SciTePress, TU Wien). | 48 công trình trong [`Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md`](./Danh_Muc_Tai_Lieu_Nghien_Cuu_Trong_Tam.md) (STT 1–48) + `ABAC Lab` (Bui et al., ACM SACMAT 2025). | Dùng làm bằng chứng chính để thiết lập định nghĩa, số liệu đối chuẩn và khoảng trống. |
| **Tier 2 (Secondary — Đối chiếu trực tuyến 12/2026)** | Tổng hợp tài liệu học thuật & kỹ thuật trực tuyến cập nhật giai đoạn 2024–2026. | Kết quả tra cứu web về `SMT + WSC + minimal perturbation`, `OPA/Rego + SMT/Event-B`, `e-graphs/anti-unification` trong semantic diffing, `CloudFix` và `ABAC Lab`. | Dùng để tìm bằng chứng phản bác (*disconfirming evidence*) nhằm thu hẹp giả thuyết khoảng trống. |
| **Tier 3 (Preprint — Chưa qua bình duyệt)** | Tiền ấn phẩm arXiv hoặc ghi chú hội thảo chưa có bản xuất bản hoàn chỉnh. | `PolicySummarizer` (`arXiv:2510.20692`, 2025), `RegoMender` (`arXiv:2610.29456`, 10/2026) và ghi chú `FLoC 2026` về ngưỡng mở rộng BMC. | Chỉ dùng làm tín hiệu xu hướng hoặc nguồn đơn; **không** dùng làm chân lý duy nhất. |

### 1.2. Sổ Kiểm định Phủ định (Falsification Ledger)

Trước khi chốt danh sách `RG1`–`RG5`, các giả thuyết khoảng trống ban đầu đã được kiểm định đối kháng bằng bằng chứng 2024–2026:

| Giả thuyết ban đầu (Trước kiểm định) | Bằng chứng phản bác tìm thấy (2024–2026) | Kết quả xử lý giả thuyết |
| :--- | :--- | :--- |
| *"Chưa có công cụ phân tích ngữ nghĩa hình thức nào cho OPA/Rego."* | Các tổng hợp 2024–2026 ghi nhận đã có hướng dịch Rego sang SMT (`Z3`/`cvc5`) cho các tập con tĩnh, sử dụng `e-graphs`/anti-unification cho semantic diffing và hướng `Event-B` cho nghĩa vụ trạng thái; đồng thời preprint `RegoMender` (10/2026) đã phân loại 7 lớp lỗi Rego. | **Thu hẹp thành `RG2`:** Khoảng trống thực tế không phải "bằng không", mà là *bài toán phân tích đầy đủ các cấu trúc động của Rego (JSON lồng nhau, mảng/từ điển không bị chặn, gọi hàm/trạng thái ngoài)* và thiếu công cụ sửa chữa đa luật đã qua bình duyệt cho ABAC/XACML ngoài AWS IAM. |
| *"Chưa có bộ dữ liệu chuẩn quy mô lớn cho ABAC."* | `ABAC Lab` (Bui et al., ACM SACMAT 2025) đã hợp nhất 3 bộ chuẩn Xu–Stoller với 2 bộ SaaS lớn hơn (`E-Document`: 25 luật → 32,961 quyền; `Workforce`: 28 luật → 15,858 quyền). | **Thu hẹp thành `RG5`:** Thiếu bộ chuẩn *đã gán nhãn sẵn* các bất thường đa tầng/đa luật (`ground truth` cho xung đột, che khuất, dư thừa đa luật) và vòng khép kín giữa kiểm chứng tĩnh với nhật ký vận hành. |
| *"LLM đã giải quyết tốt việc tóm tắt và sửa chính sách."* | `PolicySummarizer` (arXiv 2025) cho thấy LLM chỉ đạt `59.1%–67.9%` độ chính xác ở mức dự đoán từng yêu cầu; `Prose2Policy` (SECRYPT 2026) ghi nhận mã Rego do LLM sinh dễ hở quyền hoặc thiếu ràng buộc. | **Xác nhận `RG4`:** LLM đứng độc lập không đạt độ tin cậy; khoảng trống nằm ở việc mở rộng kiến trúc `LLM + SMT` (như `CloudFix` 2026) sang bài toán **đa luật ABAC/XACML** với ràng buộc **nhiễu tối thiểu (`minimal perturbation`)** và **`WSC`**. |

---

## 2. Năm Khoảng trống Nghiên cứu Đã Kiểm định (`RG1`–`RG5`)

### `RG1` (Ưu tiên cao nhất): Đứt gãy giữa Tối ưu Cấu trúc Bảo toàn Ngữ nghĩa (Lớp A) và Thu hẹp Đặc quyền Định lượng (Lớp B)

- **Kết luận:** Chưa có khung kỹ thuật thống nhất vừa **tối ưu hóa cấu trúc tập luật** (giảm `WSC`, khử bất thường đa luật theo Lớp A với chứng minh `UNSAT(⟦P⟧ ⊕ ⟦P'⟧)`), vừa **thu hẹp đặc quyền định lượng** (giảm *over-permissiveness* theo Lớp B với ràng buộc `must-allow` và `minimal perturbation`) trên mô hình ABAC/XACML.
- **Bằng chứng đa nguồn:**
  - *Nhánh Lớp A (Primary):* `Hu et al. (IEEE TDSC 2013, STT 21)`, `XEngine (IEEE TC 2011, STT 35)` và `AccessRefinery (ACM FSE 2026, STT 47)` chứng minh rút gọn cấu trúc/ý định tới `~10×` và tăng tốc `1–4` bậc độ lớn, nhưng giữ nguyên ngữ nghĩa nên không sửa được các luật vốn đã cấp thừa quyền.
  - *Nhánh Lớp B (Primary):* `Quacky (ICSE 2022 / ISSTA 2023, STT 16 & 41)`, `IAM-PolicyRefiner (OOPSLA 2024, STT 44)` và `CloudFix (SANER 2026, STT 46)` tập trung vào AWS IAM JSON, định lượng độ mở đặc quyền nhưng không tối ưu hóa độ phức tạp cấu trúc `WSC` hay xử lý xung đột đa tầng `PolicySet/Policy/Rule`.
  - *Nhánh tinh chỉnh ABAC (Primary):* `Karimi et al. (IEEE TDSC 2022, STT 40)` tối ưu $\Delta WSC_\pi$ bằng cắt tỉa tương đồng (`Jaccard > 0.5`) và `Kern et al. (JISA 2022, STT 14)` đề xuất 6 chiều tối ưu với nguyên tắc nhiễu tối thiểu, nhưng cả hai dùng thuật toán heuristic/khai phá từ nhật ký mà không có chứng minh hình thức qua bộ giải SMT.
- **Biên giới thực:** Kết hợp hai mục tiêu này dễ làm xung đột giữa độ gọn (`WSC` thấp bằng luật tổng quát) và tính tối thiểu đặc quyền (luật hẹp, nhiều ngoại lệ); giải quyết bài toán cân bằng Pareto giữa `WSC`, `Permissiveness` và `Minimal Perturbation` dưới sự kiểm chứng của Z3 SMT hiện vẫn còn bỏ ngỏ.

### `RG2`: Khoảng trống Kiểm chứng Đa luật & Tự động Sửa chữa Hình thức cho ABAC/XACML Hiện đại và Cloud-Native (`OPA/Rego`)

- **Kết luận:** Năng lực kiểm chứng và tự động sửa chữa tập luật phân bổ không đều giữa các hệ sinh thái: rất mạnh ở AWS IAM và Cedar, nhưng yếu ở bài toán **đa lỗi trên XACML/ABAC** và **phân tích ngữ nghĩa hoàn chỉnh trên OPA/Rego**.
- **Bằng chứng đa nguồn:**
  - `Cedar (OOPSLA 2024, STT 6)` khả kiểm chứng ngay từ thiết kế nhờ loại bỏ vòng lặp và biên dịch sang SMT chứng minh trong Lean; ngược lại `OPA/Rego` thiếu công cụ kiểm chứng hình thức tích hợp, độ trễ tăng tuyến tính theo số luật và vẫn phụ thuộc kiểm thử thủ công (STT 6, STT 48).
  - Trong `XACML 3.0`, các bộ dịch sang SMT (`X2S`, STT 24; `FACPL`, STT 26) và đồ thị (`HPol`, IJIS 02/2026, STT 34) giải quyết tốt khâu *phát hiện*, nhưng công cụ sửa chữa tự động `XPA` (STT 37) được chính tác giả ghi nhận chỉ xử lý hiệu quả tối đa **2 lỗi đơn giản**.
  - Đối chiếu web (12/2026) xác nhận: các nỗ lực dịch Rego sang SMT hiện chỉ bao phủ phần tĩnh/bị chặn (*bounded*), còn các chính sách Rego dùng JSON động, mảng/từ điển không giới hạn kích thước hoặc dữ liệu trạng thái ngoài vẫn là bài toán mở. `RegoMender` (`arXiv:2610.29456`, Tier 3) mới là tiền ấn phẩm chưa qua bình duyệt.

### `RG3`: Tính Mong manh (Solver Fragility) & Bùng nổ Chi phí SMT trong Vòng lặp Phát hiện–Sửa chữa Đa luật Quy mô lớn

- **Kết luận:** Khi đưa SMT từ bài toán kiểm chứng một lần (*one-shot verification*) vào vòng lặp tối ưu/sửa chữa đa luật (*iterative repair*), chi phí gọi bộ giải tăng phi tuyến và dễ gặp hiện tượng bất ổn thời gian giải (*non-monotonic solver latency*).
- **Bằng chứng đa nguồn:**
  - `Rungta (CAV 2022, STT 25)` báo cáo từ vận hành `1 tỷ` truy vấn SMT/ngày tại AWS: thời gian giải SMT thiếu tính đơn điệu và biến thiên mạnh trước những thay đổi cú pháp rất nhỏ, buộc phải chạy danh mục đa bộ giải (`CVC4 + cvc5`).
  - `LEOPARD (IEEE IWQoS 2025, STT 30)` chứng minh mã hóa logic dư thừa là nguyên nhân chính gây chậm: cắt tỉa dựa trên phụ thuộc cấu trúc–ngữ nghĩa loại `55%–95%` công thức nguyên tử trên thực thể được cắt tỉa (`45%` ở bộ 1, `61%` ở bộ 2), tăng tốc trung bình `1.26–3.08×` (tối đa `1,131.21×`). Tuy nhiên `LEOPARD` mới dừng ở pha kiểm chứng tĩnh chứ chưa tích hợp vào vòng lặp sửa chữa `CEGIS` hay cắt giảm `WSC`.
  - `ABAC Lab (SACMAT 2025)` cho thấy chỉ `25` luật của `E-Document` đã sinh `32,961` quyền thực thi (gấp `196×` `University` và `766×` `Healthcare`); tương tự, ghi chú `FLoC 2026` (Tier 3) lưu ý Bounded Model Checking (`Shevrin & Margalit`, USENIX '23, STT 29) gặp ngưỡng mở rộng khi số thực thể lên hàng trăm–hàng nghìn.

### `RG4`: Sửa chữa Chính sách Neuro-Symbolic (`LLM + SMT`) Chưa Bao phủ ABAC/XACML Đa luật, Nhiễu Tối thiểu và Leo thang Đa bước

- **Kết luận:** Mô hình `LLM + SMT` là hướng đi mới nổi bật nhất giai đoạn 2025–2026 nhưng mới được kiểm chứng trên chính sách đám mây đơn lẻ (`AWS IAM`), chưa giải quyết bài toán ràng buộc đồng thời `must-allow`, `WSC`, `minimal perturbation` và chuỗi leo thang nhiều bước.
- **Bằng chứng đa nguồn:**
  - `CloudFix (IEEE SANER 2026, STT 46)` là khung Neuro-Symbolic đầu tiên cho chính sách đám mây: định vị lỗi bằng `Quacky/ABC`, sinh bản vá bằng LLM và xác minh lặp tối đa $I = 5$ vòng trên `282` chính sách AWS thực tế. Tuy nhiên `CloudFix` hoạt động trên từng chính sách AWS IAM riêng lẻ, chưa tối ưu `WSC` hay xử lý tương tác nhiều tập luật.
  - `IAMPERE (IEEE/ACM ASE 2023, STT 42)` giải bài toán leo thang đặc quyền đa bước bằng `MaxSAT + GAT` (sửa thành công `57.6%` so với `21.6%` của `IAM-Deescalate` trên `1,000` cấu hình tổng hợp), nhưng chưa kết hợp sinh giải pháp mềm dẻo từ LLM hoặc áp dụng cho ABAC đa thuộc tính.
  - `PolicySummarizer` (`arXiv:2510.20692`, Tier 3) cho thấy LLM suy luận đơn lẻ chỉ đạt `59.1%–67.9%` độ chính xác ở mức yêu cầu cụ thể, khẳng định vai trò bắt buộc của bộ kiểm chứng hình thức làm lớp bảo vệ (*guardrail*).

### `RG5`: Thiếu Bộ Kiểm chuẩn Đa tầng Có Nhãn Bất thường (`Labeled Ground Truth`) & Vòng Khép kín Kiểm chứng Tĩnh–Động

- **Kết luận:** Cộng đồng đã có bộ dữ liệu ABAC sạch ở quy mô SaaS (`ABAC Lab`, 2025), nhưng vẫn thiếu bộ kiểm chuẩn công khai có **nhãn lỗi bất thường đa tầng/đa luật** để so sánh công bằng các công cụ phát hiện–sửa chữa, cũng như thiếu cơ chế khép kín giữa kiểm chứng SMT tĩnh và giám sát nhật ký vận hành.
- **Bằng chứng đa nguồn:**
  - `Parkinson & Khan (ACM CSUR 2022/2023, STT 15)` và `Baumer et al. (ACM CSUR 2026, STT 17)` đều chỉ ra sự thiếu chuẩn hóa bộ kiểm chuẩn và thuật ngữ chỉ số giữa học thuật và thực tế vận hành.
  - Ở hướng vận hành động, `P-DIFF (ACM CCS 2019, STT 28)` đạt `86%–100%` recall (`89%` precision) và `OPMonitor (Computers & Security 2025, STT 32)` tăng `1.5×` tỷ lệ phát hiện quyền thừa dư tồn (`<30s` suy diễn, đánh giá mức µs), nhưng các phát hiện từ nhật ký hiện chưa được đưa ngược vào bộ giải SMT để tổng hợp bản vá tối thiểu bảo toàn ngữ nghĩa cho tập luật gốc.

---

## 3. Bốn Hướng Nghiên cứu Tiềm năng & Ma trận Quyết định MUST/WANT

### 3.1. Tiêu chí sàng lọc Kepner–Tregoe (MUST / WANT)

- **Tiêu chí bắt buộc (MUST — Pass/Fail):**
  - `M1:` Đáp ứng đủ 4 mục tiêu & 5 kết quả dự kiến của Đề tài 1 (phân tích cấu trúc, phân loại bất thường, bộ tiêu chí chất lượng, thuật toán xử lý bảo toàn ngữ nghĩa, thực nghiệm Trước vs. Sau).
  - `M2:` Có bộ dữ liệu chuẩn công khai và công cụ mã nguồn mở khả dụng (không phải tự bịa toàn bộ dữ liệu).
  - `M3:` Có cơ chế kiểm chứng hình thức hoặc định lượng khách quan (không chỉ đánh giá cảm tính).
  - `M4:` Khả thi về thời gian, hạ tầng tính toán và phạm vi không phải xây dựng lại toàn bộ hệ thống kiểm soát truy cập.
- **Tiêu chí mong muốn có trọng số (WANT — thang 1–10, đánh giá định tính theo khung Kepner–Tregoe):**
  - `W1` (Trọng số `10`): Tính mới học thuật & mức độ chạm đúng `RG1`–`RG5`.
  - `W2` (Trọng số `9`): Độ chặt chẽ toán học (*soundness* / khả năng chứng minh bảo toàn ngữ nghĩa).
  - `W3` (Trọng số `8`): Mức độ sẵn sàng của công cụ, thư viện Python/Rust/SMT và khả năng tái lặp.
  - `W4` (Trọng số `7`): Tiềm năng mở rộng thành bài báo khoa học (hội thảo/tạp chí).

| Hướng Nghiên cứu | Đánh vào Gap | MUST (`M1–M4`) | `W1` (×10) | `W2` (×9) | `W3` (×8) | `W4` (×7) | Tổng điểm (Max 340) | Xếp hạng |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Path 1:** Khung Phân tích & Tối ưu Hóa ABAC Đa mục tiêu Bảo toàn Ngữ nghĩa bằng Z3 SMT (có Cắt tỉa Phụ thuộc & Bộ Kiểm chuẩn Đột biến) | `RG1 + RG3 + RG5` | **PASS** | 8.5 | **9.5** | **9.5** | 8.0 | **302.5** | **#1 (Khuyến nghị KLTN)** |
| **Path 2:** Sửa chữa Chính sách Neuro-Symbolic (`LLM + SMT`) có Ràng buộc Nhiễu Tối thiểu & Tối ưu `WSC` | `RG4 + RG1` | **PASS** | **9.5** | 8.5 | 7.5 | **9.0** | **294.5** | **#2 (Tiềm năng công bố cao)** |
| **Path 3:** Phân tích Ngữ nghĩa Hình thức (`Bounded SMT + Dependency Graph`) & Tái cấu trúc cho Tập con OPA/Rego | `RG2` | **PASS** | 8.5 | 8.0 | 7.0 | 8.5 | **272.5** | **#3 (Cloud-Native)** |
| **Path 4:** Vòng Khép kín Kiểm chứng SMT Tĩnh & Nhật ký Vận hành khử Bất thường & Quyền dư tồn | `RG5 + RG1` | **PASS** | 8.5 | 8.0 | 7.0 | 8.0 | **269.0** | **#4 (Lai Tĩnh–Động)** |

*(Lưu ý: Điểm số `W1`–`W4` là đánh giá định tính có cấu trúc theo khung Kepner–Tregoe để hỗ trợ ra quyết định, không phải kết quả đo thực nghiệm.)*

---

### 3.2. Chi tiết 4 Hướng Nghiên cứu Tiềm năng

#### Path 1 (Khuyến nghị #1): Khung Phân tích & Tối ưu Hóa Tập luật ABAC Đa mục tiêu Bảo toàn Ngữ nghĩa bằng Z3 SMT

- **Ý tưởng cốt lõi:** Xây dựng công cụ Python + `z3-solver` kết nối trực tiếp **Công thức 3 lớp** (Phân loại bất thường `Hu et al.` + Mã hóa SMT `Turkmen '17 / Zelkova '18` + Tối ưu `WSC` & chuẩn `Xu & Stoller / ABAC Lab`):
  1. Tiền xử lý & **cắt tỉa công thức theo đồ thị phụ thuộc thuộc tính** (lấy cảm hứng từ `LEOPARD`, IWQoS '25) để giảm kích thước ràng buộc Z3 trước khi kiểm tra đa luật.
  2. Phát hiện bất thường Tầng 1 (xung đột, che khuất, dư thừa đơn/đa luật, tương quan/tổng quát hóa, vô nghiệm) và Tầng 2 (thiếu hụt).
  3. **Hai chế độ xử lý rõ ràng:** *Chế độ Lớp A* (khử dư thừa đơn/đa luật, gộp/chuẩn hóa luật độc lập thứ tự và chứng minh 100% $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$); *Chế độ Lớp B* (tách miền/đảo ưu tiên hoặc nới-siết có kiểm soát với ràng buộc `must-allow` và nhiễu chỉnh sửa tối thiểu).
  4. Sinh bộ kiểm chuẩn có nhãn lỗi (**ABAC-AnomalyBench**) bằng tiêm đột biến có kiểm soát lên 5 tập sạch của `ABAC Lab` (`University`, `Healthcare`, `Project Mgmt`, `E-Document`, `Workforce`).
- **Giả thuyết có thể kiểm định/phủ định (Falsifiable Hypothesis):**
  - *H1:* Tiền cắt tỉa theo đồ thị phụ thuộc thuộc tính giúp giảm thời gian kiểm chứng + tối ưu Z3 ít nhất `25%` trên các tập luật có nhiều thuộc tính không giao nhau (`E-Document`, `Workforce`, và tập tổng hợp `≥ 500` luật) mà không làm sai lệch kết quả phát hiện (`Recall = 100%` so với Z3 không cắt tỉa).
  - *H2:* Đường ống tối ưu Lớp A giảm được `WSC` và số luật dư thừa trên tập tiêm lỗi trong khi đạt `100%` tương đương ngữ nghĩa ($\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$).
- **Điều kiện bác bỏ / dừng (Kill Criteria):** Nếu trên bộ `ABAC Lab` + tập tổng hợp `500–1,000` luật, bước cắt tỉa phụ thuộc không cải thiện tốc độ giải Z3 (hoặc gây âm tính giả dù chỉ 1 ca) → loại bỏ mô-đun cắt tỉa, chuyển sang tối ưu trực tiếp trên biểu diễn phân đoạn/FDD.
- **Rủi ro chính:** Số lượng luật gốc của `ABAC Lab` (`5–28` luật) khá nhỏ, cần mở rộng bằng bộ tổng hợp `500–2,000` luật hoặc `XACML Continue/iTrust` để kiểm chứng khả năng mở rộng.

#### Path 2 (Khuyến nghị #2): Sửa chữa Chính sách Neuro-Symbolic (`SMT-Guided LLM Repair`) có Ràng buộc Nhiễu Tối thiểu & Tối ưu `WSC`

- **Ý tưởng cốt lõi:** Kế thừa `CloudFix` (SANER 2026) và `Quacky` (ISSTA 2023), mở rộng theo 2 trục mới: (1) áp dụng cho **ABAC/XACML hoặc bộ 282 AWS IAM policies** với vòng lặp phản hồi `SMT Fault Localization → LLM Candidate Patch → SMT Equivalence / Must-Allow & Permissiveness Verification → WSC & Minimal Perturbation Scoring`; (2) so sánh các chiến lược chọn bản vá tối thiểu (AST edit distance / relative patch size).
- **Giả thuyết có thể kiểm định/phủ định:**
  - *H1:* Vòng phản hồi SMT có ràng buộc `Minimal Perturbation + WSC` đạt tỷ lệ sửa đúng (`pass must-allow/must-deny`) cao hơn rõ rệt LLM đứng độc lập (`PolicySummarizer` 59.1%–67.9%) và cho kích thước bản vá gọn hơn so với `LLM + SMT` không có hàm mục tiêu cấu trúc.
- **Điều kiện bác bỏ / dừng (Kill Criteria):** Nếu tỷ lệ hội tụ trong $I \le 5$ vòng lặp thấp hơn `50%` trên tập kiểm chuẩn hoặc chi phí/độ trễ gọi API LLM vượt ngân sách thực nghiệm → thu hẹp về `Path 1` hoặc chỉ dùng LLM ở bước sinh giả thuyết ngoài vòng lặp.
- **Rủi ro chính:** Phụ thuộc mô hình LLM cụ thể (tính tái lặp theo thời gian nếu API thay đổi) và cần cài đặt môi trường `Quacky/ABC` (C++/SMT chuỗi) trên Windows/WSL.

#### Path 3 (Hướng Cloud-Native): Phân tích Ngữ nghĩa Hình thức (`Bounded SMT + Dependency Graph`) & Tái cấu trúc Tinh gọn cho Tập con `OPA/Rego`

- **Ý tưởng cốt lõi:** Trích xuất đồ thị phụ thuộc quy tắc của `OPA/Rego`, ánh xạ tập con Rego thuần khiết/bị chặn sang `Z3 SMT` để phát hiện luật mâu thuẫn, luật che khuất và luật chết (vượt lên trên kiểm tra cú pháp/style của `opa check` và `Regal`), kết hợp tái cấu trúc tinh gọn có kiểm chứng bằng `opa test` + `SMT`.
- **Giả thuyết có thể kiểm định/phủ định:**
  - *H1:* Bộ phân tích `Dependency Graph + Bounded SMT` phát hiện được các lỗi ngữ nghĩa (xung đột, luật chết) mà `opa check` và `Regal` bỏ sót trên tập mẫu `ACRE` / Kubernetes RBAC-Rego.
- **Điều kiện bác bỏ / dừng (Kill Criteria):** Nếu tỷ lệ quy tắc Rego thực tế sử dụng cấu trúc không thể ánh xạ sạch sang SMT (vòng lặp/đệ quy gián tiếp, hàm ngoại lai) vượt quá `40%` → chuyển hướng sang `Path 1`.
- **Rủi ro chính:** Chưa có bộ chuẩn phân tích ngữ nghĩa đa luật phổ quát bằng `ABAC Lab` hay `Continue/iTrust` (dữ liệu `RegoBench` mới dừng ở preprint).

#### Path 4 (Hướng Lai Tĩnh–Động): Vòng Khép kín Kiểm chứng SMT Tĩnh và Nhật ký Vận hành khử Bất thường & Quyền dư tồn

- **Ý tưởng cốt lõi:** Kết hợp khai phá hành vi thực tế từ nhật ký truy cập (lấy cảm hứng từ `P-DIFF` / `OPMonitor`) để phát hiện quyền thừa dư tồn (*residual over-granted permissions*), sau đó đưa các cặp yêu cầu dư tồn làm đầu vào cho bộ giải `Z3 SMT` nhằm tự động siết chặt luật gốc mà vẫn bảo toàn 100% tập truy cập hợp pháp trong nhật ký.
- **Giả thuyết có thể kiểm định/phủ định:**
  - *H1:* Đường ống khép kín Nhật ký → Z3 SMT thu hẹp đáng kể độ mở đặc quyền so với kiểm chứng tĩnh thuần túy mà không làm tăng tỷ lệ từ chối nhầm (`FNR`) trên tập nhật ký kiểm thử.
- **Điều kiện bác bỏ / dừng (Kill Criteria):** Nếu việc sinh nhật ký mô phỏng quá khớp (*overfitting*) với tập luật cũ khiến mọi quyền thừa thực chất đều bị nhật ký hợp thức hóa → không chứng minh được giá trị thực tế nếu thiếu nhật ký doanh nghiệp thật.

---

### 3.3. Lộ trình Triển khai 4 Giai đoạn cho Phương án Khuyến nghị (`Path 1`)

| Giai đoạn | Mục tiêu cụ thể | Đầu ra kiểm chứng được |
| :--- | :--- | :--- |
| **Giai đoạn 1: Mô hình hóa & Bộ kiểm chuẩn** | Xây dựng bộ phân tích cú pháp `.abac` (từ `ABAC Lab`) và JSON-ABAC về mô hình trung gian `(RuleID, Priority, Subject, Resource, Action, Condition, Effect)`; xây dựng bộ tiêm đột biến có nhãn lỗi (`Shadowing`, `Conflict`, `Redundancy` đơn/đa luật, `Correlation`, `Unsatisfiable`). | Bộ dữ liệu `ABAC-AnomalyBench` (5 tập `ABAC Lab` + tập tổng hợp `500–2,000` luật có nhãn `ground truth`). |
| **Giai đoạn 2: Động cơ Phát hiện Z3 SMT + Cắt tỉa** | Cài đặt mã hóa sang `Z3` (`z3-solver`) + mô-đun cắt tỉa theo đồ thị phụ thuộc thuộc tính; đối chứng `Precision / Recall / F1` và thời gian chạy có vs. không cắt tỉa. | Báo cáo chứng minh `Recall = 100%` trên tập tiêm lỗi và đo mức tăng tốc theo quy mô luật. |
| **Giai đoạn 3: Mô-đun Cải thiện Lớp A & Lớp B** | Cài đặt khử dư thừa đơn/đa luật + chuẩn hóa độc lập thứ tự (Lớp A) và tách miền / đảo ưu tiên tối thiểu (Lớp B); kiểm chứng $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$ cho Lớp A. | Tập luật $P'$ đã tối ưu, kèm chứng chỉ kiểm chứng Z3 và chỉ số `minimal perturbation`. |
| **Giai đoạn 4: Thực nghiệm Trước vs. Sau & Tổng hợp** | Đo trọn bộ 6 nhóm tiêu chí (`N_conf`, `N_shad`, `WSC`, `ΔWSC_π`, `Permissiveness`, `Completeness`, `Mutation Score`, `PDP Latency`) trên `P` và `P'`. | Bảng đối chiếu định lượng Trước vs. Sau cho khóa luận và demo trực tiếp. |

### 3.4. Phân tích Độ nhạy Quyết định (Khi nào nên đổi hướng?)

- Nếu bạn **có sẵn API LLM tốt, quen Docker/WSL** và ưu tiên **công bố bài báo quốc tế theo xu hướng 2025–2026** → chọn **Path 2** (`Neuro-Symbolic LLM + SMT` kế thừa `CloudFix` / `Quacky`).
- Nếu bạn **làm sâu về Kubernetes / DevSecOps** và có tập chính sách `Rego` thực tế → chọn **Path 3**.
- Trong mọi trường hợp còn lại (muốn **an toàn tiến độ, 100% tự chủ mã nguồn Python + Z3, chứng minh toán học chặt chẽ** cho Đề tài 1) → giữ **Path 1**.

---

## 4. Tuyên bố Bất định & Giới hạn (Uncertainty & Invalidation Statement)

1. **Chưa kiểm chứng thực nghiệm tại chỗ:** Báo cáo được tổng hợp từ hệ thống tài liệu trong kho lưu trữ và đối chiếu tìm kiếm web tháng 12/2026; chưa tải và chạy thử mã nguồn của `ABAC Lab`, `Quacky`, `CloudFix` hay `LEOPARD` trên máy cục bộ.
2. **Các điểm phụ thuộc nguồn đơn / tiền ấn phẩm:**
   - Số liệu `59.1%–67.9%` của `PolicySummarizer` (`arXiv:2510.20692`) và `77.9% / 86.4%` của `RegoMender` (`arXiv:2610.29456`) đến từ tiền ấn phẩm arXiv chưa qua bình duyệt.
   - Nhận định về ngưỡng mở rộng BMC trên `FLoC 2026` là ghi chú thứ cấp đơn nguồn trong danh mục tổng hợp.
3. **Điều kiện làm thay đổi kết luận (*Invalidation Conditions*):**
   - Nếu `ABAC Lab` (2025) hoặc các kho mở năm 2026 phát hành bản cập nhật kèm sẵn bộ nhãn bất thường đa luật (`labeled anomalies`), phạm vi `RG5` cần thu hẹp lại.
   - Nếu một công trình bình duyệt mới trong nửa cuối 2026 công bố hệ thống thống nhất `WSC + Minimal Perturbation + SMT Permissiveness` trên ABAC/XACML, `RG1` cần được đánh giá lại theo công trình đó.
4. **Độ tin cậy khuyến nghị vs. Độ mở yêu cầu:**
   - *Độ tin cậy cấu trúc phân tích:* cao (dựa trên đối chiếu chéo 48 công trình bình duyệt + kiểm tra phản chứng 2024–2026).
   - *Độ mở của yêu cầu người dùng:* hiện chưa chốt 2 thông số then chốt là **(a) ngôn ngữ chính sách đích** (`ABAC .abac`, `XACML 3.0`, `AWS IAM/Cedar`, hay `OPA/Rego`) và **(b) có sử dụng LLM API trong chương trình thử nghiệm hay không**. Khi chốt 2 thông số này, có thể khóa ngay lựa chọn giữa `Path 1`, `Path 2` và `Path 3`.
