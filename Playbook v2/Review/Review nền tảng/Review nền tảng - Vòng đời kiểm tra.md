---
chu_de: review-nen-tang-vong-doi-kiem-tra
cap_nhat: 2026-12-03
---
# Review nền tảng - Vòng đời kiểm tra

## Mô tả

**Tác dụng:** liệt kê thứ tự các bước một thay đổi đi qua, từ lúc gõ code tới sau khi deploy. Mỗi bước ghi rõ việc đã chắc chắn và việc còn chuyển cho bước sau. Nhờ đó:
- không chạy trùng;
- không kiểm lại điều đã chắc;
- người review sau cùng chỉ còn phần thật sự cần người.

**Dùng khi:** quyết định một kiểm tra tính kết quả ở bước nào; lập checklist cho một lần review; thiết kế hook, CI, lệnh review. Từng lớp chạy thế nào: [[Review nền tảng - Lớp tích hợp]]. Mức tin cậy: [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]].

## Quy ước

### Các bước

Lệnh review chạy được ở hai thời điểm: trước commit (phạm vi là phần đã stage) và trước mở PR (phạm vi là cả nhánh). Các bước khác đi theo thứ tự trong bảng.

| Bước | Lớp | Kiểm gì | Đạt thì chắc chắn | Chuyển cho bước sau |
|---|---|---|---|---|
| 1. Lúc gõ | Editor | Format khi lưu, lint, type, chính tả, SonarQube file đang mở | Chưa tính: chỉ báo sớm, không ghi lại | Tất cả |
| 2. Review, phần máy | Lệnh review | Gọi lại hook (`pre-commit`, `pre-push`) hoặc script `ci`; quét editor từng file | Mọi kiểm tra Tự động trong phạm vi. Cảnh báo của công cụ hỗ trợ đã liệt kê | Cảnh báo cần phân loại; mọi dòng không máy kiểm được |
| 3. Review, phần AI | Lệnh review, AI ở phiên mới | Đọc diff theo checklist các nhóm thay đổi chạm tới | Dòng có đủ căn cứ | Nghi vấn, phát hiện, mục *Cần người kiểm kỹ* |
| 4. Commit | Hook `pre-commit`, `commit-msg` | Format, lint file đã stage, quét bí mật, commit message | Như bước 2, cho đúng nội dung được commit | — |
| 5. Push | Hook `pre-push` | Type check, test phần bị ảnh hưởng, tên nhánh | Như bước 2, cho phần bị ảnh hưởng | — |
| 6. CI | CI, dịch vụ GitHub | Mọi kiểm tra máy trên toàn repo, môi trường sạch: lint, type, test, build, migrate + seed từ đầu, quét bảo mật, test đầu-cuối | Mọi kiểm tra Tự động, toàn repo. **Đây là kết quả được tính** | Cảnh báo mới (CodeQL, Sonar, lỗ hổng) |
| 7. Review PR | Review PR (AI + người) | Đọc kết quả CI (không chạy lại), đọc báo cáo AI, kiểm phần Cần người, kiểm thử thủ công | Quyết định duyệt | Góp ý cho tác giả |
| 8. Merge | Luật repo | CI xanh, đủ người duyệt | Chỉ thay đổi đã qua bước 6–7 được merge | — |
| 9. Sau deploy | Smoke test | Bản vừa lên chạy được trên môi trường thật | Chạy được với cấu hình thật | Lỗi → quay lui ([[Deploy - Kiểu triển khai và quay lui]]) |
| 10. Định kỳ | Lịch chạy, dịch vụ GitHub | Lỗ hổng mới công bố, lệch hạ tầng | — | Việc mới (PR Dependabot, sửa lệch) |

- Mỗi kiểm tra có **một bước chính**: bước mà kết quả được tính. Chạy ở bước sớm hơn chỉ để báo sớm.
- Sửa ở bước nào thì chạy lại máy cho phần đã sửa trước khi đi tiếp.

### Gạch bớt sau mỗi bước

Mỗi bước nhận danh sách còn lại của bước trước, rồi gạch theo [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]]:

1. **Máy** (bước 2, 4, 5, 6): dòng Chắc chắn đã đạt → gạch. Công cụ hỗ trợ không có cảnh báo mới → gạch; có cảnh báo → chuyển AI.
2. **AI** (bước 3): kiểm các dòng còn lại theo checklist. Dòng đủ căn cứ → Có căn cứ. Không đủ → nghi vấn. Thuộc [[Review nền tảng - Phân loại kiểm tra#Luôn cần người]] → chuyển thẳng cho người.
3. **Người** (bước 7):
   - Dòng Có căn cứ: kiểm lại căn cứ.
   - Nghi vấn và dòng Cần người: tự kiểm sâu.
   - Không xem lại dòng máy đã gạch.

Ví dụ một thay đổi thêm API và form, checklist có 30 dòng:

| Sau bước | Còn lại | Ghi chú |
|---|---|---|
| Lập checklist | 30 | Lấy từ các nhóm thay đổi chạm tới |
| Máy | 19 | 11 dòng format, lint, type, bí mật, test chạy qua, build đã đạt |
| AI | 19, chia 3 loại | 12 Có căn cứ (người kiểm lại căn cứ); 4 nghi vấn; 3 Cần người (giao diện, nghiệp vụ không ghi trong tài liệu) |
| Người | 7 kiểm sâu, 12 kiểm lại căn cứ | |

### Không chạy trùng

- Mỗi lệnh kiểm tra **định nghĩa một lần** trong script của dự án (`package.json` scripts, `Makefile`, `composer.json` scripts…). Hook, CI và lệnh review cùng gọi script đó nên không lệch nhau.
- Lệnh review **không có lệnh kiểm riêng**. Nó gọi lại hook (`lefthook run pre-commit`, `lefthook run pre-push`) hoặc script `ci` ([[Git - CI#Chạy CI ở máy]]).
- Review PR người khác → đọc kết quả CI của commit cuối PR (`gh pr checks <số>`), không chạy lại ở máy. Chỉ chạy ở máy những kiểm tra CI không có (thường là quét editor).
- Kiểm tra có ở cả editor và CI (SonarQube): trước commit dùng kết quả editor; khi review PR dùng kết quả CI.
- AI và người không báo lại điều máy đã kiểm.

### Dùng lại kết quả và cache

- Kết quả đã có cho **đúng nội dung đó** (cùng commit, hoặc cùng phần đã stage chưa sửa thêm) → dùng lại, ghi nguồn kết quả. Sửa file sau đó → chạy lại cho file đã sửa.
- Công cụ có cache kết quả để chạy nhanh (cache của linter, type check tăng dần). Cache nhanh nhưng có thể báo đạt sai sau khi đổi cấu hình công cụ, đổi phiên bản công cụ hoặc đổi file mà kết quả phụ thuộc. Nghi kết quả cũ → chạy lại không dùng cache.
- CI chạy trong môi trường sạch, nên là kết quả được tính. Cache trong CI chỉ dùng cho dependency (khoá theo lockfile), không dùng cho kết quả kiểm tra.

## Bẫy

- Hook và CI gọi lệnh khác nhau → máy qua, CI đỏ (hoặc ngược lại).
- Lệnh review tự chạy lint riêng rồi hook chạy lint lần nữa → tốn thời gian, hai kết quả có thể lệch.
- Dùng lại kết quả cũ sau khi đã sửa file → báo đạt sai.
- Coi test chạy qua là logic đúng → bỏ sót test viết sai. Test chạy qua chỉ gạch dòng "test chạy được"; dòng "test kiểm đúng hành vi" vẫn còn.

## Nguồn

- [ISTQB — Certified Tester Foundation Level v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0) (kiểm sớm, kiểm tĩnh và động)
- [Google Engineering Practices — What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
