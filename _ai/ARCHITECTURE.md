# ARCHITECTURE.md — Tóm tắt Kiến trúc cho AI

> Kiến trúc chi tiết dạng đồ thị nằm tại [`_ai/graphify/architecture_graph.md`](./graphify/architecture_graph.md) và tài liệu người đọc tại [`docs/arch/system_overview.md`](../docs/arch/system_overview.md).

## 1. Mô hình Tổng thể (3-Layer Z3 SMT — Path 1)
1. **Layer 1 — Policy IR & Benchmark:** Chuẩn hóa `.abac` (`ABAC Lab`) và JSON-ABAC thành `PolicyIR`; sinh tập kiểm chuẩn có nhãn lỗi `ABAC-AnomalyBench`.
2. **Layer 2 — Z3 SMT & Dependency Pruner:** Cắt tỉa ràng buộc theo đồ thị phụ thuộc thuộc tính (`LEOPARD`-inspired), mã hóa sang `z3-solver` để phát hiện bất thường Tầng 1 (xung đột, che khuất, dư thừa, tương quan, vô nghiệm) & Tầng 2 (thiếu hụt).
3. **Layer 3 — Optimizer & Evaluator:**
   - **Lớp A:** Khử dư thừa đơn/đa luật, tối ưu `WSC`, bắt buộc chứng minh `UNSAT(⟦P⟧ ⊕ ⟦P'⟧)`.
   - **Lớp B:** Sửa xung đột & siết đặc quyền bảo toàn `must-allow` với `minimal perturbation`.
   - **Evaluator:** Đo 6 nhóm tiêu chí (Consistency, Minimality/WSC, Permissiveness, Completeness, Semantic Preservation, Mutation Score & PDP Latency).

## 2. Ranh giới Mã nguồn (`src/` & `tests/`)
- `src/contracts/` *(Chỉ Claude sửa)*: `PolicyIR`, `Rule`, `Anomaly`, `RepairResult`, `QualityReport`.
- `src/core/` *(Ưu tiên Claude)*: Orchestrator pipeline, config, quản lý random seed, `z3.Solver` factory.
- `src/modules/parser/`: Đọc `.abac` / JSON-ABAC → `PolicyIR`.
- `src/modules/benchmark/`: Tiêm đột biến có nhãn & sinh tập tổng hợp `500–2,000` luật.
- `src/modules/smt_detector/`: Đồ thị phụ thuộc thuộc tính + bộ mã hóa & phát hiện Z3.
- `src/modules/optimizer/`: Bộ tối ưu Lớp A (`UNSAT`) & sửa chữa Lớp B (`must-allow`).
- `src/modules/evaluator/`: Tính 6 nhóm chỉ số & xuất báo cáo Trước vs. Sau.
- `tests/`: Unit test theo module, property test `UNSAT` và benchmark reproducibility (`pytest`).

## 3. Bất biến Bắt buộc (Invariants)
- Không module nào được import chéo nội bộ module khác khi chưa đi qua `src/contracts/`.
- Mọi kết quả tối ưu Lớp A không có chứng chỉ `UNSAT` hợp lệ đều bị coi là thất bại (`[BLOCKER]`).
- Mọi benchmark phải khóa seed để tái lặp 100%.
