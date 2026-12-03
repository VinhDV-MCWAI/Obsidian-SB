---
chu_de: review-quy-trinh-them-van-de-moi
cap_nhat: 2026-12-03
---
# Review quy trình - Thêm vấn đề mới

## Mô tả

**Tác dụng:** mỗi vấn đề mới gặp (lỗi lọt ra sau merge, phát hiện lặp lại nhiều lần, góp ý hay) được đưa vào đúng một chỗ trong sách, để lần review sau tự kiểm, và nếu được thì máy kiểm.

**Dùng khi:** gặp lỗi mà checklist hiện có không bắt được; cùng một góp ý xuất hiện ở nhiều PR; dự án có quy tắc riêng cần kiểm.

## Quy ước

- Ưu tiên để máy kiểm: thêm được luật lint / test / hook thì **không** thêm dòng checklist cho người.
- Một vấn đề chỉ ghi ở một nhóm. Nhóm khác cần nhắc thì để một dòng link ([[Playbook common - Quy ước viết]]).
- Dòng mới viết thành điều kiểm được (đạt / không đạt), không viết lời khuyên chung.

## Cách dùng

1. **Máy bắt được không?** Có → thêm luật lint, test, hook hoặc bước CI; ghi luật / công cụ vào cột *Cách kiểm* của dòng có sẵn (nếu có). Dừng ở đây.
2. **Phân loại** theo [[Review nền tảng - Phân loại kiểm tra#Sáu thuộc tính của một kiểm tra]]:
   - Nhóm vấn đề nào trong [[Review danh mục]]; file nào trong nhóm.
   - Hồ sơ dự án, cách kiểm, mức tin cậy, bước chính, khi thay đổi chạm.
3. **Đã có dòng gần giống?** Có → sửa dòng đó cho đủ, không thêm dòng mới.
4. **Thêm dòng** vào bảng *Checklist* của file nhóm, đủ 6 cột. Nguyên nhân lỗi mà checklist chưa nói tới → thêm vào *Bẫy*. Từ mới → [[Review common - Thuật ngữ]]. Cập nhật `cap_nhat`.
5. **Không nhóm nào hợp** → nhóm mới:
   - File (hoặc thư mục, nếu từ 2 file) trong `Review danh mục/`, theo [[Playbook common - Quy ước viết]].
   - Thêm dòng ở bản đồ [[Review danh mục]], bảng nhóm ở [[Review nền tảng - Phân loại kiểm tra#Nhóm vấn đề]], menu hồ sơ ở [[Review áp dụng - Chọn kiểm tra cho dự án#Menu hồ sơ và nhóm kiểm tra]], bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]].
6. **Cập nhật dự án**: các dự án đang dùng chép lại nhóm đã đổi vào `docs/review.md` (so `cap_nhat` của nguồn).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Nơi ghi vấn đề mới | File nhóm trong Playbook, rồi cập nhật `docs/review.md` của dự án | Quy tắc chỉ riêng một dự án → chỉ ghi ở `docs/review.md`, đánh dấu "riêng" | Playbook / repo |

## Bẫy

- Thêm dòng checklist cho thứ lint bắt được → người review làm việc của máy, dòng đó dễ bị bỏ qua.
- Thêm dòng chung chung ("cẩn thận với quyền") → không ai kiểm được là đạt hay không.

## Nguồn

- [Google Engineering Practices — The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
