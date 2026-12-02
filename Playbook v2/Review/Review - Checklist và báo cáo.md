---
chu_de: review-checklist-bao-cao
cap_nhat: 2026-12-02
---
# Review - Checklist và báo cáo

## Mô tả

**Tác dụng:** khung chung cho checklist mỗi lần review và báo cáo. Checklist điền xong là báo cáo. Báo cáo của tầng AI là thứ bàn giao cho tầng người ([[Review - Quy trình#Phễu review]]).

**Dùng khi:** lập checklist, viết phát hiện, báo cáo, đưa góp ý lên PR.

## Quy ước

### Checklist của một lần review

- Lấy từ các file mặt mà thay đổi chạm tới, chỉ dòng hợp loại dự án, cộng dòng riêng trong `docs/review.md`.
- Giữ câu gốc; cần thì thêm chi tiết của thay đổi (ví dụ "`POST /orders`: kiểm quyền trên bản ghi").
- Mỗi dòng một kết quả:

| Ký hiệu | Nghĩa |
|---|---|
| ✅ | Đạt; ghi căn cứ (lệnh đã chạy, file:dòng đã đọc). Không nêu được căn cứ → ❓ |
| ❌ #n | Phát hiện đã xác minh |
| ❓ #n | Nghi vấn: ghi điều còn thiếu |
| — | Không áp dụng, ghi lý do |

### Một phát hiện

Không xếp mức nặng nhẹ. Ghi: **vị trí** (file:dòng) · **vấn đề** (một câu) · **bằng chứng** · **kịch bản** (đầu vào / thao tác → kết quả sai) · **đề xuất sửa** · **độ chắc** (đã xác minh / nghi vấn) · **mới** hay **có sẵn từ trước**.

Ví dụ kém: "Hàm đăng nhập có thể có vấn đề bảo mật." Ví dụ đạt: "Nhánh X cấp phiên mà không kiểm tài khoản bị khoá. Tài khoản bị khoá + mật khẩu đúng → vẫn đăng nhập được."

### Quy tắc ghi

- Không bịa API, luồng chạy, quy tắc hay kết quả test.
- Không báo thứ máy đã lo, không báo theo sở thích. Góp ý không phải lỗi để ở mục *Đề xuất*.
- Không thấy lỗi → "không thấy lỗi trong phạm vi đã review" kèm giới hạn.
- Báo cáo của AI bắt buộc có mục *Cần người kiểm kỹ* ([[Review - Quy trình#Việc AI hay làm sai]]).

## Cách dùng

### Mẫu

```markdown
# Review: <staged | nhánh <x> so với <đích> | PR #<số>> @ <commit> — N file
Loại dự án: … · Đối chiếu với: <ticket / tài liệu tính năng>

## Tầng máy (đạt thì tầng sau bỏ qua)
| Kiểm tra | Lệnh | Kết quả | Nguồn |
|---|---|---|---|
| Hook | lefthook run pre-commit && lefthook run pre-push | Đạt | Chạy sau lần sửa cuối |
| Quét editor (N file) | code -r <file> | 0 cảnh báo mới | Chạy lần này |

## Checklist
### Bảo mật
- ✅ <dòng> — <căn cứ>
- ❌ #1 <dòng>
### Không soi
- Dữ liệu và migration — không chạm DB

## Phát hiện
- #1 · <file:dòng> · Đã xác minh · Mới — <vấn đề>. Bằng chứng: … Kịch bản: … Đề xuất: …

## Đề xuất (không phải lỗi)
## Có sẵn từ trước
## Đã sửa
## Cần người kiểm kỹ
- <dòng> — <chưa chắc / đọc lướt / không chạy được / việc AI hay làm sai>
## Commit
<Chỉ khi không còn ❌: git add + commit message>
```

### Đưa lên PR

Mỗi phát hiện / đề xuất là một góp ý theo dòng, mở đầu bằng nhãn ([[Git - Review và duyệt#Cách góp ý]]):

| Trong báo cáo | Nhãn trên PR |
|---|---|
| ❌ | `blocking:` |
| ❓ | `question:` |
| Đề xuất | `suggestion:` / `nit:` |

