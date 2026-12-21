# dev-team-kit

Antigravity Plugin đóng gói đội hình **6 Subagents + 13 Skills + 2 Rules** theo chuẩn **File-as-Memory (`docs/`)** và tối ưu quota model, dùng chung cho nhiều dự án.

## Cấu trúc Plugin

```text
dev-team-kit/
├── plugin.json          # Antigravity plugin manifest
├── agents/              # 6 Subagents
│   ├── business-analyst.md
│   ├── system-architect.md
│   ├── ui-ux-designer.md
│   ├── dev-be.md
│   ├── dev-fe.md
│   └── qa-engineer.md
├── skills/              # 13 Skills + resources/ templates
│   ├── ba-discovery/
│   ├── ba-plan-roadmap/
│   ├── ba-map-docs/
│   ├── arch-tech-stack/
│   ├── arch-system-design/
│   ├── arch-api-contract/
│   ├── ux-design-system/
│   ├── ux-screen-spec/
│   ├── ux-audit/
│   ├── be-implement-epic/
│   ├── fe-implement-epic/
│   ├── qa-test-plan/
│   └── qa-verify-report/
└── rules/               # Shared Rules
    ├── agent-routing.md     # Bảng chọn Model tối ưu quota (always_on)
    └── docs-convention.md   # Quy ước tiếng Việt + mã truy vết OBJ/FR/US (glob: **/docs/**)
```

## Cài đặt Global bằng Symlink (Linux / macOS)

```bash
git clone <your-github-repo-url> ~/Documents/Code/Expand/dev-team-kit
mkdir -p ~/.gemini/config/plugins
ln -s ~/Documents/Code/Expand/dev-team-kit ~/.gemini/config/plugins/dev-team-kit
```

## Sử dụng trong từng dự án mới

1. Tạo file `AGENTS.md` ở gốc dự án để mô tả bối cảnh riêng, phạm vi, và quy ước riêng của dự án đó.
2. Mọi thay đổi/cải tiến trong repo `dev-team-kit` tự động áp dụng cho tất cả các dự án trên máy.
3. Có thể bật/tắt cả bộ đội trong 1 click tại **Plugins → Installed** trong Antigravity.
