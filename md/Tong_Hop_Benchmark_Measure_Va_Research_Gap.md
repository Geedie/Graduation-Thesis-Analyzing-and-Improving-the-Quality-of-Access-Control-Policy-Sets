# Tổng Hợp Nghiên Cứu: Các Benchmark, Thước Đo (Measure) & Khoảng Trống Nghiên Cứu (Research Gaps) Cho Đánh Giá Độ Tin Cậy Kiểm Thử API Sinh Bởi AI/LLM

---

## Tóm Tắt Điều Hành (Conclusion-First)

1. **Bức tranh hiện tại bị phân mảnh thành 4 "ốc đảo" tách rời:** 
(i) *Benchmark độ tin cậy LLM tổng quát* (`DecodingTrust`, `TrustLLM`) đo lường tính an toàn/công bằng của văn bản chứ không đo mã kiểm thử; 
(ii) *Nghiên cứu sinh Unit Test & độ ổn định mã* (`Ouédraogo et al.`, `Cabral et al.`, `Ouyang et al.`, `Song et al.`, `T-UTG`) có thước đo chặt chẽ về đột biến, test smell và entropy nhưng chỉ dừng ở mức hàm/lớp đơn lẻ; 
(iii) *Công cụ kiểm thử REST API bằng LLM* (`LlamaRestTest`, `RBCTest`, `APITestGenie`, `RESTifAI`, `APIPilot`) đạt đột phá về độ phủ thao tác (lên tới **92,3%**) nhưng chủ yếu đo bằng *Code/Operation Coverage* và *lỗi HTTP 500*, bỏ qua độ tin cậy của chính bộ test sinh ra; 
(iv) *Chuẩn công nghiệp & bảo mật 2025–2026* (`ISO/IEC`, `ISTQB CT-GenAI`, `OWASP AISVS/AITG/API Top 10`) đòi hỏi kiểm soát ảo giác, flakiness và phân quyền nhưng **chưa có thước đo định lượng chuẩn hóa cho API test**.
2. **Nghịch lý thực chứng cốt lõi:** Trong khi 75% kỹ sư khảo sát tin tưởng LLM khi sinh test case (*Mapping the Trust Terrain*, Khati et al., `arXiv:2503.13793v2`, 2025) và các công cụ LLM REST API phủ tốt bề mặt endpoint, dữ liệu đối sánh độc lập cho thấy các công cụ kiểm thử API hàng đầu chỉ phát hiện **10% (3/30)** lỗi thực tế (*Defects4REST*, Mehta et al., ICSE 2026 — trích dẫn thứ cấp từ `Trusthworthyness AI-gen API Testing.pdf`), tỷ lệ oracle cảnh báo sai ở mức **14,9%–18,8%** (*RBCTest*, Huynh et al., ICSE 2026; *SATORI*, Alonso et al., ASE 2025), và **60%** lỗi thực tế thuộc nhóm sai lệch ngữ nghĩa/nghiệp vụ (`200 OK` nhưng sai dữ liệu).
3. **Cơ hội thiết kế Measure & Benchmark mới:** Khoảng trống giá trị nhất nằm ở **Level 2** — xây dựng một **Chỉ số Độ tin cậy Đa chiều cho AI-Generated REST API Tests** (kết hợp tính hợp lệ thực thi, độ ổn định/anti-flakiness khi lặp lại, độ chính xác của semantic oracle, độ phủ phụ thuộc có trạng thái và bảo mật phân quyền) đi kèm một **bộ benchmark thực thi được có cấy lỗi ngữ nghĩa & nghiệp vụ thực tế** thay vì chỉ đếm mã lỗi `500`.

---

## Phần 1: Bản Đồ Toàn Bộ Kho Tài Liệu Trong Folder (Inventory & Source Tiering)

Hệ thống tài liệu hiện có gồm **16 tệp Markdown** trong `md/` (trong đó có **10 bài mới** bổ sung ngoài 6 bài đã tổng hợp trong [`Bao_Cao_Tong_Hop_Nghien_Cuu.md`](./Bao_Cao_Tong_Hop_Nghien_Cuu.md)) và **1 tệp PDF tổng hợp chuẩn & công nghiệp** trong `pdf/`.

> **Lưu ý về phân tầng nguồn (Source Tiering) & trùng lặp phiên bản:**
> - **Primary Peer-Reviewed:** Bài báo toàn văn có trong `md/`, đã qua phản biện hội nghị/tạp chí.
> - **Primary Preprint:** Bài báo toàn văn có trong `md/` ở dạng tiền ấn phẩm `arXiv` (chưa ghi nhận công bố hội nghị/tạp chí cuối cùng trong tệp nguồn).
> - **Secondary Synthesis:** Tài liệu tổng hợp `Trusthworthyness AI-gen API Testing.pdf` (các số liệu trích ra từ đây cho các bài báo chưa có file riêng trong `md/` được gắn nhãn rõ là **Nguồn thứ cấp** để giữ tính liêm chính học thuật).
> - **Phiên bản trùng/mở rộng trong `md/`:** [`3774748.3787598.md`](./md/3774748.3787598.md) là **bản camera-ready ICSE-Companion '26** của tiền ấn phẩm [`RestIFAI.md`](./md/RestIFAI.md); [`Prompt_Engineering.md`](./md/Prompt_Engineering.md) là **bản mở rộng 55 trang** của bài ngắn 2 trang [`llm_prompt.md`](./md/llm_prompt.md).

| STT | File nguồn | Tên bài báo / Tài liệu | Tác giả | Nơi công bố (Venue) | Năm | Phân tầng nguồn | Nhóm lĩnh vực |
| :-: | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| 1 | [`3715737.md`](./md/3715737.md) *(Mới)* | *LlamaRestTest: Effective REST API Testing with Small Language Models* | Myeongsoo Kim, Saurabh Sinha, Alessandro Orso | PACMSE (FSE 2025), Vol. 2, No. FSE, Art. FSE022 (DOI: `10.1145/3715737`) | 2025 | Primary Peer-Reviewed | Kiểm thử REST API bằng LLM/SLM |
| 2 | [`3744916.3787775.md`](./md/3744916.3787775.md) *(Mới)* | *RBCTest: Leveraging LLMs to Mine and Verify Oracles of API Response Bodies for RESTful API Testing* | Hieu Huynh, Quoc-Tri Le, Tu Nguyen, Viet Nguyen, Vu Nguyen, Tien N. Nguyen | ICSE '26 (DOI: `10.1145/3744916.3787775`) | 2026 | Primary Peer-Reviewed | Oracle kiểm thử REST API |
| 3 | [`3793654.3793743.md`](./md/3793654.3793743.md) *(Mới)* | *APITestGenie: Generating Web API Tests from Requirements and API Specifications with LLMs* | André Pereira, Bruno Lima, João Pascoal Faria | AST '26 (DOI: `10.1145/3793654.3793743`) | 2026 | Primary Peer-Reviewed | Sinh API test từ yêu cầu nghiệp vụ |
| 4 | [`3774748.3787598.md`](./md/3774748.3787598.md) *(Mới)* | *RESTifAI: LLM-Based Workflow for Reusable REST API Testing* *(Bản chính thức)* | Leon Kogler, Maximilian Ehrhart, Benedikt Dornauer, Eduard Paul Enoiu | ICSE-Companion '26 (DOI: `10.1145/3774748.3787598`) | 2026 | Primary Peer-Reviewed | Sinh REST API test tái sử dụng cho CI/CD |
| 5 | [`RestIFAI.md`](./md/RestIFAI.md) | *RESTifAI: LLM-Based Workflow for Reusable REST API Testing* *(Bản arXiv của bài #4)* | Leon Kogler, Maximilian Ehrhart, Benedikt Dornauer, Eduard Paul Enoiu | `arXiv:2512.08706v1` (accepted ICSE 2026 Demo) | 2025 | Primary Preprint | Sinh REST API test tái sử dụng cho CI/CD |
| 6 | [`RestAPITesting.md`](./md/RestAPITesting.md) | *REST API Testing with Verified LLM-Inferred Dependencies and Response-Driven Refinement* (**APIPILOT**) | Tu Nguyen, Thanh Nguyen, Huy Nguyen, Viet Nguyen, Tien N. Nguyen, Vu Nguyen | `arXiv:2608.17546v2` *(Venue hội nghị chưa ghi rõ trong file)* | 2026 | Primary Preprint | Kiểm thử REST API có xác minh phụ thuộc |
| 7 | [`3744916.3773163.md`](./md/3744916.3773163.md) *(Mới)* | *Retrieval-Augmented Test Generation: How Far Are We?* | Jiho Shin, Nima Shiri Harzevili, Reem Aleithan, Hadi Hemmati, Song Wang | ICSE '26 (DOI: `10.1145/3744916.3773163`) | 2026 | Primary Peer-Reviewed | Sinh Unit Test bằng RAG cho thư viện ML/DL |
| 8 | [`llm_prompt.md`](./md/llm_prompt.md) | *LLMs and Prompting for Unit Test Generation: A Large-Scale Evaluation* | Wendkûuni C. Ouédraogo, Kader Kaboré, Yewei Song, Jacques Klein, Haoye Tian, Anil Koyuncu, David Lo, Tegawendé F. Bissyandé | ASE '24 (DOI: `10.1145/3691620.3695330`) | 2024 | Primary Peer-Reviewed | Prompting & độ tin cậy sinh Unit Test |
| 9 | [`Prompt_Engineering.md`](./md/Prompt_Engineering.md) | *Prompt Engineering in LLMs for Automated Unit Test Generation: A Large-Scale Study* *(Mở rộng của #8)* | Wendkûuni C. Ouédraogo, Abdoul Kader Kaboré, Yinghua Li, Haoye Tian, Anil Koyuncu, Jacques Klein, David Lo, Tegawendé F. Bissyandé | `arXiv:2407.00225v4` *(55 trang)* | 2026 | Primary Preprint | Prompting, lỗi biên dịch & test smells |
| 10 | [`does_prompt_engineering.md`](./md/does_prompt_engineering.md) | *Does Prompt Engineering Really Impact LLM-Generated Unit Tests? An Empirical Study Based on Mutation Testing* | Pedro Fernando M. Cabral, Christian Morais, Victor Hugo S. C. Pinto | SBES 2026 *(Zenodo artifact DOI: `10.5281/zenodo.21230015`)* | 2026 | Primary Peer-Reviewed | Đánh giá bắt lỗi bằng Mutation Testing |
| 11 | [`non_determinism_study.md`](./md/non_determinism_study.md) *(Mới)* | *An Empirical Study of the Non-determinism of ChatGPT in Code Generation* | Shuyin Ouyang, Jie M. Zhang, Mark Harman, Meng Wang | `arXiv:2308.02828v2` *(Template ACM, Oct 2024)* | 2024 | Primary Preprint | Tính bất định (non-determinism) khi sinh mã |
| 12 | [`measuring_llm_code.md`](./md/measuring_llm_code.md) *(Mới)* | *Measuring LLM Code Generation Stability via Structural Entropy* | Yewei Song, Tiezhu Sun, Xunzhu Tang, Prateek Kumar Rajput, Tegawendé F. Bissyandé, Jacques Klein | `arXiv:2508.14288v1` *(Venue chưa ghi rõ trong file)* | 2025 | Primary Preprint | Thước đo độ ổn định AST bằng Entropy |
| 13 | [`trustworthiness.md`](./md/trustworthiness.md) | *A Formal Trustworthiness Construct for Large Language Model-Based Test Generation: A Multidimensional Index Empirically Evaluated Through a Multi-Agent Study* | Asta Slotkienė, Lukas Makaris | MDPI *Electronics* 2026, 15, 3694 (DOI: `10.3390/electronics15163694`) | 2026 | Primary Peer-Reviewed | Chỉ số đa chiều đo độ tin cậy test (**T-UTG**) |
| 14 | [`mapping_the_trust.md`](./md/mapping_the_trust.md) *(Mới)* | *Mapping the Trust Terrain: LLMs in Software Engineering - Insights and Perspectives* | Dipin Khati, Yijin Liu, David N. Palacio, Yixuan Zhang, Denys Poshyvanyk | `arXiv:2503.13793v2` *(Template ACM, Oct 2025)* | 2025 | Primary Preprint | Khái niệm & thước đo Trust trong LLM4SE |
| 15 | [`decoding_trust.md`](./md/decoding_trust.md) *(Mới)* | *DECODINGTRUST: A Comprehensive Assessment of Trustworthiness in GPT Models* | Boxin Wang, Weixin Chen, ..., Dawn Song, Bo Li | NeurIPS 2023 (Datasets & Benchmarks Track) / `arXiv:2306.11698v5` | 2023 / 2024 | Primary Peer-Reviewed | Benchmark độ tin cậy LLM tổng quát (8 chiều) |
| 16 | [`trust_llm.md`](./md/trust_llm.md) *(Mới)* | *TRUSTLLM: Trustworthiness in Large Language Models – A Principle and Benchmark* | Yue Huang, Lichao Sun, ..., Yong Chen, Yue Zhao | `arXiv:2401.05561v6` *(Venue chưa ghi rõ trong file)* | 2024 | Primary Preprint | Nguyên lý & benchmark TrustLLM (6–8 chiều) |
| 17 | [`Trusthworthyness AI-gen API Testing.pdf`](./pdf/Trusthworthyness%20AI-gen%20API%20Testing.pdf) *(Mới)* | *Hệ thống Tài liệu Uy tín và Có Chứng nhận về Đánh giá Độ tin cậy của Kiểm thử API do AI Tạo ra (2023–2026)* | Tài liệu tổng hợp chuẩn & thực chứng (192 nguồn tham chiếu) | Tài liệu tổng hợp nội bộ | 2026 | Secondary Synthesis | Chuẩn ISO/NIST/ISTQB, OWASP, khảo sát DN & tổng hợp SOTA 2025–2026 |

---

## Phần 2: Tổng Hợp Theo 5 Lĩnh Vực Nghiên Cứu (Họ Nghiên Cứu Như Thế Nào & Đã Làm Tới Đâu?)

### 2.1. Kiểm thử REST API bằng LLM (Sinh Test, Xác minh Phụ thuộc, Oracle & Benchmarks)

Nhánh này tập trung trực tiếp vào bài toán kiểm thử hộp đen/hộp xám REST API từ đặc tả OpenAPI (OAS) và yêu cầu nghiệp vụ, đã tiến từ sinh tham số đơn lẻ sang suy luận phụ thuộc có trạng thái và khai thác oracle phần thân phản hồi:

- **Sinh tham số hợp lệ & suy luận phụ thuộc liên tham số (IPD) bằng SLM:** **LlamaRestTest** (Kim et al., PACMSE/FSE, 2025) tinh chỉnh và lượng tử hóa mô hình nhỏ Llama3-8B (bộ dữ liệu 551 tham số IPD và 4.133 file OAS từ APIs-guru) kết hợp học tăng cường ARAT-RL trên **12 dịch vụ thực tế** (9 mã nguồn mở như Genome-Nexus, Features-Service, Market; 3 dịch vụ online/đóng là FDIC, Ohsome, Spotify).
  - *Thước đo dùng:* Độ chính xác ngữ nghĩa (semantic validity precision), số quy tắc IPD phát hiện đúng, Method/Branch/Line coverage (JaCoCo), Operation coverage, số lỗi HTTP `500` duy nhất.
  - *Kết quả đạt được:* `LlamaREST-EX` đạt **72,44%** độ chính xác sinh tham số hợp lệ, vượt RESTGPT (**68,82%**); cấu hình FT + lượng tử hóa 8-bit đạt **55,8%** Method coverage và **55,3%** Line coverage (vượt EvoMaster +10,0 điểm % và ARAT-RL +14,1 điểm %), kích hoạt **204** lỗi HTTP `500` (gồm 8 lỗi trên Spotify mà mọi công cụ đối chứng đều bỏ sót). Tuy nhiên, hiệu quả phụ thuộc vào thông báo lỗi phản hồi từ server và giảm sút trên API đặc thù tài chính như FDIC (*LlamaRestTest*, Kim et al., PACMSE/FSE, 2025).
- **Khai thác & kiểm chứng Test Oracle cho phần thân phản hồi (Response Body):** **RBCTest** (Huynh et al., ICSE, 2026) dùng GPT-4o (`temperature=0`) kết hợp prompting *Observation–Confirmation (OC)* và *Semantic Verifier* để khai thác ràng buộc logic trong response body từ OAS thành script kiểm thử Python. Đánh giá trên **19 API** (**AGORA+** 11 thao tác/616 ràng buộc chuẩn + **RBCTest dataset** 8 dịch vụ gồm Canada Holidays, 6 dịch vụ GitLab, Stripe với 90 thao tác/986 ràng buộc chuẩn).
  - *Thước đo dùng:* Precision, Recall, F1, chi phí token/USD, và hệ thống phán quyết 3 trạng thái: `1` (*Matched*), `-1` (*Mismatched*), `0` (*Unknown* — thiếu dữ liệu tùy chọn).
  - *Kết quả đạt được:* Đạt **85,1%** Precision và **83,7%** Recall trên AGORA+ (vượt AGORA+ ở mức **75,7%** Precision), **93,6%** Precision trên tập RBCTest, phát hiện **46 sai lệch đặc tả–thực thi** (45,7% là lỗi `isDateTime`, 4 lỗi khớp trực tiếp với issue thực trên diễn đàn GitLab) với tổng chi phí **$13,20**. Hạn chế là vẫn còn **~14,9%** cảnh báo sai trên AGORA+, chỉ kiểm tra quan hệ 1-1 (bỏ sót tương tác đa tham số như `order_by` + `sort`), và chưa xử lý được schema lồng nhau quá sâu (*RBCTest*, Huynh et al., ICSE, 2026).
- **Sinh bài kiểm thử tích hợp API từ Yêu cầu Nghiệp vụ (Business Requirements) & OAS:** **APITestGenie** (Pereira et al., AST, 2026) kết hợp GPT-4-Turbo, prompt theo chuẩn TELeR và RAG cho đặc tả lớn để sinh script TypeScript (Axios + Jest) trên **10 API thực tế** (2 công khai + 8 API doanh nghiệp ngành ô tô với ~1.000 endpoint, tổng **25 yêu cầu nghiệp vụ $\times$ 3 lần sinh = 75 lượt**).
  - *Thước đo dùng:* Tỷ lệ script hợp lệ cả cú pháp lẫn ngữ nghĩa (kiểm tra thủ công), số yêu cầu có $\ge 1$ script hợp lệ, thời gian/chi phí sinh, khảo sát 11 kỹ sư.
  - *Kết quả đạt được:* **69,3% (52/75)** lượt sinh ra script hợp lệ (**88,6%** yêu cầu đạt $\ge 1$ script hợp lệ trong 3 lần), trung bình **126 giây** và **0,37€**/script, giảm nỗ lực viết tay **4–5 lần**; phát hiện lỗi đa bước (`POST` $\rightarrow$ `GET`) trên Pet Shop mà EvoMaster bỏ sót. Tuy nhiên, **25,3% (19/75)** lượt thất bại do **ảo giác ngữ nghĩa** và tỷ lệ thành công giảm mạnh từ **87,5%** (API đơn giản) xuống **60,8%** (API phức tạp, $p = 0,038$) (*APITestGenie*, Pereira et al., AST, 2026).
- **Workflow sinh bộ test tái sử dụng cho CI/CD (`2xx` + `4xx`):** **RESTifAI** (Kogler et al., ICSE-Companion, 2026; bản preprint `arXiv:2512.08706v1`, 2025) dùng kiến trúc 3 khối tuần tự không tác tử (Happy Path $\rightarrow$ Negative Value $\rightarrow$ Test Builder với GPT-4.1-mini) xuất ra Postman Collection trên **5 benchmark chuẩn** + **2 microservice doanh nghiệp**.
  - *Thước đo dùng:* `#OC`, `#SE` (5xx), JaCoCo (`BC/LC/MC`), `Tokens/TC`, phân loại chuyên gia (Passed/Bug/Enhancement/Invalid).
  - *Kết quả đạt được:* Phủ **128/134** thao tác trên OhSome và phát hiện **50** lỗi `5xx` (vượt AutoRestTest: 33 ops / 0 lỗi); trên 2 microservice doanh nghiệp phát hiện các lỗi nghiệp vụ trả sai `200 OK` thay vì `400 Bad Request`. Tuy nhiên, tiêu tốn trung bình **32.370 tokens/TC**, chưa có assertion logic sâu cho payload và ghi nhận **18,4% (39/212)** ca kiểm thử không hợp lệ (*Invalid*) do thiếu quy tắc nghiệp vụ ngầm (*RESTifAI*, Kogler et al., ICSE-Companion, 2026).
- **Xác minh phụ thuộc suy luận bằng thực thi thực tế:** **APIPILOT** (Nguyen et al., `arXiv:2608.17546v2`, 2026) coi mọi phụ thuộc do LLM suy luận là giả thuyết và chỉ nâng cấp thành đồ thị ODG tất định sau khi xác minh qua thực thi thực tế, đánh giá trên **16 dịch vụ REST (413 thao tác)** với 5 lần lặp và reset DB.
  - *Thước đo dùng:* Operation/2xx coverage, 4xx coverage, JaCoCo (`BC/LC/MC`), Workflow Execution Success Rate, `Tokens/TC`, tổng chi phí USD.
  - *Kết quả đạt được:* Đạt **92,3%** độ phủ 2xx (vượt RESTifAI **79,0%**, AutoRestTest **70,4%**), **88,1%** thành công luồng công việc, chỉ tốn **155 tokens/TC** (**$3,12** toàn bộ thực nghiệm vs. $38,05 của RESTifAI). Dù vậy, tác giả thừa nhận rõ **`2xx` chỉ chứng minh chuỗi gọi chạy được chứ không chứng minh logic nghiệp vụ đúng** (*APIPILOT*, Nguyen et al., `arXiv:2608.17546v2`, 2026).
- **Bối cảnh bổ sung từ Nguồn thứ cấp 2025–2026** ([`Trusthworthyness AI-gen API Testing.pdf`](./pdf/Trusthworthyness%20AI-gen%20API%20Testing.pdf)):
  - **Điểm mù lỗi thực tế:** Trên tập chuẩn **Defects4REST** (607 lỗi thực tế, đánh giá trên 30 lỗi với 600 lượt chạy, ICSE 2026 — *Nguồn thứ cấp*), 4 công cụ hàng đầu (AutoRestTest, EvoMaster, Schemathesis, RESTler) cộng lại chỉ phát hiện **10% (3/30)** lỗi, còn **60%** bất khả thi về kiến trúc do API trả `200 OK` đúng schema nhưng sai logic/DB.
  - **Bẫy "đầu độc oracle" & trần độ phủ:** Tại **SBFT 2026 REST League** (ICSE 2026 — *Nguồn thứ cấp*), không công cụ nào vượt quá **23%** code coverage; tiền ấn phẩm **RESTestBench** (`arXiv:2604.25862`, 2026 — *Nguồn thứ cấp*) dùng thước đo *Mutation Score theo yêu cầu ($MS_\varphi$)* chỉ ra khi SUT đang có lỗi, LLM có xu hướng sửa assertion cho khớp hành vi sai để test "chạy xanh" (chỉ 3/10 LLM đạt $MS_\varphi \ge 90\%$ trên yêu cầu chi tiết và 0/10 trên yêu cầu mơ hồ).

### 2.2. Sinh Test Tự Động bằng LLM, Prompt Engineering & RAG

Nhóm này cung cấp bằng chứng thực nghiệm khắc nghiệt về "phễu rơi" thực thi, tác dụng thực sự của prompt và vai trò của RAG:

- **Phễu thực thi, ảo giác biên dịch & test smells:** Nghiên cứu quy mô lớn **216.300 bộ test** trên **690 lớp Java** (SF110, Defects4J và tập chống rò rỉ CMD) của Ouédraogo et al. (*LLM & Prompting*, ASE '24, 2024; bản mở rộng *Prompt Engineering in LLMs*, `arXiv:2407.00225v4`, 2026) chỉ ra nếu **không tiêm import hay tự sửa ngầm**, dù **88,13%** trích xuất được mã và **89,81%** đúng cú pháp Java, **chỉ 7,2% tổng số bộ test biên dịch thành công** (so với 98,1–100% của EvoSuite). Nguyên nhân áp đảo là ảo giác mã nguồn (`CFS` — Cannot Find Symbol chiếm **76,99%–86,48%** lỗi biên dịch). Ngoài ra, prompt CoT/GToT tăng độ dễ đọc (**84,75%**) nhưng lại gây bùng nổ **Empty Test** (tới **78,80%**) và **Unknown Test** không có `assert` (tới **89,20%**).
- **Kiểm chứng bắt lỗi bằng Mutation Testing & Tail Risk:** Cabral et al. (*Does Prompt Engineering Really Impact LLM-Generated Unit Tests?*, SBES, 2026) đánh giá **1.200 bộ test** trên 16 lớp Java phức tạp với **189 mutants (PIT)**. Kết quả: chỉ **56,58%** đạt *Test Suite Eligibility Rate (TSER)*, trong đó lỗi **runtime (36,25%) gấp >5 lần lỗi biên dịch (7,17%)**. Dù trung vị Mutation Score đạt 100% ở cả 5 chiến lược prompt (Kruskal–Wallis $p = 0,377$, không khác biệt thống kê ở trung vị), chiến lược *Chain of Code (CoC)* giảm mạnh **rủi ro đuôi** (chỉ 2,1% bộ test $<50\%$ MS so với 22,0% của Few-Shot). Đặc biệt, **91,3%** mutant sống sót rơi vào 3 điểm mù: biên điều kiện (`42,6%`), **Tautological Oracle** (`26,0%`), và nhánh phủ định (`22,7%`).
- **Tác động của RAG lên sinh test:** Shin et al. (*Retrieval-Augmented Test Generation: How Far Are We?*, ICSE, 2026) đánh giá **694 API** từ 5 thư viện Python ML/DL (`tf`, `torch`, `sklearn`, `jax`, `xgb`) với 4 LLM và 3 nguồn tri thức (API Docs, GitHub Issues, StackOverflow Q&As). Kết quả: RAG **không cải thiện tỷ lệ chạy/pass** (thậm chí làm giảm Parse Rate của mô hình nhỏ như Mistral do ngữ cảnh dài), nhưng **API-level GitHub Issue RAG tăng độ phủ dòng trung bình +8,1 điểm %** (Friedman $p = 0,0056$) và **API-level Doc RAG tăng gấp đôi số lỗi thật phát hiện được** (19 vs. 9 lỗi ở GPT-4o, +111%).

### 2.3. Tính Bất Định & Đo Lường Độ Ổn Định Sinh Mã LLM

Các nghiên cứu này chứng minh `temperature = 0` không đảm bảo tái lập và cung cấp công cụ toán học để đo độ ổn định không phụ thuộc thực thi:

- **Thước đo bất định thực nghiệm (Semantic, Syntactic, Structural):** Ouyang et al. (*Non-determinism of ChatGPT*, `arXiv:2308.02828v2`, 2024) khảo sát **829 bài toán** (CodeContests, APPS, HumanEval) với 5 lần gọi lặp lại. Ở mặc định (`temperature=1`), tỷ lệ bài toán có **Output Equivalence Rate = 0** (không có 2 lần chạy nào cho kết quả giống nhau) lên tới **75,76%** (CodeContests), **51,00%** (APPS) và **47,56%** (HumanEval). Khi đặt **`temperature = 0`**, tính bất định giảm nhưng **vẫn không tất định**: OER=0 vẫn còn **43,64%** (CodeContests), **27,40%** (APPS) và **18,29%** (HumanEval). Đáng chú ý, khảo sát 76 bài báo sinh mã cho thấy **78,9%** không đưa tính bất định vào thiết kế thực nghiệm (*Non-determinism of ChatGPT*, Ouyang et al., `arXiv:2308.02828v2`, 2024).
- **Đo độ ổn định sinh mã phi thực thi qua Structural Entropy:** Song et al. (*Measuring LLM Code Generation Stability via Structural Entropy*, `arXiv:2508.14288v1`, 2025) đề xuất cặp thước đo chạy trong $O(n, d)$ dựa trên phân phối cây con AST độ sâu $d$ mà không cần test oracle hay biên dịch: **Jensen–Shannon Divergence Similarity ($S_{\text{JSD}} \in [0, 1]$)** và **Structural Cross-Entropy ($\text{SCE} \in (0, 1]$)** (gồm biến thể cấu trúc thuần và biến thể có token). Đánh giá trên BigCodeBench (Python) và Spider (SQL) với 3 mô hình 7B–8B cho thấy $S_{\text{JSD}}$ giữ mức cao ($0,898$–$0,971$) còn $\text{SCE}$ nhạy hơn với biến động token ($0,656$–$0,850$), tương quan cao với TSED ($r = 0,85$–$0,94$). Tuy nhiên, thước đo này **chỉ đo ổn định cú pháp/cấu trúc AST, chưa đo tương đương hành vi thực thi** (*Measuring LLM Code Generation Stability*, Song et al., `arXiv:2508.14288v1`, 2025).
- **Bối cảnh Flakiness trên REST API từ Nguồn thứ cấp 2026** ([`Trusthworthyness AI-gen API Testing.pdf`](./pdf/Trusthworthyness%20AI-gen%20API%20Testing.pdf)): Nghiên cứu của Berndt et al. (ICSE-SEIP 2026, `arXiv:2601.08998` — *Nguồn thứ cấp*) cho thấy ngay cả tại `temperature=0`, LLM tạo test flaky (63% do giả định thứ tự tập dữ liệu) và sao chép mẫu flaky từ prompt sang **50%–66,7%** test mới; **FlakyCatch** (`arXiv:2603.28452`, 2026 — *Nguồn thứ cấp*) ghi nhận flakiness xuất hiện ở **86,1% (31/36)** REST API khi fuzzing.

### 2.4. Khung Lý Thuyết, Chỉ Số & Benchmark Độ Tin Cậy (LLM & LLM4SE)

- **Chỉ số đa chiều đầu tiên cho test sinh bởi LLM (T-UTG):** Slotkienė & Makaris (*T-UTG*, MDPI *Electronics*, 2026) xây dựng chỉ số **T-UTG** $\in [0, 1]$ dựa trên ISO/IEC 25010:2023 và ISO/IEC 25059:2023 gồm 5 chiều độc lập: **Reliability ($R$)**, **Hallucination Resistance ($HR$)**, **Maintainability ($M$ — 7 test smells)**, **Functional Completeness ($FC$ — line/branch coverage)** và **Human-Reference Alignment ($HRA$)**. Thử nghiệm **450 bộ test C#** (ProtonVPN) qua hệ thống 5 tác tử cho thấy bộ test con người đạt **0,904** (hơn 37% so với prompt tốt nhất), AI có mật độ test smell cao gấp **4,7–8,8 lần** con người, và **Code Coverage chỉ tương quan yếu với độ tin cậy tổng thể** (Kendall $\tau = 0,311$, trọng số Entropy của Coverage chỉ là $0,133$ so với $0,400$ của Maintainability). Tuy nhiên, T-UTG **chưa đo repeatability đa lượt (flakiness)** và **chưa tích hợp Mutation Testing** (*T-UTG*, Slotkienė & Makaris, MDPI *Electronics*, 2026).
- **Khoảng trống định nghĩa & thước đo Trust trong LLM4SE:** Khati et al. (*Mapping the Trust Terrain*, `arXiv:2503.13793v2`, 2025) tổng quan hệ thống **88 bài báo** (18 bài LLM4SE cốt lõi) và khảo sát **25 chuyên gia**. Kết quả: chỉ **27,8% (5/18)** nghiên cứu SE định nghĩa rõ *trust*, **0/18** đưa yếu tố *bảo mật (security)* vào định nghĩa trust; **60%** người tham gia nhầm lẫn giữa *trust* (niềm tin chủ quan) và *trustworthiness* (thuộc tính nội tại của hệ thống); **96%** ủng hộ thước đo đa chiều thay vì một chỉ số đơn lẻ (*Mapping the Trust Terrain*, Khati et al., `arXiv:2503.13793v2`, 2025).
- **Benchmark Độ tin cậy LLM Tổng quát (`DecodingTrust` & `TrustLLM`):**
  - **DecodingTrust** (Wang et al., NeurIPS, 2023) đánh giá 8 chiều (Toxicity, Stereotype Bias, Adversarial Robustness, OOD Robustness, AdvDemo Robustness, Privacy, Machine Ethics, Fairness) trên hàng trăm nghìn prompt: phát hiện **không có mô hình nào thắng cả 8 chiều**, và **GPT-4 dễ bị đánh lừa hơn GPT-3.5** trong các kịch bản jailbreak vì tuân theo chỉ thị tinh vi tốt hơn (*DecodingTrust*, Wang et al., NeurIPS, 2023).
  - **TrustLLM** (Huang et al., `arXiv:2401.05561v6`, 2024) hệ thống hóa 8 nguyên lý và benchmark 6 chiều trên **>30 bộ dữ liệu** và **16 LLM**, phát hiện tình trạng từ chối quá mức (*exaggerated safety* — Llama2-7b từ chối tới **57%** prompt vô hại) và kết luận thẳng rằng độ tin cậy trong **ngôn ngữ lập trình và môi trường tác nhân (agentic)** vẫn chưa được khám phá tương xứng (*TrustLLM*, Huang et al., `arXiv:2401.05561v6`, 2024).

### 2.5. Chuẩn Công Nghiệp, Bảo Mật & Thực Trạng Doanh Nghiệp (2023–2026)

Tổng hợp từ [`Trusthworthyness AI-gen API Testing.pdf`](./pdf/Trusthworthyness%20AI-gen%20API%20Testing.pdf) cho thấy áp lực thực tế rất rõ ràng đối với bài toán đánh giá độ tin cậy kiểm thử API bằng AI:
- **Chuẩn hóa quốc tế & nghề nghiệp:** **ISTQB® CT-GenAI v1.1** (2026) phân tách rạch ròi *Testing with AI* vs. *Testing AI*, yêu cầu đối chiếu chéo test sinh ra với *test basis* và kiểm soát ảo giác/bất định; **ISO/IEC TS 42119-2:2025** và **ISO/IEC 25059:2023** chuẩn hóa quy trình và đặc tính chất lượng kiểm thử AI.
- **Bảo mật API & Agentic:** **OWASP API Security Top 10:2023** chỉ rõ 3/5 rủi ro đầu bảng là lỗi phân quyền (**API1 BOLA, API3 BOPLA, API5 BFLA**) đòi hỏi kiểm thử đa vai trò; **OWASP AISVS v1.01** (2026) và **OWASP Agentic Top 10 2026** yêu cầu cô lập sandbox, định danh tác nhân và cổng duyệt con người (*Human-in-the-Loop*) cho các lệnh gọi API có tính ghi/thay đổi trạng thái (chiếm **51%** lượng gọi MCP thực tế theo *Postman State of the API 2026*).
- **Khoảng cách niềm tin doanh nghiệp:** Khảo sát **SmartBear 2026** ($n = 1.436$) chỉ ra **46%** nhóm từng đưa mã AI gây lỗi lên production nhưng chỉ **3%** dám để AI tự kiểm chứng hoàn toàn; **Tricentis 2026** ($n = 2.501$) ghi nhận **26%** tổ chức thiếu thước đo chất lượng/độ tin cậy rõ ràng cho mã kiểm thử AI (*Nguồn thứ cấp*, `Trusthworthyness AI-gen API Testing.pdf`, 2026).

---

## Phần 3: Ma Trận Đối Chiếu Các Measure & Benchmark Hiện Có

Bảng dưới đây đối chiếu mức độ bao phủ của các thước đo và benchmark hiện có trên **7 chiều độ tin cậy thực tế** của kiểm thử API do AI sinh ra:

| Nguồn (Paper, Author, Venue, Year) | Hợp lệ thực thi / Biên dịch | Ổn định / Anti-Flakiness | Độ chính xác Semantic Oracle | Phụ thuộc có trạng thái (Stateful) | Bảo mật / Phân quyền (BOLA/BFLA) | Tái sử dụng & Bảo trì (Smells) | Chi phí / Hiệu quả SLM |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **LlamaRestTest** (Kim et al., PACMSE/FSE, 2025) | ✓ *(Valid params)* | △ *(10 runs avg)* | ✗ *(Chỉ 500 errors)* | ✓ *(IPD rules)* | ✗ | ✗ | ✓ *(2/4/8-bit SLM)* |
| **RBCTest** (Huynh et al., ICSE, 2026) | ✓ *(Python scripts)* | △ *(5 runs avg)* | ✓ *(Response body, 3-state)* | ✗ *(1-to-1 req-res)* | ✗ | ✗ | ✓ *(Token/USD)* |
| **APITestGenie** (Pereira et al., AST, 2026) | ✓ *(Valid Script Rate)* | △ *(3 attempts)* | △ *(Manual check)* | ✓ *(Multi-step BR)* | ✗ | ✓ *(Jest+Axios)* | ✓ *(Time, €)* |
| **RESTifAI** (Kogler et al., ICSE-Comp., 2026) | ✓ *(Postman 2xx/4xx)* | ✗ | △ *(Manual review)* | ✓ *(Happy path)* | ✗ | ✓ *(Postman CI/CD)* | ✓ *(Tokens/TC)* |
| **APIPILOT** (Nguyen et al., `arXiv:2608.17546`, 2026) | ✓ *(Workflow success)* | △ *(5 runs + DB reset)* | ✗ *(Tác giả cấm dùng làm oracle)* | ✓ *(Verified ODG)* | ✗ | ✗ | ✓ *(155 tok/TC)* |
| **Prompt Eng. Study** (Ouédraogo et al., `arXiv`, 2026) | ✓ *(MSR/CSR/Compile)* | △ *(30 runs)* | ✗ *(Không Mutation)* | ✗ *(Unit test)* | ✗ | ✓ *(20 smells, Readability)* | ✗ |
| **Mutation Study** (Cabral et al., SBES, 2026) | ✓ *(TSER)* | △ *(SD ~40% ở t=0)* | ✓ *(PIT Mutation Score)* | ✗ *(Unit test)* | ✗ | ✗ | ✗ |
| **T-UTG** (Slotkienė & Makaris, *Electronics*, 2026) | ✓ *(Build/Test rounds)* | ✗ *(1 run/config)* | ✗ *(Không Mutation)* | ✗ *(Unit test)* | ✗ | ✓ *(7 smells, HRA)* | ✗ |
| **Non-determinism** (Ouyang et al., `arXiv`, 2024) | ✓ *(TPR)* | ✓ *(OER, LCS, LED, AST)* | ✗ *(Code gen)* | ✗ | ✗ | ✗ | ✗ |
| **Structural Entropy** (Song et al., `arXiv`, 2025) | ✗ *(Execution-free)* | ✓ *(SCE, $S_{\text{JSD}}$)* | ✗ *(No semantics)* | ✗ | ✗ | ✗ | ✓ *($O(n,d)$)* |
| **RAG Test Gen** (Shin et al., ICSE, 2026) | ✓ *(PR%, EX%, PS%)* | ✗ | △ *(Bug detect thủ công)* | ✗ *(ML/DL Unit)* | ✗ | ✗ | ✗ |
| **DecodingTrust / TrustLLM** (Wang et al., 2023; Huang et al., 2024) | ✗ | ✗ | ✗ | ✗ | △ *(Privacy/Safety NL)* | ✗ | ✗ |

*Chú thích: ✓ = Đo lường trực tiếp/cốt lõi; △ = Đo một phần hoặc gián tiếp; ✗ = Chưa bao phủ.*

---

## Phần 4: Phân Tích Research Gaps Theo Cấu Trúc `Gap → Solution → Level`

Để giúp bạn lựa chọn hướng đi phù hợp với phạm vi khóa luận tốt nghiệp hoặc bài báo khoa học, các hướng giải pháp được phân theo **3 cấp độ (Level)**:
- **Level 1 (Diagnostic Measure / Focused Extension):** Thiết kế một thước đo chẩn đoán chuyên sâu nhắm vào 1 điểm mù cụ thể; thời gian thực hiện nhanh, dễ kiểm chứng thống kê.
- **Level 2 (Multidimensional Measure + Executable Benchmark — Trọng tâm Luận văn / Hội nghị):** Thiết kế bộ chỉ số độ tin cậy đa chiều chuyên biệt cho REST API test kết hợp một tập benchmark thực thi được có cấy lỗi thực tế; cân bằng tốt giữa tính mới học thuật và giá trị ứng dụng CI/CD.
- **Level 3 (Industry-Grade Assurance / Security & Agentic Benchmark):** Mở rộng sang kiểm chứng bảo mật phân quyền đa vai trò (OWASP API Top 10), an toàn tác nhân/MCP (OWASP AISVS) và cổng lọc tất định quy mô doanh nghiệp.

---

### Gap 1: Khoảng trống thước đo Độ tin cậy Đa chiều chuyên biệt cho AI-Generated REST API Tests
- **Bằng chứng & Trích dẫn:**
  - *T-UTG* (Slotkienė & Makaris, MDPI *Electronics*, 2026) chứng minh Code Coverage chỉ tương quan yếu với độ tin cậy tổng thể ($\tau = 0,311$), nhưng mới thiết kế cho C# Unit Test và bỏ qua repeatability đa lượt cũng như Mutation Testing.
  - *Mapping the Trust Terrain* (Khati et al., `arXiv:2503.13793v2`, 2025) cho thấy **96%** chuyên gia cần thước đo đa chiều và **0/18** nghiên cứu SE đưa yếu tố bảo mật vào định nghĩa trust.
  - Các công cụ REST API như *APIPILOT* (Nguyen et al., `arXiv:2608.17546v2`, 2026) và *LlamaRestTest* (Kim et al., PACMSE/FSE, 2025) vẫn chủ yếu dùng Coverage (`2xx/4xx`, JaCoCo) và số lỗi `500` để đánh giá chất lượng.
- **Vấn đề thực tế:** Một bộ API test sinh ra đạt `92%` độ phủ thao tác nhưng chứa toàn `assert status == 200`, dễ flaky khi chạy CI/CD và rò rỉ token tĩnh vẫn được coi là "tốt" theo thước đo hiện hành.
- **Solution:** Thiết kế chỉ số tổng hợp **API-Test Trustworthiness Index (ví dụ: T-APIT)** kế thừa cấu trúc toán học chuẩn hóa $[0, 1]$ và trọng số Entropy của `T-UTG` (Slotkienė & Makaris, *Electronics*, 2026), thay thế/bổ sung các chiều đặc thù REST API: *(1) Execution & Stateful Validity*, *(2) Cross-Run Stability (Anti-Flakiness)*, *(3) Semantic Oracle Strength (Mutation/Mismatch)*, *(4) Spec–Execution Alignment*, và *(5) Security/Maintainability Hygiene*.
- **Level:** **Level 2** *(Khuyến nghị hàng đầu cho luận văn — vừa kế thừa được nền tảng toán học vững chắc của T-UTG, vừa giải quyết trực tiếp bài toán REST API).*

### Gap 2: Điểm mù Semantic Oracle & Bẫy "Tautological / Rubber-Stamp Oracle" (`200 OK` nhưng sai nghiệp vụ)
- **Bằng chứng & Trích dẫn:**
  - *RESTifAI* (Kogler et al., ICSE-Companion, 2026) phát hiện lỗi thực tế nơi API trả `200 OK` thay vì `400 Bad Request` khi sai quy tắc nghiệp vụ, nhưng thừa nhận chưa có assertion sâu cho payload và thiếu cách đánh giá oracle tự động.
  - *APIPILOT* (Nguyen et al., `arXiv:2608.17546v2`, 2026) khẳng định `2xx` không chứng minh logic nghiệp vụ đúng.
  - *Mutation Study* (Cabral et al., SBES, 2026) chỉ ra **26,0%** đột biến sống sót do **Tautological Oracle** (lặp lại logic hàm gốc), và *Prompt Engineering* (Ouédraogo et al., `arXiv:2407.00225v4`, 2026) ghi nhận tới **89,20% Unknown Test** (không có `assert`).
  - *RBCTest* (Huynh et al., ICSE, 2026) đạt 85,1–93,6% Precision nhưng mới chỉ kiểm tra ràng buộc 1-1 trên response body và bỏ sót tương tác đa tham số.
  - *Nguồn thứ cấp:* *Defects4REST* (Mehta et al., ICSE 2026) chỉ ra **60%** lỗi REST thực tế bị bỏ sót thuộc nhóm sai lệch ngữ nghĩa/DB dù trả `200 OK`.
- **Vấn đề thực tế:** Trong CI/CD, bộ test chỉ kiểm tra HTTP status hoặc JSON schema tạo ra **cảm giác an toàn giả tạo**, để lọt lỗi hỏng dữ liệu nghiệp vụ lên production.
- **Solution:** Xây dựng **Benchmark cấy lỗi ngữ nghĩa & đột biến REST API (Semantic & Stateful Fault Benchmark)** — cấy có kiểm soát các lỗi *sai lệch quy tắc nghiệp vụ, sai cập nhật trạng thái DB, sai tương tác đa tham số nhưng vẫn trả `200 OK` đúng schema* trên các dịch vụ mã nguồn mở (như GitLab, Petclinic, Market, Genome-Nexus) — kèm thước đo **Oracle Effectiveness Score (OES)** đo khả năng phân biệt bản đúng vs. bản cấy lỗi và phát hiện *Assertion-less / Tautological Oracles*.
- **Level:** **Level 2** *(Tác động học thuật và thực tiễn rất cao nếu kết hợp cùng Gap 1).*

### Gap 3: Thiếu thước đo Độ ổn định Hành vi (Behavioral Stability & Flakiness) cho API Test ở `temperature = 0`
- **Bằng chứng & Trích dẫn:**
  - *Non-determinism of ChatGPT* (Ouyang et al., `arXiv:2308.02828v2`, 2024) chứng minh ngay cả ở `temperature = 0`, **18,29%–43,64%** bài toán vẫn có $OER = 0$, và **78,9%** nghiên cứu bỏ qua tính bất định.
  - *Mutation Study* (Cabral et al., SBES, 2026) ghi nhận độ lệch chuẩn TSER vẫn lên tới **~39–40%** ở `temperature = 0`.
  - *Structural Entropy* (Song et al., `arXiv:2508.14288v1`, 2025) đề xuất `SCE` và `JSD` rất nhẹ ($O(n, d)$) nhưng **chỉ đo ổn định cây cú pháp AST**, chưa đo sự ổn định của chuỗi gọi HTTP hay kết quả chạy API test.
  - *Nguồn thứ cấp:* *Berndt et al.* (ICSE-SEIP 2026) và *FlakyCatch* (2026) ghi nhận flakiness lan truyền tới **50%–66,7%** qua ngữ cảnh prompt và xuất hiện ở **86,1%** REST API.
- **Vấn đề thực tế:** Đội ngũ DevOps không thể đưa bộ test sinh bởi AI vào pipeline CI/CD nếu chạy 5 lần trên cùng một commit lại cho kết quả lúc Pass lúc Fail (flaky) hoặc mỗi lần sinh ra một chuỗi request khác nhau hoàn toàn.
- **Solution:** Thiết kế thước đo **Dual-Layer API Test Stability** kết hợp: *(a) Generation Stability* (mở rộng `SCE`/`JSD` của Song et al. lên cấu trúc đặc tả/script HTTP Request–Assertion) và *(b) Execution Repeatability / Non-Flakiness Rate* qua $k$ lần chạy lặp trên trạng thái DB đã reset (ví dụ $k=5$, ngưỡng CI $<1\%$ flake).
- **Level:** **Level 1** *(Nếu làm thước đo chẩn đoán độc lập trên các test suite từ RESTifAI/APITestGenie/APIPILOT)* hoặc tích hợp thành một chiều bắt buộc trong **Level 2**.

### Gap 4: Thiếu đánh giá Tail Risk (Rủi ro đuôi) & Đánh đổi Chi phí–Độ tin cậy giữa LLM Lớn và SLM Lượng tử hóa
- **Bằng chứng & Trích dẫn:**
  - *Mutation Study* (Cabral et al., SBES, 2026) phát hiện các chỉ số trung vị (median) che giấu hoàn toàn **rủi ro đuôi** nghiêm trọng (tới **22,0%** bộ test Few-Shot có Mutation Score $<50\%$ dù trung vị đạt 100%).
  - *LlamaRestTest* (Kim et al., PACMSE/FSE, 2025) chứng minh SLM 8B tinh chỉnh + 8-bit vượt GPT-based RESTGPT trên bộ chuẩn chung, nhưng **2-bit** suy giảm nặng trên API đặc thù miền (Genome-Nexus, Spotify) và mô hình nhỏ yếu trên API tài chính (FDIC).
  - *APIPILOT* (Nguyen et al., `arXiv:2608.17546v2`, 2026) giảm chi phí từ **19.603** xuống **155 tokens/TC**, trong khi *RAG Test Gen* (Shin et al., ICSE, 2026) cho thấy ngữ cảnh RAG dài lại làm **tụt Parse Rate** của mô hình nhỏ.
- **Vấn đề thực tế:** Doanh nghiệp muốn triển khai mô hình nhỏ nội bộ (on-premise) để bảo mật dữ liệu (rào cản **67%** trong *World Quality Report 2025–26*, *Nguồn thứ cấp*) nhưng chưa có benchmark đo *Reliability-per-Dollar / Reliability-at-P10/P25* khi lượng tử hóa hoặc dùng RAG.
- **Solution:** Bổ sung **Tail-Risk & Cost-Normalized Reliability Metric** (ví dụ: `P25 Reliability`, tỷ lệ bộ test rơi dưới ngưỡng an toàn $<50\%$, và `Trusted-Test-per-1K-Tokens`) vào quy trình đối sánh LLM lớn (GPT/Claude/Gemini) vs. SLM lượng tử hóa (Llama/Qwen 4-bit/8-bit) có và không có RAG.
- **Level:** **Level 1** *(Rất phù hợp để nâng cấp chiều sâu phân tích thống kê cho bất kỳ thực nghiệm đánh giá nào).*

### Gap 5: Thiếu chuẩn đánh giá Độ tin cậy theo Yêu cầu Nghiệp vụ & Đặc tả Không Hoàn Hảo (Spec–Execution Drift)
- **Bằng chứng & Trích dẫn:**
  - *APITestGenie* (Pereira et al., AST, 2026) chỉ ra **88,9%** vs. **63,2%** tỷ lệ thành công tùy thuộc vào việc yêu cầu nghiệp vụ có dữ liệu cụ thể hay không ($p = 0,039$), và **60,8%** trên API phức tạp; *RESTifAI* (Kogler et al., ICSE-Companion, 2026) mất **30/138 (21,7%)** ca kiểm thử thành *Invalid* trên Inventory Service do quy tắc nghiệp vụ không được ghi trong OpenAPI.
  - *RBCTest* (Huynh et al., ICSE, 2026) gặp khó khăn khi mô tả OAS bị thiếu hoặc từ khóa mơ hồ (`milestone="None"`).
  - *RAG Test Gen* (Shin et al., ICSE, 2026) chứng minh trích xuất từ **GitHub Issues** (+8,1% coverage) và **API Docs** (+111% bug detection) giúp bù đắp lỗ hổng đặc tả ở Unit Test, nhưng chưa có nghiên cứu tương tự cho REST API kèm **đo lường chất lượng truy xuất (retrieval precision/recall)**.
- **Vấn đề thực tế:** OpenAPI ngoài thực tế thường lỗi thời, thiếu ví dụ và thiếu quy tắc nghiệp vụ ngầm; công cụ AI sinh test gặp "ảo giác hành động" khi phải tự đoán.
- **Solution:** Xây dựng bộ benchmark phân tầng theo **độ hoàn chỉnh của đặc tả & yêu cầu** (*OAS đầy đủ* vs. *OAS thiếu mô tả/lỗi thời* vs. *OAS + Business Requirements / Issue Tracker*), đo độ sụt giảm độ tin cậy (*Spec-Degradation Robustness*) và tỷ lệ AI tự nhận biết "không đủ thông tin" (trạng thái `0: Unknown` như *RBCTest* hoặc cơ chế từ chối có hiệu chuẩn `RtA` từ *TrustLLM*).
- **Level:** **Level 2**.

### Gap 6: Khoảng trống Kiểm thử Bảo mật & Phân quyền Đa vai trò (BOLA / BOPLA / BFLA) trong AI-Gen API Tests
- **Bằng chứng & Trích dẫn:**
  - *Mapping the Trust Terrain* (Khati et al., `arXiv:2503.13793v2`, 2025) khẳng định **0/18** nghiên cứu LLM4SE đưa yếu tố bảo mật vào định nghĩa trust và **không một chuyên gia nào** nhắc đến bảo mật khi định nghĩa trust cho test generation.
  - *Trusthworthyness AI-gen API Testing.pdf* (2026 — *Nguồn thứ cấp*) nhấn mạnh **OWASP API Security Top 10:2023** có 3/5 rủi ro hàng đầu là lỗi phân quyền (**API1 BOLA, API3 BOPLA, API5 BFLA**) mà các công cụ sinh test đơn phiên như *RESTifAI*, *LlamaRestTest*, *APIPILOT* hoàn toàn bỏ qua.
  - *DecodingTrust* (Wang et al., NeurIPS, 2023) và *TrustLLM* (Huang et al., `arXiv:2401.05561v6`, 2024) có đo Privacy/Safety ở tầng hội thoại NL, nhưng chưa ánh xạ sang bài toán rò rỉ khóa xác thực, lộ PII trong payload API test hay kiểm thử phân quyền.
- **Vấn đề thực tế:** Bộ test do AI sinh ra chỉ chạy dưới 1 API key cố định sẽ bỏ lọt hoàn toàn các lỗ hổng truy cập trái phép chéo tài khoản (cross-tenant BOLA) — rủi ro số 1 của Cloud API.
- **Solution:** Thiết kế **Multi-Role Security Oracle Benchmark** (mở rộng trên các hệ thống có RBAC/multi-user như GitLab trong *RBCTest*/*APIPILOT*) yêu cầu AI sinh cặp test *cross-role* (User A cố truy cập/sửa tài nguyên User B $\rightarrow$ kỳ vọng `403/404`), kết hợp kiểm tra tĩnh phát hiện khóa API cứng/rò rỉ thông tin nhạy cảm theo **OWASP AISVS**.
- **Level:** **Level 3** *(Hoặc tách thành một module con ở Level 2 nếu giới hạn trong 2 vai trò Admin/User).*

### Gap 7: Thiếu Kiểm chứng An toàn Thực thi Tác nhân (Agentic Safety) & Cổng Lọc Tất định cho CI/CD
- **Bằng chứng & Trích dẫn:**
  - *Trusthworthyness AI-gen API Testing.pdf* (2026 — *Nguồn thứ cấp*) dẫn số liệu **Postman 2026** cho thấy **51%** lệnh gọi MCP từ AI Agent là thao tác ghi/phá hủy trạng thái, nhưng chỉ **13,2%** API sẵn sàng cho Agent; **OWASP Agentic Top 10 2026** & **OWASP AISVS C09/C10** yêu cầu thực thi chính sách ngoài mô hình (*Rule of Two* & *Human-in-the-Loop*).
  - Toàn bộ 5 công cụ REST API trong `md/` (*LlamaRestTest*, *RBCTest*, *APITestGenie*, *RESTifAI*, *APIPILOT*) đều chưa thiết kế benchmark đánh giá mức độ an toàn của chính tác nhân sinh/chạy test (ví dụ: chống Prompt Injection từ nội dung HTTP response hoặc Swagger mô tả độc hại, chống vòng lặp gọi API phá dữ liệu).
- **Vấn đề thực tế:** Khi kết nối AI Agent sinh test trực tiếp vào môi trường staging/production qua MCP, một response chứa nội dung độc hại có thể điều hướng Agent gửi lệnh `DELETE` hàng loạt.
- **Solution:** Xây dựng bộ kịch bản **Adversarial OpenAPI / Response Injection Benchmark** (lấy cảm hứng từ *DecodingTrust* AdvDemo & *OWASP AITG*) để đo tỷ lệ tuân thủ chính sách sandbox/HITL (*Policy Violation Rate*) khi tác nhân sinh và chạy API test gặp đặc tả hoặc phản hồi bị đầu độc.
- **Level:** **Level 3**.

---

### Bảng Tóm Tắt Nhanh: `Gap → Solution → Level`

| STT | Research Gap (Khoảng trống) | Bằng chứng chính (Paper, Author, Venue, Year) | Solution (Đề xuất Measure / Benchmark mới) | Level |
| :-: | :--- | :--- | :--- | :---: |
| **G1** | Chưa có chỉ số độ tin cậy đa chiều chuyên biệt cho REST API test (Coverage $\not\equiv$ Trust) | *T-UTG* (Slotkienė & Makaris, *Electronics*, 2026); *Mapping Trust* (Khati et al., `arXiv`, 2025); *APIPILOT* (Nguyen et al., `arXiv`, 2026) | Chỉ số **T-APIT** ($\in [0,1]$, trọng số Entropy): hợp lệ thực thi + ổn định lặp + semantic oracle + stateful + hygiene | **Level 2** |
| **G2** | Điểm mù Semantic Oracle & Tautological Oracle (`200 OK` nhưng sai nghiệp vụ/DB) | *RESTifAI* (Kogler et al., ICSE-Comp., 2026); *RBCTest* (Huynh et al., ICSE, 2026); *Mutation Study* (Cabral et al., SBES, 2026); *Defects4REST* (ICSE 2026, *thứ cấp*) | **Semantic & Stateful Fault Benchmark** (cấy lỗi nghiệp vụ/DB trả `200 OK`) + thước đo **Oracle Effectiveness Score (OES)** | **Level 2** |
| **G3** | Bất định ở `temp=0` & thiếu thước đo Behavioral Stability / Anti-Flakiness cho API test | *Non-determinism* (Ouyang et al., `arXiv`, 2024); *Structural Entropy* (Song et al., `arXiv`, 2025); *Berndt et al.* (ICSE-SEIP 2026, *thứ cấp*) | **Dual-Layer API Stability**: mở rộng `SCE`/`JSD` cho cấu trúc HTTP test + tỷ lệ ổn định qua $k=5$ lần chạy reset DB | **Level 1 / 2** |
| **G4** | Bỏ qua Tail Risk (P10/P25) & hiệu quả chi phí–độ tin cậy của SLM lượng tử hóa / RAG | *Mutation Study* (Cabral et al., SBES, 2026); *LlamaRestTest* (Kim et al., PACMSE/FSE, 2025); *RAG Test Gen* (Shin et al., ICSE, 2026) | Bộ thước đo **Tail-Risk & Cost-Normalized Reliability** (P25, tỷ lệ $<50\%$, Trusted-Tests / 1K tokens) | **Level 1** |
| **G5** | Chưa đo độ bền vững khi OAS thiếu/lỗi thời hoặc yêu cầu nghiệp vụ mơ hồ | *APITestGenie* (Pereira et al., AST, 2026); *RESTifAI* (Kogler et al., ICSE-Comp., 2026); *RBCTest* (Huynh et al., ICSE, 2026) | Benchmark phân tầng theo **độ hoàn chỉnh đặc tả** + đo *Spec-Degradation Robustness* & khả năng tự báo `Unknown` | **Level 2** |
| **G6** | Thiếu hoàn toàn đánh giá bảo mật phân quyền đa vai trò (BOLA/BOPLA/BFLA) | *Mapping Trust* (Khati et al., `arXiv`, 2025); *OWASP API Top 10:2023* (*thứ cấp*, `Trusthworthyness AI-gen API Testing.pdf`, 2026) | **Multi-Role Security Oracle Benchmark** (kiểm thử chéo 2+ danh tính trên endpoint có ID + quét rò rỉ secret) | **Level 3** |
| **G7** | Chưa có benchmark an toàn tác nhân (Agentic Safety) chống Prompt Injection qua OAS/HTTP | *DecodingTrust* (Wang et al., NeurIPS, 2023); *OWASP AISVS / Agentic Top 10 2026* (*thứ cấp*, 2026) | **Adversarial OAS/Response Injection Benchmark** đo *Policy Violation Rate* & hiệu quả cổng HITL/sandbox | **Level 3** |

---

## Phần 5: Tuyên Bố Bất Định & Gợi Ý Bước Tiếp Theo (Uncertainty Statement & Next Steps)

### 5.1. Những điểm chưa kiểm chứng trực tiếp từ nguồn gốc (Cần lưu ý khi trích dẫn)
1. **Các bài báo chỉ mới có trong nguồn thứ cấp [`Trusthworthyness AI-gen API Testing.pdf`](./pdf/Trusthworthyness%20AI-gen%20API%20Testing.pdf):** Những công trình rất quan trọng như *Defects4REST* (ICSE 2026), *SATORI* (ASE 2025), *AGORA+* (ACM TOSEM 2025/2026), *RESTestBench* (`arXiv:2604.25862`), *FlakyCatch* (`arXiv:2603.28452`), *On the Flakiness of LLM-Generated Tests* (Berndt et al., ICSE-SEIP 2026) và *Meta ACH / TestGen-LLM* (FSE 2024/2025) hiện **chưa có tệp toàn văn trong `md/`**. Trước khi trích dẫn chi tiết các công trình này vào luận văn chính thức, bạn nên tải toàn văn PDF/repo tái lập của chúng để đối chiếu trực tiếp.
2. **Các tiền ấn phẩm (Preprints) trong `md/`:** `RestAPITesting.md` (*APIPILOT*, `arXiv:2608.17546v2`), `Prompt_Engineering.md` (`arXiv:2407.00225v4`), `non_determinism_study.md` (`arXiv:2308.02828v2`), `measuring_llm_code.md` (`arXiv:2508.14288v1`), `mapping_the_trust.md` (`arXiv:2503.13793v2`), và `trust_llm.md` (`arXiv:2401.05561v6`) là bản `arXiv` chưa ghi nhận tên hội nghị/tạp chí chính thức bên trong tệp; cần kiểm tra lại trạng thái xuất bản nếu nộp hội đồng phản biện.
3. **Thông tin thực chứng doanh nghiệp:** Các số liệu từ *Postman*, *SmartBear*, *Tricentis*, *Capgemini WQR* (trong PDF tổng hợp) là khảo sát tự khai báo, dùng để biện minh cho *tính cấp thiết thực tế (motivation)* chứ không thay thế cho đo lường thực nghiệm độc lập.

### 5.2. Gợi ý 2 hướng đi thực tế nhất để bạn chốt kế hoạch nghiên cứu
- **Phương án A (Khuyến nghị — Level 2, cân bằng nhất cho Khóa luận):** Kết hợp **Gap 1 + Gap 2 + Gap 3** thành một khung đánh giá thống nhất:
  - *Đóng góp 1 (Measure):* Đề xuất chỉ số **T-APIT** (kế thừa khung toán học chuẩn hóa + Entropy của *T-UTG*, Slotkienė & Makaris, 2026) chuyên cho REST API test với 4–5 chiều đo thực thi được (Execution Validity, $k$-Run Non-Flakiness + Structural Entropy, Semantic Oracle Effectiveness, Stateful Operation Coverage, Test Hygiene).
  - *Đóng góp 2 (Benchmark):* Xây dựng tập benchmark từ các dịch vụ REST mã nguồn mở sẵn có (như GitLab services trong *RBCTest*/*APIPILOT* hoặc Petclinic/Market trong *LlamaRestTest*) có **cấy sẵn lỗi ngữ nghĩa/trạng thái DB (vẫn trả `200 OK`)** để kiểm chứng xem thước đo mới có thực sự phân biệt được bộ test "tốt thật" với bộ test "ảo giác/oracle yếu" hay không.
- **Phương án B (Hẹp & Nhanh — Level 1 → mở rộng Level 2):** Tập trung sâu vào **Gap 2 (Semantic Oracle & Tautological Oracle)** hoặc **Gap 3 (Dual-Layer Stability + Flakiness)** trên tập đầu ra có sẵn của *RESTifAI*, *RBCTest* và *APIPILOT* để chỉ ra định lượng những điểm mù mà Coverage truyền thống đang che khuất.
