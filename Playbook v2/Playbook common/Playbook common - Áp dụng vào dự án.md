---
chu_de: common-ap-dung-vao-du-an
cap_nhat: 2026-12-04
---
# Playbook common - Áp dụng vào dự án

## Mô tả

**Tác dụng:** quy trình cố định để mang tài liệu Playbook v2 vào một dự án / máy / tài khoản và thiết lập cho đúng, không sót, không nhầm. Mọi file có mục **Tuỳ chọn áp dụng** đều làm theo quy trình này.

**Dùng khi:** giao cho AI (hoặc tự làm) việc thiết lập theo một file của Playbook.

> Đây là chỉ dẫn **đã được xác nhận sẵn**. AI làm theo đúng các bước dưới đây mà không cần hỏi lại *cách làm*; chỉ hỏi để tôi chọn tuỳ chọn và xác nhận trước khi thay đổi.

## Quy ước

### Tầng ưu tiên

Cùng một quy định có thể nằm ở nhiều tầng. **Tầng gần hơn thắng; tầng gần không nói gì → dùng tầng kế trên nó.**

**Thứ ảnh hưởng người khác** (luật repo, tên nhánh, format commit, CI, kiểu merge):

| Tầng (thấp → cao) | Ví dụ | Ai quyết |
|---|---|---|
| 1. Playbook v2 | Mặc định của tôi | Tôi |
| 2. Tổ chức / công ty | Quy định công ty, luật cấp tổ chức trên GitHub | Công ty |
| 3. Repo / nhóm | `CONTRIBUTING.md`, cấu hình được commit trong repo, luật của repo | Nhóm |
| 4. Yêu cầu lúc giao việc | Lời dặn cụ thể cho việc đó | Tôi, nhưng **không được trái** tầng 2–3; trái → hỏi |

**Thứ chỉ nằm trên máy tôi** (cấu hình git, tài khoản, editor, hook cá nhân):

| Tầng (thấp → cao) | Ví dụ |
|---|---|
| 1. Playbook v2 | Mặc định |
| 2. Máy / hệ điều hành | Cấu hình global của máy đó |
| 3. Tài khoản | Cấu hình nạp theo thư mục / remote của tài khoản |
| 4. Dự án | Cấu hình local của repo, file riêng không commit |
| 5. Lệnh đang chạy | Tham số truyền thẳng vào lệnh |

Cách git hiện thực các tầng này: [[Git - Cấu hình máy cá nhân#Thứ tự ưu tiên]].

### Vai trò của tôi trong dự án

| Vai trò | Được thiết lập | Cách làm |
|---|---|---|
| Chủ dự án / admin repo | Mọi tuỳ chọn | Theo quy trình bên dưới |
| Thành viên | Chỉ thứ trên máy mình và thứ nhóm cho phép commit | Thứ cần quyền admin → AI **xuất danh sách đề xuất** để gửi admin, không tự đổi. Quy ước nhóm khác Playbook → theo nhóm |

Kiểm quyền của tài khoản đang dùng trên repo: `gh api repos/<org>/<repo> --jq .permissions`.

## Cách dùng

### Câu giao việc

Dán vào phiên làm việc của dự án:

> *Áp dụng `<đường dẫn>/Playbook v2/<phần>/<file>.md` cho dự án này, theo `<đường dẫn>/Playbook v2/Playbook common/Playbook common - Áp dụng vào dự án.md`.*

Có thể giao nhiều file một lần, hoặc cả phần (`Git/Git.md` → AI đi theo bản đồ).

### Quy trình

1. **Xác định phạm vi:** dự án nào, máy / hệ điều hành nào, tài khoản nào, vai trò của tôi (bảng trên).
2. **Đọc đúng tài liệu** theo [[Playbook v2#Cách đọc]]: bản đồ → file được giao → đúng mục cần → theo link khi bước cần. Không đọc lan sang phần không liên quan.
3. **Khảo sát hiện trạng, chưa sửa gì:** cấu hình đang có, file trong repo, luật trên GitHub, quy ước nhóm, **bản ghi thiết lập** lần trước (nếu có). Mỗi file Playbook có lệnh kiểm tra trong mục Cách dùng / Checklist.
4. **Lập bảng tuỳ chọn** theo mẫu dưới, gồm **mọi** dòng trong mục *Tuỳ chọn áp dụng* của từng file. Không bỏ dòng nào vì cho là không cần → đề xuất "Bỏ" kèm lý do.
5. **Chờ tôi chọn và xác nhận.** Không làm mục chưa được chọn. Mục không có trong tài liệu, hoặc tài liệu chưa đủ để làm chắc chắn → hỏi, không tự suy.
6. **Thực hiện** đúng các mục đã chọn, theo thứ tự trong mục Thiết lập của file. Mục cần quyền tôi không có → đưa vào danh sách gửi admin.
7. **Kiểm tra** từng mục bằng Checklist / Cách dùng của file. Ghi kết quả thật (đạt / không đạt / chưa kiểm được và vì sao).
8. **Ghi bản ghi thiết lập** (mẫu dưới).

**Lần sau** (Playbook cập nhật, dự án đổi, máy mới): đọc bản ghi trước, chỉ đề xuất phần khác biệt.

### Mẫu bảng tuỳ chọn

| # | Tuỳ chọn | Playbook mặc định | Hiện trạng | Đề xuất | Lý do | Ai làm / ở đâu | Chọn |
|---|---|---|---|---|---|---|---|
| 1 | | | | Giữ / Đổi thành … / Bỏ | | Tôi – máy / Tôi – repo / Admin – GitHub | [ ] |

### Bản ghi thiết lập

Nơi đặt (hỏi tôi lần đầu):

| Vai trò | Nơi đặt |
|---|---|
| Chủ dự án, nhóm đồng ý | Trong repo, ví dụ `docs/thiet-lap.md` (cả nhóm thấy) |
| Thành viên, hoặc thứ riêng của tôi | File local không commit: thêm đường dẫn vào `.git/info/exclude` của repo (bỏ qua riêng trên máy, không sửa `.gitignore` chung) |

Nội dung:

```markdown
# Bản ghi thiết lập

| Ngày | File Playbook (cap_nhat) | Tuỳ chọn | Quyết định | Lý do | Kết quả kiểm tra |
|---|---|---|---|---|---|
| YYYY-MM-DD | Git - Bảo vệ nhánh và quyền (2026-12-02) | Số người duyệt main | Đổi: 1 | Nhóm 2 người | Đạt |

## Chờ admin
- <tuỳ chọn> — <giá trị đề xuất> — đã gửi ngày …
```
