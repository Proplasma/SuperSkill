# SuperSkill — Centralized Antigravity Skills Hub

Thư mục này là kho chứa tập trung tất cả các **Skill** cho Antigravity AI Agent trên máy của bạn.

## Cấu trúc thư mục

- `skills/<skill-name>/SKILL.md` — Nơi lưu trữ toàn bộ các skill của bạn.
- `.agents/skills` — Junction trỏ tới `skills/` để sử dụng khi mở trực tiếp workspace này.

## Cách hoạt động (Đã cấu hình tự động)

Các đường dẫn global mặc định của Antigravity và các CLI agent đã được liên kết (NTFS Junction) trực tiếp về `D:\anti-gravity-cli\LLMPower\SuperSkill\skills`:

1. `C:\Users\Proplasmas\.gemini\config\skills` ➔ `D:\anti-gravity-cli\LLMPower\SuperSkill\skills`
   - Mọi dự án khác trên máy khi mở bằng Antigravity đều tự động nhận diện và sử dụng các skill tại đây (Global Discovery).
2. `C:\Users\Proplasmas\.agents\skills` ➔ `D:\anti-gravity-cli\LLMPower\SuperSkill\skills`
   - Mọi công cụ CLI cài skill global (ví dụ `npx skills add ... -g`) sẽ tự động tải skill vào thư mục `skills/` này.
3. `D:\anti-gravity-cli\LLMPower\SuperSkill\.agents\skills` ➔ `D:\anti-gravity-cli\LLMPower\SuperSkill\skills`
   - Khi mở trực tiếp thư mục `SuperSkill` làm workspace, các skill tạo mới ở cấp workspace cũng sẽ nằm tập trung tại `skills/`.

## Thêm skill mới

- **Cài qua CLI (global):** Chạy `npx skills add <package> -g` (tự động lưu vào `skills/`).
- **Tạo thủ công hoặc nhờ Agent tạo:** Tạo thư mục `skills/<ten-skill>/SKILL.md` với YAML frontmatter (`name`, `description`).
- **Tạo từ workflow có sẵn:** Yêu cầu agent *"make this a skill"* (dùng `workflow-skill-creator`) và lưu vào `skills/`.

> **Lưu ý:** Các skill tích hợp sẵn (built-in) và skill thuộc **Plugins** trong Marketplace (`C:\Users\Proplasmas\.gemini\config\plugins\`) vẫn do Plugin Manager của Antigravity tự quản lý để đảm bảo cập nhật tự động, và chúng cũng đã dùng chung được trên mọi dự án.

## Tài liệu hướng dẫn

- [Hướng dẫn sử dụng GitHub Spec-Kit hiệu quả](docs/spec-kit-guide.md)
