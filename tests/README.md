# `tests/` — Kiểm thử Tự động (`pytest`)

Bộ kiểm thử cho các module trong `src/` được chia theo 3 lớp:
1. **Unit tests:** Kiểm tra `parser`, `benchmark`, `smt_detector`, `optimizer`, `evaluator` độc lập qua `src/contracts/`.
2. **SMT Property tests:** Xác minh mọi phép tối ưu Lớp A đều đạt $\text{UNSAT}(\llbracket P \rrbracket \oplus \llbracket P' \rrbracket)$ và mọi phép sửa Lớp B bảo toàn 100% tập `must-allow`.
3. **Reproducibility tests:** Xác minh `ABAC-AnomalyBench` cho đầu ra giống hệt nhau khi khóa cùng `seed`.

Chạy toàn bộ bằng lệnh: `pytest`
