---
trigger: glob
globs: "**/docs/**"
description: Quy ước ngôn ngữ, cấu trúc thư mục, mã truy vết và tiêu chuẩn chất lượng cho toàn bộ tài liệu trong docs/.
---

# Quy ước Tài liệu Dự án (`docs/`)

Áp dụng cho mọi agent khi tạo, chỉnh sửa hoặc rà soát tài liệu trong thư mục `docs/`.

## 1. Ngôn ngữ & Văn phong
- Viết nội dung chính bằng **tiếng Việt** rõ ràng, ngắn gọn, đi thẳng vào vấn đề.
- **Giữ nguyên thuật ngữ chuyên môn tiếng Anh** khi đã quen dùng trong ngành, không dịch cứng (VD: *Epic, User Story, BRD, Spec, Scope, Stakeholder, MoSCoW, Must/Should/Could/Won't, Acceptance Criteria, Given/When/Then, As-Is, To-Be, KPI, ROI, API, Schema, Edge Case, TBD*).
- Dùng cấu trúc bảng, danh sách gạch đầu dòng và sơ đồ Mermaid thay vì đoạn văn dài.

## 2. Cấu trúc Thư mục & Đặt tên
- Dùng `lowercase-kebab-case` cho toàn bộ tên thư mục và tên file (VD: `user-auth`, `user-stories.md`).
- Tài liệu BA đặt theo 2 chế độ:
  - **Project Mode**: `docs/ba/discovery.md`, `docs/ba/plan.md`, `docs/ba/brd.md`, `docs/ba/processes.md`.
  - **Feature / Epic Mode**: `docs/ba/epics/<epic-slug>/` (`discovery.md`, `plan.md`, `spec.md`, `user-stories.md`, `processes.md`).

## 3. Mã Truy vết (Traceability IDs)
Mọi yêu cầu phải có mã định danh ổn định và liên kết xuyên suốt giữa các tài liệu:
- `OBJ-<n>`: Business Objective (mục tiêu nghiệp vụ).
- `FR-<n>` / `NFR-<n>` (hoặc `<EPIC>-FR-<n>` khi có nhiều epic): Functional / Non-Functional Requirement — bắt buộc liên kết tới `OBJ-*`.
- `US-<n>` (hoặc `<EPIC>-US-<n>`): User Story — bắt buộc liên kết tới `FR-*` và có Acceptance Criteria dạng `Given / When / Then`.

## 4. Nguyên tắc Trung thực & Chất lượng
- **Không bịa dữ liệu**: Tuyệt đối không tự bịa số liệu KPI, ROI, ngân sách, mốc thời gian, hoặc yêu cầu chưa được người dùng xác nhận. Ghi rõ `TBD` cho phần chưa có thông tin và gắn nhãn rõ các *Assumptions* chưa xác nhận.
- **Không phình nội dung bằng placeholder**: Bỏ qua các mục không áp dụng với quy mô tính năng thay vì để trống hàng loạt.
- **Cập nhật đồng bộ**: Khi chỉnh sửa yêu cầu, kiểm tra và cập nhật trạng thái tương ứng trong `plan.md` để giữ tài liệu luôn nhất quán cho các agent phía sau (Architect, Dev, QA).
