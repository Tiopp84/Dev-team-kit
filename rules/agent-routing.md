---
trigger: always_on
description: Quy ước chọn Model tối ưu quota cho từng subagent và quy tắc nạp ngữ cảnh khi Parent Agent gọi invoke_subagent.
---

# Quy ước Điều phối & Chọn Model cho Subagents

Khi Parent Agent gọi `invoke_subagent`, tuân thủ bảng chọn `Model` dưới đây để cân bằng giữa **sức mạnh suy luận** và **tiết kiệm quota** (trừ khi người dùng chỉ định rõ model khác trong câu lệnh):

## 1. Bảng Chọn Model Theo Vai trò & Độ khó Task

| Subagent (`TypeName`) | Task chính / Tạo mới / Thiết kế phức tạp | Task nhẹ / Rà soát / Sửa nhỏ |
| :--- | :--- | :--- |
| `business-analyst` | `Gemini Neon (Medium)` | `flash` |
| `system-architect` | `Gemini Neon (High)` | `Gemini Neon (Medium)` |
| `ui-ux-designer` | `Gemini Neon (Medium)` | `flash` |
| `dev-be` | `Orchestrator (Neon)` | `flash` |
| `dev-fe` | `Orchestrator (Carbon)` | `flash` |
| `qa-engineer` | `Gemini Neon (Medium)` *(Test Strategy / Security)* | `flash` *(Viết & chạy Test Cases)* |

## 2. Quy tắc Khởi chạy Subagent (Context Bootstrap)
- **Không hardcode `model` xung đột trong từng file `agent.md`**: Các file `agents/*.md` để mặc định `inherit` (hoặc bỏ trống `model`) để bảng định tuyến này là nguồn quản lý tập trung duy nhất.
- **Luôn kèm đường dẫn Source of Truth trong `Prompt`**: Vì subagent mới bắt đầu trắng ngữ cảnh, Parent Agent phải nhắc rõ subagent đọc các file đầu vào tương ứng (`docs/ba/`, `docs/arch/`, `docs/design/`) trước khi làm việc.
- **Giữ lại phiên subagent cùng luồng**: Trong cùng một phiên làm việc nối tiếp (VD: nhiều vòng phỏng vấn BA hoặc sửa bug lặp lại với Dev), gửi tiếp qua `send_message` thay vì tạo mới subagent để tránh tốn token đọc lại ngữ cảnh.
