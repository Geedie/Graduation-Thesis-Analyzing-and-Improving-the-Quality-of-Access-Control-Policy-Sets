# `src/core/` — Lõi Hệ thống & Tích hợp (Ưu tiên Claude)

Thư mục này chứa phần điều phối chung của đường ống 3 lớp:
- Quản lý cấu hình thực nghiệm và khóa `random.seed` bảo đảm tính tái lặp.
- Factory khởi tạo `z3.Solver` với timeout và cấu hình thống nhất.
- Điều phối luồng chạy `Parser -> SMT Detector -> Optimizer (Layer A / Layer B) -> Evaluator`.
