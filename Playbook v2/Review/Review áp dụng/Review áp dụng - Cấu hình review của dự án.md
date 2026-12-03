---
chu_de: review-ap-dung-cau-hinh-review-cua-du-an
cap_nhat: 2026-12-03
---
# Review áp dụng - Cấu hình review của dự án

## Mô tả

**Tác dụng:** ghi kết quả chọn kiểm tra vào trong repo, để mỗi lần review người và AI đọc một file là đủ, không phải mở Playbook. File gồm: hồ sơ dự án, lệnh tầng máy, các mảng của dự án, nhóm áp dụng, checklist đã lọc, môi trường cần xem tay, mẫu báo cáo. Kèm theo là lệnh review cho công cụ AI.

**Dùng khi:** sau khi [[Review áp dụng - Chọn kiểm tra cho dự án]]; khi Playbook cập nhật checklist; khi đổi cách review của dự án (có / không dùng AI, ai review).

## Quy ước

- `docs/review.md` là nơi duy nhất của dự án ghi cách review. Hook, CI giữ ở file cấu hình của chúng; `docs/review.md` chỉ ghi lệnh gọi lại.
- Checklist chép từ chương Danh mục, đã lọc theo hồ sơ dự án, giữ câu gốc. Mỗi nhóm ghi `cap_nhat` của nguồn để biết khi nào Playbook có bản mới cần chép lại.
- Dòng riêng của dự án (không có trong Playbook) ghi ở cột *Ghi chú riêng* hoặc thêm dòng cuối nhóm, đánh dấu "riêng".

### Mảng của dự án

Mảng là một phần chức năng của dự án có đường dẫn riêng: UI, API, DB, mail, upload S3, SEO… Bảng mảng trong `docs/review.md` cho biết thay đổi chạm mảng nào thì review cái gì, để AI và người chỉ soi đúng phần bị chạm.

- **Máy chạy toàn bộ, review mới lọc.** Hook và CI không lọc theo mảng: chạy máy rẻ, dễ dựng, và bắt được lỗi lan sang mảng khác (test tích hợp). Bảng mảng chỉ lọc ba thứ tốn công: nhóm checklist, lệnh chậm mà hook / CI không chạy, việc xem tay.
- Mỗi dòng: tên mảng · đường dẫn (glob) · lệnh thêm (chỉ lệnh hook / CI không có, ví dụ Playwright chạy trình duyệt thật ở máy) · nhóm checklist · xem tay.
- Nhóm của mỗi mảng lấy theo bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]]. Nhóm Mã nguồn luôn có, không cần ghi.
- Có một dòng **Chung**: cấu hình, lockfile, `.env.example`, code dùng chung nhiều mảng. Chạm dòng này → tính mọi mảng.
- Mảng bị chạm gồm mảng của file thay đổi **và** mảng của nơi bị ảnh hưởng. Ví dụ đổi response API mà UI đang đọc → tính cả API và UI.
- File không khớp đường dẫn nào → tính mọi mảng, rồi thêm đường dẫn đó vào bảng. Không đoán.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Nơi đặt cấu hình review | `docs/review.md` trong repo | Là thành viên mà nhóm không đồng ý → file local như [[Playbook common - Áp dụng vào dự án#Bản ghi thiết lập]] | Repo / máy |
| Tầng máy khi review thay đổi của mình | Gọi lại hook: `lefthook run pre-commit`, `lefthook run pre-push`; mở từng file cho editor quét | Không dùng hook → gọi script của dự án hoặc script `ci` | Repo / máy |
| Hook, CI theo mảng | Không lọc: chạy toàn bộ | CI quá chậm → lọc job theo đường dẫn ở cấp job, giữ job tổng `ci-ok` ([[Git - CI#4. Bỏ job nặng khi chỉ đổi tài liệu]]) | Repo |
| Bảng mảng ([[#Mảng của dự án]]) | Có, khi dự án có từ hai mảng | Dự án nhỏ một mảng → bỏ bảng, lấy nhóm theo bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]] | Repo |
| Tầng máy khi review PR người khác | Đọc `gh pr checks <số>`, không chạy lại | CI thiếu kiểm tra đó → chạy ở máy sau `gh pr checkout <số>` | Máy |
| Tầng AI | Có: lệnh `project-review` ở phiên mới ([[#Lệnh review cho công cụ AI]]) | Dự án không dùng AI → người review làm đủ checklist | Repo |
| Tầng người | Có, sau cùng | Làm một mình → chính mình review sau AI | Quy ước nhóm |
| Môi trường cần xem tay | Màn hình, trình duyệt, hệ điều hành, ngôn ngữ dự án hỗ trợ | — (bắt buộc ghi nếu dự án có hồ sơ Web / Extension) | Repo |
| Lưu báo cáo mỗi lần review | Không lưu file: trả trong chat / góp ý trên PR | Việc dài nhiều phiên → file local không commit | Máy |

## Thiết lập

### File cấu hình review

```markdown
# Review của dự án

Hồ sơ: Web + API + DB
Quy ước cần nạp: <đường dẫn quy ước code, kiến trúc, bảo mật của dự án>

## Tầng máy
| Bước | Lệnh | Khi nào |
|---|---|---|
| Hook | lefthook run pre-commit && lefthook run pre-push | Thay đổi của mình |
| Build, migrate + seed từ đầu | npm run ci | Thay đổi chạm build / migration / seed |
| Kết quả CI | gh pr checks <số> | Review PR |
| Quét editor | code -r <file> từng file, đọc chẩn đoán | Mọi lần |

## Mảng
Hook, CI chạy toàn bộ. Bảng này chỉ lọc phần review. Mã nguồn luôn soi.
| Mảng | Đường dẫn | Lệnh thêm | Nhóm | Xem tay |
|---|---|---|---|---|
| UI | resources/js/**, resources/css/** | npx playwright test | Giao diện, Trình duyệt và thiết bị, Hiệu năng | Màn hình, trình duyệt |
| API | routes/api.php, app/Http/** | — | Bảo mật, Đúng chức năng, Hợp đồng và tương thích, Test, Tài liệu | — |
| DB | database/**, app/Models/** | — | Dữ liệu, Hiệu năng, Hạ tầng và triển khai | — |
| Mail | app/Mail/**, resources/views/emails/** | — | Tin cậy và vận hành, Giao diện | Mail trong Mailpit |
| Upload S3 | app/Services/Storage/** | — | Bảo mật, Tin cậy và vận hành | — |
| SEO | resources/views/pages/** | — | SEO | — |
| Chung | config/**, *.lock, package.json, .env.example | — | Mọi mảng | — |

## Môi trường cần xem tay
- Màn hình: 375, 768, 1280 px
- Trình duyệt: Chrome, Safari, Firefox (bản mới nhất)
- Ngôn ngữ: vi, en, ja

## Nhóm áp dụng
| Nhóm | Nguồn (cap_nhat) | Ghi chú riêng |
|---|---|---|
| Bảo mật | <file nhóm trong Playbook> (YYYY-MM-DD) | |

## Checklist các nhóm
### Bảo mật
- [ ] <dòng chép từ Playbook, đã lọc> — <mức tin cậy> — <khi thay đổi chạm>

## Mẫu báo cáo
<chép từ [[Review quy trình - Checklist và báo cáo#Mẫu báo cáo]]>
```

### Lệnh review cho công cụ AI

Claude Code: tạo `.claude/skills/project-review/SKILL.md`, commit vào repo, gọi bằng `/project-review`. Không đặt tên `review` vì `/review` là bí danh của `/code-review` có sẵn.

```markdown
---
name: project-review
description: Review thay đổi theo docs/review.md. Dùng trước commit, trước PR, hoặc khi review PR.
disable-model-invocation: true
argument-hint: "[staged | branch <đích> | pr <số>]"
---

Review theo docs/review.md, đúng thứ tự, không bỏ bước:

1. Phạm vi theo $ARGUMENTS (mặc định: staged): file thay đổi và nơi dùng những gì bị đổi. Đối chiếu bảng Mảng → các mảng bị chạm (gồm mảng của nơi bị ảnh hưởng; file không khớp dòng nào hoặc chạm dòng Chung → mọi mảng).
2. Tầng máy theo bảng Tầng máy (chạy toàn bộ, không lọc), cộng lệnh thêm của các mảng bị chạm; dùng lại kết quả còn đúng, không chạy trùng. Dòng máy đã đạt thì gạch, không review lại.
3. Quét editor: từng file thay đổi chạy `code -r <file>`, chờ extension quét xong, đọc chẩn đoán của file đó.
4. Lập checklist: nhóm của các mảng bị chạm, cộng Mã nguồn; lấy hết dòng còn lại của mỗi nhóm. Mảng / nhóm bỏ qua ghi lý do.
5. Đọc diff theo checklist, đọc hết phạm vi, không đọc lướt. Dòng đạt ghi đủ: căn cứ (lệnh, file:dòng), phạm vi đã đọc, ca đã kiểm, tác động. Thiếu → nghi vấn. Dòng thuộc loại luôn cần người → chuyển mục "Cần người kiểm kỹ". Xác minh từng phát hiện.
6. Sửa trong phạm vi, trừ khi review PR người khác; hỏi trước khi đổi hành vi. Sửa xong chạy lại bước 2–3 cho file đã sửa.
7. Báo cáo theo Mẫu báo cáo: mảng đã soi, số dòng còn lại sau tầng máy và sau AI, mục "Cần người kiểm kỹ" (kèm việc xem tay của các mảng bị chạm).
```

- Bước quét editor phải ghi rõ như bước 3, nếu không AI bỏ qua và báo "0 cảnh báo" ([[Review nền tảng - Lớp tích hợp#Quét editor]]).
- Bước 5 theo [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]] và [[Review nền tảng - Phân loại kiểm tra#Luôn cần người]].
- Công cụ AI khác: cùng các bước, theo định dạng lệnh của công cụ đó. Chưa có mẫu cho từng công cụ; viết khi thật sự dùng công cụ đó.

## Nguồn

- [Claude Code — Skills](https://code.claude.com/docs/en/slash-commands)
