# Hướng dẫn sử dụng GitHub Spec-Kit hiệu quả trong Antigravity

Để làm chủ hoàn toàn **Spec-Kit**, bạn chỉ cần nhớ tư duy cốt lõi của nó: **Không nhảy vào code ngay ("vibe coding")**, mà đi theo luồng:

> **Hiến pháp (`constitution`) ➔ Đặc tả (`specify`) ➔ Kế hoạch (`plan`) ➔ Chia việc (`tasks`) ➔ Thực thi (`implement`)**

Dưới đây là hướng dẫn chi tiết kèm **ví dụ thực tế xuyên suốt** để bạn dễ áp dụng.

---

## Ví dụ minh họa: Tính năng "Quản lý Ghi chú nhanh (Quick Notes)"

Giả sử bạn đang làm một ứng dụng web nhỏ và muốn thêm tính năng **"Quản lý Ghi chú nhanh (Quick Notes) có gắn tag và tìm kiếm"**.

### Bước 0: Khởi tạo (Chỉ làm 1 lần cho mỗi dự án mới)

Mở terminal tại thư mục gốc của dự án mới và chạy:

```powershell
specify init --here --integration agy --script ps
```

Lệnh này tạo thư mục `.specify/` chứa các script PowerShell và template chuẩn cho dự án đó. *(Toàn bộ 9 skill `/speckit-*` đã được cài tập trung tại `SuperSkill/skills` nên mọi dự án đều dùng được ngay mà không cần cài lại skill).*

---

## Quy trình 5 bước chính

### 1. `/speckit-constitution` — Đặt "luật chơi" cho dự án (Làm 1 lần đầu dự án)
* **Mục đích:** Quy định các nguyên tắc kỹ thuật bất di bất dịch để AI không bao giờ tự ý phá vỡ cấu trúc code.
* **Bạn gõ trong chat:**
  > `/speckit-constitution Dự án dùng TypeScript strict mode, TailwindCSS, mọi logic chính phải có unit test với Vitest, không dùng thư viện bên thứ 3 nặng nề khi có thể tự viết đơn giản.`
* **Kết quả:** Tạo/cập nhật file Hiến pháp (`.specify/memory/constitution.md`). Từ giờ, mọi bước sau AI đều phải tuân thủ luật này.

### 2. `/speckit-specify` — Mô tả CÁI GÌ và TẠI SAO (Chưa nói tới code)
* **Mục đích:** Mô tả nhu cầu dưới góc độ người dùng, chưa bàn về database hay framework.
* **Bạn gõ trong chat:**
  > `/speckit-specify Cho phép người dùng tạo, sửa, xóa ghi chú nhanh. Mỗi ghi chú có tiêu đề, nội dung markdown và nhiều tag (ví dụ: #work, #idea). Có thanh tìm kiếm lọc ngay lập tức theo từ khóa hoặc tag.`
* **Kết quả:** Tạo thư mục feature (ví dụ `specs/001-quick-notes/spec.md`) gồm User Stories, tiêu chí chấp nhận (Acceptance Criteria) và các trường hợp biên.

### 3. `/speckit-plan` — Thiết kế NHƯ THẾ NÀO (Kiến trúc kỹ thuật)
* **Mục đích:** Biến bản đặc tả ở bước 2 thành kiến trúc kỹ thuật cụ thể dựa trên tech stack của bạn.
* **Bạn gõ trong chat:**
  > `/speckit-plan Lưu trữ dữ liệu bằng LocalStorage qua một custom hook useNotes, giao diện gồm 2 cột (danh sách bên trái, trình soạn thảo bên phải), tìm kiếm client-side.`
* **Kết quả:** Tạo `plan.md`, `data-model.md` (cấu trúc dữ liệu `Note { id, title, content, tags, updatedAt }`), và hợp đồng API/component.

### 4. `/speckit-tasks` — Chia nhỏ thành danh sách việc cần làm
* **Mục đích:** Chẻ `plan.md` thành từng task nhỏ, có thứ tự phụ thuộc rõ ràng để AI không bị "quên" việc khi code.
* **Bạn gõ trong chat:**
  > `/speckit-tasks`
* **Kết quả:** Tạo `tasks.md`, ví dụ:
  * `T001`: Tạo type `Note` và helper lưu/đọc `localStorage`
  * `T002`: Viết unit test cho `useNotes` hook
  * `T003`: Xây dựng component `NoteList` & thanh tìm kiếm theo tag
  * `T004`: Xây dựng `NoteEditor` hỗ trợ markdown...

### 5. `/speckit-implement` — Bắt đầu code tự động theo `tasks.md`
* **Mục đích:** AI đọc `tasks.md` và code lần lượt từng task, chạy test và đánh dấu `[x]` khi xong.
* **Bạn gõ trong chat:**
  > `/speckit-implement`
* **Kết quả:** Toàn bộ code và unit test được tạo ra đúng chuẩn đã đặt ở Bước 1 & 3.

---

## 4 bước nâng cao (Dùng khi cần chất lượng cao hoặc dự án lớn)

| Lệnh | Dùng lúc nào? | Tác dụng thực tế |
| :--- | :--- | :--- |
| **`/speckit-clarify`** | Ngay sau `specify`, trước `plan` | AI chủ động hỏi tối đa 5 câu hỏi chốt hạ chỗ còn mập mờ (vd: *"Nếu xóa nhầm ghi chú có cần thùng rác / Undo không? Giới hạn bao nhiêu tag?"*). |
| **`/speckit-checklist`** | Sau `plan` | Tạo checklist kiểm tra bảo mật, hiệu năng hoặc UX cho tính năng đó. |
| **`/speckit-analyze`** | Sau `tasks`, trước `implement` | AI rà soát chéo xem `tasks.md` có bỏ sót yêu cầu nào trong `spec.md` hay vi phạm `constitution.md` không. |
| **`/speckit-converge`** | Khi code bị dang dở hoặc sửa tay nhiều | Đối chiếu code hiện tại với `spec/plan/tasks`, tự động thêm các task còn thiếu vào `tasks.md` để chạy `/speckit-implement` hoàn thiện nốt. |

---

## Mẹo dùng Spec-Kit hiệu quả

1. **Luồng nhanh cho tính năng vừa/nhỏ:**  
   `/speckit-specify` ➔ `/speckit-plan` ➔ `/speckit-tasks` ➔ `/speckit-implement`
2. **Luồng chuẩn cho tính năng phức tạp / quan trọng:**  
   `/speckit-constitution` ➔ `/speckit-specify` ➔ `/speckit-clarify` ➔ `/speckit-plan` ➔ `/speckit-tasks` ➔ `/speckit-analyze` ➔ `/speckit-implement`
3. **Khi muốn đổi yêu cầu giữa chừng:** Đừng sửa thẳng vào code rồi bảo AI đoán — hãy cập nhật qua `/speckit-specify` hoặc dùng `/speckit-converge` để đồng bộ lại tài liệu trước khi code tiếp.
4. **Giữ `spec` thuần nghiệp vụ, `plan` thuần kỹ thuật:** Không viết tên thư viện hay schema DB vào `/speckit-specify`; hãy để phần đó cho `/speckit-plan`.
