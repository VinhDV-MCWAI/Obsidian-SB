---
chu_de: review-quy-trinh-checklist-bao-cao
cap_nhat: 2026-12-03
---
# Review quy trình - Checklist và báo cáo

## Mô tả

**Tác dụng:** khung chung cho checklist của một lần review và báo cáo. Checklist điền xong là báo cáo. Mỗi dòng ghi rõ đã kiểm gì, mức nào, bằng chứng, phạm vi, tác động, ca kiểm, nên người sau biết dòng nào tin được, dòng nào phải tự kiểm. Báo cáo của tầng AI là thứ bàn giao cho tầng người.

**Dùng khi:** bước 3 (lập checklist) và bước 7 (báo cáo) của [[Review quy trình - Các bước review]]; khi đưa góp ý lên PR.

## Quy ước

### Checklist của một lần review

- Chọn dòng theo [[Review quy trình - Các bước review#Bước 3. Lập checklist]].
- Giữ câu gốc của dòng; cần thì thêm chi tiết của thay đổi, ví dụ "`POST /orders`: kiểm quyền trên bản ghi".
- Dòng máy đã đạt chỉ ghi ở bảng *Tầng máy*, không chép lại vào checklist.
- Mỗi dòng còn lại có một kết quả:

| Kết quả | Nghĩa | Phải ghi |
|---|---|---|
| ✅ Đạt | Đã kiểm, có đủ căn cứ | Bốn trường: căn cứ, phạm vi đã đọc, ca đã kiểm, tác động ([[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]]). Thiếu trường nào → ❓ |
| ❌ Phát hiện | Lỗi đã xác minh | Mã phát hiện (P1, P2…) và chi tiết ở mục *Phát hiện* |
| ❓ Nghi vấn | Có dấu hiệu nhưng chưa đủ bằng chứng, hoặc chưa đọc hết phạm vi | Điều còn thiếu để kết luận |
| 👤 Cần người | Thuộc [[Review nền tảng - Phân loại kiểm tra#Luôn cần người]] | Cần người xem gì, ở đâu (trang, màn hình, ngôn ngữ, ca) |
| — Không áp dụng | Dòng không hợp thay đổi này | Lý do |

### Một phát hiện

Không xếp mức nặng nhẹ: mọi phát hiện đã xác minh đều phải xử lý trước khi kết thúc. Ghi đủ:

| Trường | Ghi gì |
|---|---|
| Vị trí | `file:dòng` |
| Vấn đề | Một câu |
| Bằng chứng | Đoạn code, lệnh đã chạy và kết quả |
| Kịch bản | Đầu vào / thao tác → kết quả sai |
| Tác động | Ai / chức năng nào bị ảnh hưởng |
| Đề xuất sửa | Cách sửa cụ thể |
| Độ chắc | Đã xác minh / nghi vấn |
| Mới hay có sẵn | Do thay đổi này gây ra, hay có từ trước |

Ví dụ kém: "Hàm đăng nhập có thể có vấn đề bảo mật."

Ví dụ đạt: "`AuthService.php:58` cấp phiên mà không kiểm tài khoản bị khoá. Kịch bản: tài khoản bị khoá + mật khẩu đúng → vẫn đăng nhập được. Tác động: mọi tài khoản bị khoá. Đề xuất: kiểm `is_locked` trước `createSession`."

### Quy tắc ghi

- Không bịa API, luồng chạy, quy tắc hay kết quả test. Hàm / file nhắc tới phải có thật trong repo.
- Chỉ báo lỗi khi **vi phạm quy ước có ghi** của dự án hoặc **có rủi ro thật**. Không báo thứ máy đã lo, không báo theo sở thích. Góp ý không phải lỗi để ở mục *Đề xuất*.
- Không thấy lỗi → ghi "không thấy lỗi trong phạm vi đã review" kèm giới hạn (phần chưa đọc, ca chưa thử, môi trường chưa chạy).
- Báo cáo của AI bắt buộc có mục *Cần người kiểm kỹ*.
- Báo cáo ghi số dòng còn lại sau mỗi tầng, để thấy việc đã được gạch bớt tới đâu.

## Cách dùng

### Mẫu báo cáo

```markdown
# Review: <staged | nhánh <x> so với <đích> | PR <số>> @ <commit> — N file
Hồ sơ: … · Mảng bị chạm: <UI, API…> · Đối chiếu với: <ticket / tài liệu tính năng> · Phạm vi bị ảnh hưởng: <nơi gọi, nơi dùng đã tìm>

## Tầng máy (đạt thì không review lại)
| Kiểm tra | Lệnh | Mức | Kết quả | Nguồn kết quả |
|---|---|---|---|---|
| Hook | lefthook run pre-commit && lefthook run pre-push | Chắc chắn | Đạt | Chạy sau lần sửa cuối |
| Quét editor (N file) | code -r <file> | Cần xem cảnh báo | 0 cảnh báo mới | Chạy lần này |

## Còn lại sau mỗi tầng
| Sau | Còn lại |
|---|---|
| Lập checklist | 30 |
| Máy | 19 |
| AI | 12 ✅ có căn cứ · 4 ❓ · 3 👤 · 0 ❌ |

## Checklist
### Bảo mật
| Kiểm tra | Mức | Kết quả | Căn cứ | Phạm vi đã đọc | Ca đã kiểm | Tác động |
|---|---|---|---|---|---|---|
| <dòng> | Có căn cứ | ✅ | <lệnh / file:dòng> | <file, luồng> | <ca> | <nơi khác, đã kiểm chưa> |
| <dòng> | Có căn cứ | ❌ P1 | | | | |

### Không soi
- Dữ liệu — không chạm DB

## Phát hiện
- P1 · <file:dòng> · Đã xác minh · Mới — <vấn đề>. Bằng chứng: … Kịch bản: … Tác động: … Đề xuất: …

## Đề xuất (không phải lỗi)
## Có sẵn từ trước
## Đã sửa
## Cần người kiểm kỹ
- <dòng> — <xem gì, ở đâu; vì sao: luôn cần người / chưa đọc hết / không chạy được>
## Commit
<Chỉ khi không còn ❌: git add + commit message>
```

### Đưa lên PR

Mỗi phát hiện / đề xuất là một góp ý theo dòng, mở đầu bằng nhãn của [[Git - Review và duyệt#Cách góp ý]]:

| Trong báo cáo | Nhãn trên PR |
|---|---|
| ❌ Phát hiện | `blocking:` |
| ❓ Nghi vấn | `question:` |
| Đề xuất | `suggestion:` / `nit:` |
| 👤 Cần người | Ghi trong góp ý chung của lần review, nói rõ ai cần xem gì |

## Bẫy

- Ghi ✅ chỉ kèm "đã kiểm" mà không có căn cứ → người sau không biết tin tới đâu, phải làm lại.
- Gộp nhiều vấn đề vào một phát hiện → khó sửa, khó đánh dấu đã xong.
- Báo cáo chép nguyên kết quả AI cho người review mà tác giả chưa xử lý ([[Git - Review và duyệt#AI review]]).

## Nguồn

- [Google Engineering Practices — How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html)
- [Conventional Comments](https://conventionalcomments.org/)
