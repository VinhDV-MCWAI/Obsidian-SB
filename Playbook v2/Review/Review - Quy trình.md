---
chu_de: review-quy-trinh
cap_nhat: 2026-12-02
---
# Review - Quy trình

## Mô tả

**Tác dụng:** review theo phễu **máy → AI → người**. Mỗi tầng chỉ nhận phần tầng trước chưa chứng minh được, nên không review chồng chéo, và chất lượng tăng dần qua từng tầng.

**Dùng khi:** trước commit; trước mở / cập nhật PR; review PR người khác; thêm vấn đề mới gặp vào checklist; thiết lập review cho dự án. Thao tác trên GitHub (góp ý, approve): [[Git - Review và duyệt]]. Mẫu checklist, báo cáo: [[Review - Checklist và báo cáo]].

## Quy ước

### Phễu review

| Tầng | Ai làm | Kiểm gì | Độ tin |
|---|---|---|---|
| 1. Máy | Hook, CI, editor ([[Playbook common - Các lớp kiểm tra]]) | Format, lint, type, SonarQube, migrate + seed chạy được, test chạy qua, build | **Chắc chắn.** Đạt thì tầng sau bỏ qua |
| 2. AI | AI ở phiên mới, không phải phiên đã viết code | Phần máy không chứng minh được, theo checklist các mặt: logic, đúng / thừa / thiếu yêu cầu, test có kiểm đúng hành vi không, nội dung seed đúng không… | **Không chắc.** Dòng đạt phải có căn cứ; ghi mục *Cần người kiểm kỹ* |
| 3. Người | Người review, sau cùng | Cùng phần không chắc như tầng 2; đọc trước mục *Cần người kiểm kỹ* và [[#Việc AI hay làm sai]] | Quyết định cuối |

- Sửa ở tầng nào thì máy chạy lại phần đã sửa trước khi đi tiếp.
- Thay đổi chạm tới một mặt, dù nhỏ, thì mặt đó vào checklist. Không chia mức review theo cỡ việc.
- Soi cả nơi bị ảnh hưởng (nơi gọi, nơi dùng). Đối chiếu với yêu cầu và quy ước dự án; thiếu → hỏi.

### Việc AI hay làm sai

Người review tự kiểm, dù AI báo đạt:

- Nghiệp vụ cần hiểu ý người dùng mà tài liệu không ghi.
- Quyền, luồng dữ liệu đi qua nhiều file / dịch vụ.
- Đồng thời, thời gian, múi giờ.
- Giao diện, trải nghiệm: phải nhìn, bấm thật.
- Ảnh hưởng ra ngoài repo: client khác, dữ liệu thật, hạ tầng.
- Dòng đạt không có căn cứ; hàm / API AI nhắc tới mà repo không có; phần AI chỉ đọc lướt.

### Khi nào review

| Thời điểm | Phạm vi | Sửa hay chỉ báo |
|---|---|---|
| Trước commit | Phần đã stage (không có → thay đổi chưa commit, ghi rõ) | Sửa trong phạm vi |
| Trước mở / cập nhật PR | Cả nhánh so với nhánh đích (fetch trước) | Sửa trong phạm vi |
| Review PR người khác | Diff của PR | Chỉ báo, góp ý trên PR |
| Gặp vấn đề mới / lỗi lọt ra sau merge | Vấn đề đó | [[#Thêm vấn đề mới vào checklist]] |

### Các mặt cần soi

Thứ tự trong bảng là thứ tự soi. Cột *Áp dụng* dùng nhãn của [[Playbook common - Các lớp kiểm tra#Danh mục kiểm tra]]. Trong file mặt, dòng checklist chỉ hợp một loại dự án có nhãn `FE ·` / `BE ·` / `DevOps ·` ở đầu; dòng không nhãn dùng cho mọi loại.

| # | Mặt | File | Áp dụng | Mở khi thay đổi chạm |
|---|---|---|---|---|
| 1 | Bảo mật, chống lạm dụng | [[Review - Bảo mật]] | Mọi | API, form, quyền, đăng nhập, upload, truy vấn, đầu ra HTML, cấu hình, log, thư viện, gọi URL ra ngoài |
| 2 | Đúng nghiệp vụ, trường hợp biên | [[Review - Đúng nghiệp vụ và trường hợp biên]] | FE, BE | Mọi thay đổi hành vi |
| 3 | Hợp đồng, tương thích | [[Review - Hợp đồng và tương thích]] | FE, BE | API, sự kiện, cấu hình, biến môi trường, key đa ngôn ngữ, tên trường, phiên bản thư viện |
| 4 | Dữ liệu, migration | [[Review - Dữ liệu và migration]] | BE | Migration, cấu trúc bảng, ghi / xoá dữ liệu, seed |
| 5 | Hiệu năng | [[Review - Hiệu năng]] | FE, BE | Truy vấn, vòng lặp, danh sách, cache, gọi mạng, tài nguyên tải về trình duyệt |
| 6 | Lỗi, log, vận hành | [[Review - Lỗi, log và vận hành]] | FE, BE | Xử lý lỗi, log, việc nền, gọi dịch vụ ngoài, cấu hình theo môi trường |
| 7 | Giao diện | [[Review - Giao diện]] | FE | Template, component, style, chữ hiển thị, route trang |
| 8 | Hạ tầng, cấu hình | [[Review - Hạ tầng và cấu hình]] | DevOps | Dockerfile, compose, workflow CI, IaC, script triển khai |
| 9 | Thiết kế, quy ước | [[Review - Thiết kế và quy ước]] | Mọi | Thêm / sửa code, script, cấu hình |
| 10 | Xoá đủ, thêm đủ, rác, phạm vi commit | [[Review - Xoá, thêm và rác]] | Mọi | Mọi thay đổi |
| 11 | Test | [[Review - Test]] | Mọi | Thay đổi hành vi; thêm / sửa test |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Loại dự án, mặt áp dụng | Loại theo [[Playbook common - Các lớp kiểm tra#Tuỳ chọn áp dụng]] #1; lấy mọi mặt có cột *Áp dụng* hợp loại | Dự án không có phần đó (không DB → bỏ mặt 4) | Repo |
| 2 | Tầng máy khi review thay đổi của mình | Gọi lại hook: `lefthook run pre-commit`, `lefthook run pre-push`; mở từng file cho editor quét | Không dùng hook → gọi script của dự án / script `ci` | Repo / máy |
| 3 | Tầng máy khi review PR người khác | Đọc `gh pr checks <số>`, không chạy lại | CI thiếu kiểm tra đó → chạy ở máy sau `gh pr checkout <số>` | Máy |
| 4 | Tầng AI | Có, lệnh `project-review` ở phiên mới ([[#3. Lệnh review cho công cụ AI]]) | Dự án không dùng AI → người review đủ checklist | Repo |
| 5 | Tầng người | Có, sau cùng | Làm một mình → chính mình review sau AI | Quy ước nhóm |
| 6 | Sửa hay chỉ báo | Theo [[#Khi nào review]]. Hỏi trước khi đổi hành vi, xoá thứ có thể còn dùng ngoài repo, hoặc khi có nhiều cách sửa | — | — |
| 7 | Nơi đặt cấu hình review của dự án | `docs/review.md` trong repo | Thành viên, nhóm không đồng ý → file local như [[Playbook common - Áp dụng vào dự án#Bản ghi thiết lập]] | Repo / máy |
| 8 | Lưu báo cáo mỗi lần review | Không lưu file: trả trong chat / góp ý trên PR | Việc dài nhiều phiên → file local không commit | Máy |
| 9 | Commit sau review | AI chỉ đưa danh sách `git add` + commit message; được commit hay không theo [[Git - AI và git]] | — | — |
| 10 | Nơi ghi vấn đề mới gặp | File mặt của Playbook, rồi cập nhật `docs/review.md` của dự án | Chỉ riêng một dự án → chỉ ghi ở `docs/review.md` | Playbook / repo |

## Thiết lập

### 1. Công cụ tầng máy

Khảo sát dự án, chọn kiểm tra, cài extension: [[Playbook common - Các lớp kiểm tra#Thiết lập]]. Hook: [[Git - Hook local#Thiết lập]]. CI: [[Git - CI#Thiết lập]].

### 2. Cấu hình review của dự án

`docs/review.md`: AI đọc file này mỗi lần review, dự án không cần mở Playbook. Checklist chép từ file mặt, lọc theo loại dự án, ghi `cap_nhat` của nguồn để biết khi nào cần cập nhật.

```markdown
# Review của dự án

Loại dự án: FE + BE
Quy ước cần nạp: <đường dẫn quy ước code, kiến trúc, bảo mật của dự án>

## Tầng máy
| Bước | Lệnh | Khi nào |
|---|---|---|
| Hook | lefthook run pre-commit && lefthook run pre-push | Thay đổi của mình |
| Build, migrate + seed từ đầu | npm run ci | Thay đổi chạm build / migration / seed |
| Kết quả CI | gh pr checks <số> | Review PR |
| Quét editor | code -r <file> từng file, đọc chẩn đoán | Mọi lần |

## Mặt áp dụng
| Mặt | Áp dụng | Nguồn (cap_nhat) | Ghi chú riêng |
|---|---|---|---|
| Bảo mật | Có | Review - Bảo mật (YYYY-MM-DD) | |

## Checklist các mặt
### Bảo mật
- [ ] <dòng chép từ Playbook, đã lọc>

## Mẫu báo cáo
<chép từ Review - Checklist và báo cáo, mục Mẫu>
```

### 3. Lệnh review cho công cụ AI

Claude Code: tạo `.claude/skills/project-review/SKILL.md`, commit vào repo, gọi bằng `/project-review`. Không đặt tên `review` vì `/review` là bí danh của `/code-review` có sẵn.

```markdown
---
name: project-review
description: Review thay đổi theo docs/review.md. Dùng trước commit, trước PR, hoặc khi review PR.
disable-model-invocation: true
argument-hint: "[staged | branch <đích> | pr <số>]"
---

Review theo docs/review.md, đúng thứ tự, không bỏ bước:

1. Phạm vi theo $ARGUMENTS (mặc định: staged): file thay đổi và nơi dùng những gì bị đổi.
2. Tầng máy theo bảng Tầng máy; dùng lại kết quả còn đúng, không chạy trùng. Thứ máy đã đạt thì không review lại.
3. Quét editor: từng file thay đổi chạy `code -r <file>`, chờ extension quét xong, đọc chẩn đoán của file đó.
4. Lập checklist: mặt nào thay đổi chạm tới, dù nhỏ, lấy hết dòng của mặt đó; mặt bỏ qua ghi lý do.
5. Đọc diff theo checklist. Dòng đạt ghi căn cứ (lệnh, file:dòng). Xác minh từng phát hiện.
6. Sửa trong phạm vi, trừ khi review PR người khác; hỏi trước khi đổi hành vi. Sửa xong chạy lại bước 2–3 cho file đã sửa.
7. Báo cáo theo Mẫu báo cáo, có mục "Cần người kiểm kỹ".
```

Bước quét editor phải ghi rõ như bước 3, nếu không AI bỏ qua và báo "0 cảnh báo" ([[Playbook common - Các lớp kiểm tra#Quét editor]]). Công cụ AI khác: cùng các bước, theo định dạng lệnh của công cụ đó (phần công cụ AI, viết sau).

## Cách dùng

### Các bước

1. **Phạm vi**: file thay đổi và nơi bị ảnh hưởng (tìm trong cả repo nơi gọi hàm / API / kiểu bị đổi).

   ```bash
   git diff --cached --stat && git diff --cached --check     # trước commit
   git fetch origin && git diff origin/<đích>...HEAD --stat   # trước PR
   gh pr diff <số> --name-only                               # PR người khác
   ```

2. **Tầng máy**: gọi lại hook / CI, mở từng file cho editor quét ([[Playbook common - Các lớp kiểm tra#Không chạy trùng]]). Lỗi trong phạm vi → sửa; lỗi có sẵn từ trước → ghi lại, không sửa.
3. **Lập checklist** từ [[#Các mặt cần soi]] ([[Review - Checklist và báo cáo#Checklist của một lần review]]).
4. **Tầng AI**: chạy lệnh review ở phiên mới. Xác minh từng phát hiện; chưa đủ bằng chứng → nghi vấn.
5. **Sửa** → máy chạy lại phần đã sửa.
6. **Tầng người**: đọc báo cáo AI, kiểm mục *Cần người kiểm kỹ* và [[#Việc AI hay làm sai]], soi phần không chắc còn lại. Giao diện → tự xem trang theo [[Review - Giao diện]].
7. **Kết thúc**: còn phát hiện → sửa, lặp từ bước 5. PR người khác → góp ý theo [[Review - Checklist và báo cáo#Đưa lên PR]].

### Thêm vấn đề mới vào checklist

1. Máy bắt được → thêm luật lint / test vào tầng máy, không thêm dòng checklist.
2. Không → phân loại: mặt nào trong [[#Các mặt cần soi]], loại dự án nào (FE / BE / DevOps); mặt Giao diện thì nhóm UI / UX / truy cập được / SEO.
3. Thêm một dòng kiểm được vào *Checklist* của file mặt đó; nguyên nhân lỗi mà checklist chưa nói tới → thêm vào *Bẫy*; cập nhật `cap_nhat`.
4. Không mặt nào hợp → mặt mới: file mới + dòng trong bảng [[#Các mặt cần soi]] + bản đồ [[Review]], theo [[Playbook common - Quy ước viết]].
5. Cập nhật `docs/review.md` của các dự án đang dùng.

## Công cụ

- git, GitHub CLI (`gh pr diff`, `gh pr checks`, `gh pr checkout`), lefthook (`lefthook run <hook>`).
- Claude Code: skill `project-review`. Lệnh có sẵn `/code-review`, `/security-review` để góp ý thêm, không thay checklist.

## Nguồn

- [Claude Code — Skills](https://code.claude.com/docs/en/slash-commands)
- [lefthook — lefthook run](https://lefthook.dev/usage/commands/run)
- [Google Engineering Practices — What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
