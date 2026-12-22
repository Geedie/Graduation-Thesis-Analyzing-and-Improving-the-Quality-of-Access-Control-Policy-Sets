# INDEX.md — Mục lục Tra cứu Quy trình & Skills cho 3 AI

> Khi tác vụ khớp mô tả dưới đây, hãy đọc tệp hướng dẫn tương ứng trước khi thực hiện.

## 1. Quy trình Phối hợp Nội bộ (`_ai/skills/`)

| Tên Skill | Khi nào dùng | Đường dẫn |
| :--- | :--- | :--- |
| `task-handoff` | Bắt đầu/kết thúc phiên làm việc trên một task, thảo luận trong `discuss.md`, hoặc review chéo trong `review.md` | [`_ai/skills/task-handoff.md`](./task-handoff.md) |
| `experiment-verification` | Kiểm chứng chứng chỉ Z3 `UNSAT`, kiểm định giả thuyết `H1`/`H2`, đánh giá Kill Criteria và đối soát bảng số liệu | [`_ai/skills/experiment-verification.md`](./experiment-verification.md) |

## 2. Skills Nghiên cứu Khoa học Hiện có (`.agents/skills/`)

| Tên Skill | Khi nào dùng | Đường dẫn |
| :--- | :--- | :--- |
| `deep-research-framework` | Điều tra chủ đề mới, phân tầng nguồn (Tier 1/2/3), kiểm chứng chéo và viết báo cáo kết luận trước | [`.agents/skills/deep-research-framework/SKILL.md`](../../.agents/skills/deep-research-framework/SKILL.md) |
| `falsify` | Đặt giả thuyết khoa học, tìm bằng chứng phản bác (*disconfirming evidence*) và chốt kết luận có điều kiện bác bỏ | [`.agents/skills/falsify/SKILL.md`](../../.agents/skills/falsify/SKILL.md) |
| `papers-skill` | Tìm kiếm Semantic Scholar, kiểm tra trích dẫn, tải PDF arXiv và trích xuất văn bản PDF | [`.agents/skills/papers-skill/SKILL.md`](../../.agents/skills/papers-skill/SKILL.md) |
| `claimcite` | Kiểm tra độ chính xác trích dẫn, DOI, arXiv ID, phát hiện bài báo bị rút lại (*retraction*) trong bản thảo | [`.agents/skills/claimcite/SKILL.md`](../../.agents/skills/claimcite/SKILL.md) |
| `statistical-analysis` | Chọn kiểm định thống kê, kiểm tra giả định, tính *effect size* và báo cáo chuẩn APA cho thực nghiệm Trước vs. Sau | [`.agents/skills/statistical-analysis/SKILL.md`](../../.agents/skills/statistical-analysis/SKILL.md) |
| `verify-results` | Đối chiếu chỉ số báo cáo trong tài liệu/khóa luận với kết quả chạy thực tế từ mã nguồn | [`.agents/skills/verify-results/SKILL.md`](../../.agents/skills/verify-results/SKILL.md) |
| `research-paper-writing` | Biên tập và nâng cao cấu trúc bài báo / khóa luận khoa học (Abstract, Method, Experiments, Claim-Support) | [`.agents/skills/research-paper-writing/SKILL.md`](../../.agents/skills/research-paper-writing/SKILL.md) |
| `academic-paper-reviewer` | Phản biện đa góc nhìn (5 vai trò) cho bản thảo bài báo hoặc chương khóa luận trước khi nộp | [`.agents/skills/academic-paper-reviewer/SKILL.md`](../../.agents/skills/academic-paper-reviewer/SKILL.md) |
| `avoid-ai-writing` | Rà soát và viết lại văn phong học thuật tự nhiên, loại bỏ câu chữ sáo rỗng nhưng giữ nguyên bằng chứng | [`.agents/skills/avoid-ai-writing/SKILL.md`](../../.agents/skills/avoid-ai-writing/SKILL.md) |
