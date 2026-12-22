# SOP: Kiểm chứng Thực nghiệm & Z3 (`experiment-verification`)

Áp dụng cho `TASK-02`, `TASK-03`, `TASK-04` (có thể kết hợp `.agents/skills/verify-results/SKILL.md` và `.agents/skills/statistical-analysis/SKILL.md`).

## Checklist Bắt buộc
1. **Khóa tính tất định:** Ghi rõ `seed`, phiên bản Python và `z3-solver` trong log kết quả.
2. **Kiểm chứng Lớp A (`UNSAT`):** Với mọi biến đổi tối ưu cấu trúc (`P -> P'`), chạy bộ kiểm chứng $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$ trên Z3. Kết quả khác `unsat` (ví dụ `sat` kèm phản ví dụ hoặc `unknown`) phải đánh dấu lỗi nghiêm trọng.
3. **Kiểm chứng Lớp B (`must-allow`):** Mọi yêu cầu trong tập `must-allow` phải trả về `Permit` trên $P'$; báo cáo đồng thời `minimal perturbation` (edit distance / relative patch size) và độ giảm `Permissiveness`.
4. **Kiểm định giả thuyết & Kill Criteria:**
   - *H1 (`TASK-02`):* Đo thời gian Z3 có vs. không cắt tỉa phụ thuộc thuộc tính; đối chiếu ngưỡng `>= 25%` và `Recall = 100%`. Nếu âm tính giả `>= 1` ca → kích hoạt Kill Criteria.
   - *H2 (`TASK-03`):* Đo mức giảm `WSC` và số luật dư thừa kèm `100%` `UNSAT`.
5. **Trung thực số liệu:** Mọi bảng tổng hợp trong `docs/` hoặc báo cáo phải trích xuất trực tiếp từ output chạy thật; không nội suy hay làm tròn che giấu ca thất bại.
