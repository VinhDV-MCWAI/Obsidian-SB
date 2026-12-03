---
chu_de: review-quy-trinh-cac-buoc
cap_nhat: 2026-12-03
---
# Review quy trình - Các bước review

## Mô tả

**Tác dụng:** làm một lần review từ đầu tới cuối theo thứ tự cố định: xác định phạm vi → máy gạch phần chắc chắn → lập checklist → AI kiểm phần còn lại có căn cứ → sửa → người kiểm sâu phần chưa chắc. Mỗi bước chỉ nhận phần bước trước chưa chứng minh được, nên không làm trùng và người review cuối ít việc nhất.

**Dùng khi:** trước commit; trước mở / cập nhật PR; review PR người khác. Một lần review là bước "Review, phần máy" + "Review, phần AI" hoặc bước "Review PR" của [[Review nền tảng - Vòng đời kiểm tra#Các bước]]. Thao tác trên GitHub (trạng thái, approve, góp ý): [[Git - Review và duyệt]].

## Quy ước

- Thay đổi chạm tới một nhóm, dù nhỏ, thì nhóm đó vào checklist. Không chia mức review theo cỡ việc.
- Máy (hook, CI) chạy toàn bộ; chỉ phần review (checklist, lệnh chậm thêm, xem tay) lọc theo mảng bị chạm ([[Review áp dụng - Cấu hình review của dự án#Mảng của dự án]]).
- Soi cả nơi bị ảnh hưởng (nơi gọi, nơi dùng, dữ liệu dùng chung), không chỉ dòng trong diff.
- Đối chiếu với yêu cầu (ticket, tài liệu tính năng) và quy ước của dự án. Thiếu thông tin → hỏi, không đoán.
- Không đọc lướt: dòng nào chưa đọc hết phạm vi thì ghi là nghi vấn, không ghi đạt.

### Khi nào review

| Thời điểm | Phạm vi | Tầng máy | Sửa hay chỉ báo |
|---|---|---|---|
| Trước commit | Phần đã stage (chưa stage gì → thay đổi chưa commit, ghi rõ trong báo cáo) | Gọi lại hook | Sửa trong phạm vi |
| Trước mở / cập nhật PR | Cả nhánh so với nhánh đích (`git fetch` trước) | Gọi lại hook / script `ci` | Sửa trong phạm vi |
| Review PR người khác | Diff của PR | Đọc kết quả CI, không chạy lại | Chỉ báo, góp ý trên PR |
| Gặp vấn đề mới / lỗi lọt ra sau merge | Vấn đề đó | — | [[Review quy trình - Thêm vấn đề mới]] |

Khi được sửa, vẫn **hỏi trước** nếu: sửa làm đổi hành vi; xoá thứ có thể còn được dùng ngoài repo; có nhiều cách sửa đáng cân nhắc.

### Thứ tự soi

Soi nhóm có rủi ro cao và khó sửa sau merge trước; nhóm máy đã gạch gần hết để sau:

1. Bảo mật, Đúng chức năng, Dữ liệu.
2. Hợp đồng và tương thích, Tin cậy và vận hành, Hiệu năng.
3. Giao diện, Trình duyệt và thiết bị, SEO, Extension trình duyệt.
4. Hạ tầng và triển khai, Test.
5. Mã nguồn, Tài liệu.

## Cách dùng

### Bước 1. Phạm vi

Lấy danh sách file thay đổi, rồi tìm nơi bị ảnh hưởng: nơi gọi hàm / API / component bị đổi, nơi đọc dữ liệu / cấu hình bị đổi (tìm trong cả repo).

```bash
git diff --cached --stat && git diff --cached --check     # trước commit
git fetch origin && git diff origin/<đích>...HEAD --stat   # trước PR
gh pr diff <số> --name-only                               # PR người khác
git grep -n "<tên bị đổi>"                                # nơi bị ảnh hưởng
```

Đối chiếu file thay đổi và nơi bị ảnh hưởng với bảng *Mảng* trong `docs/review.md` → danh sách mảng bị chạm. Chạm dòng *Chung* hoặc có file không khớp dòng nào → tính mọi mảng.

Đọc mô tả PR / ticket trước khi đọc code: biết thay đổi định làm gì thì mới biết nó làm đúng hay sai.

### Bước 2. Tầng máy

Chạy lại các kiểm tra Tự động và Công cụ hỗ trợ cho phạm vi, theo bảng *Tầng máy* trong `docs/review.md` ([[Review áp dụng - Cấu hình review của dự án#File cấu hình review]]):

- Thay đổi của mình: gọi lại hook (`lefthook run pre-commit`, `lefthook run pre-push`) hoặc script `ci`; mở từng file cho editor quét ([[Review nền tảng - Lớp tích hợp#Quét editor]]).
- PR người khác: `gh pr checks <số>`.
- Cộng *Lệnh thêm* của các mảng bị chạm (lệnh chậm hook / CI không chạy).
- Dùng lại kết quả còn đúng, không chạy trùng ([[Review nền tảng - Vòng đời kiểm tra#Không chạy trùng]]).
- Lỗi trong phạm vi → sửa (hoặc báo, nếu là PR người khác). Lỗi có sẵn từ trước → ghi vào mục *Có sẵn từ trước*, không sửa lẫn.

### Bước 3. Lập checklist

1. Lấy nhóm ở cột *Nhóm* của các mảng bị chạm, cộng [[Review mã nguồn]]; dự án chưa có bảng mảng → xác định nhóm theo bảng dưới. Mở file nhóm trong [[Review danh mục]]. Bảng dưới cũng là nguồn để điền cột *Nhóm* khi lập bảng mảng.
2. Lấy các dòng hợp hồ sơ dự án (cột *Hồ sơ*) và hợp thay đổi (cột *Khi thay đổi chạm*), cộng dòng riêng trong `docs/review.md`.
3. Gạch ngay dòng mức **Chắc chắn** mà bước 2 đã đạt; dòng **Cần xem cảnh báo** không có cảnh báo mới cũng gạch ([[Review nền tảng - Vòng đời kiểm tra#Gạch bớt sau mỗi bước]]).
4. Mảng / nhóm không soi → ghi vào mục *Không soi* kèm lý do.

| Thay đổi chạm tới | Mở nhóm |
|---|---|
| API, route, controller | [[Review bảo mật]], [[Review đúng chức năng]], [[Review danh mục - Hợp đồng và tương thích]], [[Review danh mục - Test]], [[Review danh mục - Tài liệu]] |
| Form, nhập liệu | [[Review đúng chức năng]], [[Review bảo mật]], [[Review giao diện]], [[Review danh mục - Trình duyệt và thiết bị]] |
| Đăng nhập, quyền, phiên | [[Review bảo mật]], [[Review danh mục - Trình duyệt và thiết bị]] |
| Migration, model, truy vấn | [[Review dữ liệu]], [[Review hiệu năng]], [[Review danh mục - Hạ tầng và triển khai]] (thứ tự deploy) |
| Gọi dịch vụ ngoài, việc nền, webhook, log | [[Review danh mục - Tin cậy và vận hành]], [[Review đúng chức năng]] |
| Cache | [[Review hiệu năng]], [[Review bảo mật]] |
| Component, style, chữ hiển thị | [[Review giao diện]], [[Review hiệu năng]] (tải trang) |
| Trang công khai, URL, thẻ `head` | [[Review danh mục - SEO]], [[Review danh mục - Trình duyệt và thiết bị]] |
| `manifest.json`, content script, service worker | [[Review danh mục - Extension trình duyệt]] |
| Thư viện, lockfile, runtime | [[Review danh mục - Hợp đồng và tương thích]], [[Review bảo mật]] |
| Biến môi trường, cấu hình | [[Review danh mục - Hợp đồng và tương thích]], [[Review danh mục - Hạ tầng và triển khai]], [[Review bảo mật]] |
| Dockerfile, workflow, IaC, script deploy | [[Review danh mục - Hạ tầng và triển khai]] |
| Test, factory, fixture | [[Review danh mục - Test]] |
| Mọi thay đổi code | [[Review mã nguồn]] |

### Bước 4. Tầng AI

Chạy lệnh review của dự án ở **phiên mới** (không mang ngữ cảnh của lúc viết code): [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]].

- AI kiểm các dòng còn lại; dòng đạt phải ghi đủ bốn trường căn cứ ([[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]]), thiếu thì là nghi vấn.
- Xác minh từng phát hiện: đọc lại code, chạy thử nếu được. Chưa đủ bằng chứng → nghi vấn, không phải lỗi.
- Dòng thuộc [[Review nền tảng - Phân loại kiểm tra#Luôn cần người]] → chuyển mục *Cần người kiểm kỹ*.
- Lệnh có sẵn của công cụ (Claude Code `/code-review`, `/security-review`) chỉ góp ý thêm, không thay checklist.

### Bước 5. Sửa

Sửa trong phạm vi (trừ khi review PR người khác), rồi chạy lại máy cho phần đã sửa. Sửa làm đổi phạm vi (thêm file, đổi hành vi) → quay lại bước 1 cho phần mới.

### Bước 6. Tầng người

1. Đọc báo cáo: số dòng còn lại sau mỗi tầng, phát hiện, nghi vấn, *Cần người kiểm kỹ*.
2. Dòng **Có căn cứ**: kiểm lại căn cứ (mở đúng file:dòng, xem phạm vi và ca có đủ), không làm lại từ đầu.
3. Nghi vấn và dòng **Cần người**: tự kiểm sâu; giao diện thì tự xem trang theo danh sách AI liệt kê ([[Review giao diện - Hiển thị và thao tác]]).
4. Không xem lại dòng máy đã gạch.

### Bước 7. Kết thúc

- Còn phát hiện → sửa, lặp từ bước 5.
- Không còn ❌: báo cáo ghi danh sách `git add` và commit message. Có được tự commit hay không theo [[Git - AI và git]].
- PR người khác → đưa phát hiện lên PR ([[Review quy trình - Checklist và báo cáo#Đưa lên PR]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Các tầng, nơi đặt cấu hình, lưu báo cáo: [[Review áp dụng - Cấu hình review của dự án#Tuỳ chọn áp dụng]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Sửa hay chỉ báo | Theo [[#Khi nào review]] | — | — |
| Commit sau review | AI chỉ đưa `git add` + commit message; được commit hay không theo [[Git - AI và git]] | — | — |
| Thứ tự soi | Theo [[#Thứ tự soi]] | Dự án có rủi ro chính khác (ví dụ trang tĩnh: SEO, Giao diện lên đầu) | `docs/review.md` |

## Bẫy

- Review cả thay đổi rất lớn một lượt → đọc lướt phần cuối. Thay đổi lớn thì chia PR, hoặc chia lần review theo nhóm file.
- Chạy AI review trong cùng phiên đã viết code → AI lặp lại cách hiểu sai lúc viết.
- Người review đọc lại cả dòng máy đã gạch → tốn thời gian, bỏ sót phần chỉ người mới kiểm được.

## Công cụ

- git, GitHub CLI (`gh pr diff`, `gh pr checks`, `gh pr checkout`), lefthook (`lefthook run <hook>`).
- Claude Code: skill `project-review` của dự án; `/code-review`, `/security-review` để góp ý thêm.

## Nguồn

- [Google Engineering Practices — What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- [Google Engineering Practices — Navigating a CL in review](https://google.github.io/eng-practices/review/reviewer/navigate.html)
- [Google Engineering Practices — Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- [lefthook — lefthook run](https://lefthook.dev/usage/commands/run)
- [Claude Code — Skills](https://code.claude.com/docs/en/slash-commands)
