---
chu_de: review-giao-dien-hien-thi-thao-tac
cap_nhat: 2026-12-03
---
# Review giao diện - Hiển thị và thao tác

## Mô tả

**Tác dụng:** giao diện hiển thị đúng thiết kế ở mọi kích cỡ màn hình và mọi dữ liệu (UI), và dùng thuận: người dùng biết đang xảy ra gì, sửa lỗi dễ, không mất dữ liệu, không lỡ tay làm việc không đảo ngược được (UX).

**Dùng khi:** thay đổi chạm tới template, component, style, bố cục, form, dialog, thông báo, luồng thao tác trên màn hình.

## Quy ước

- Phần lớn nhóm này phải **nhìn và bấm thật**. AI chỉ đọc được code, nên AI liệt kê cho người review: trang, khu vực, kích cỡ màn hình, trạng thái, dữ liệu cần tự xem.
- Kích cỡ màn hình, trình duyệt, ngôn ngữ cần xem: theo danh sách dự án ghi trong [[Review áp dụng - Cấu hình review của dự án#File cấu hình review]].
- Có test so ảnh chụp (visual regression) thì phần "đúng thiết kế" của trang đã có ảnh mẫu là Chắc chắn; trang mới vẫn cần người duyệt ảnh mẫu đầu tiên.

## Checklist

### Hiển thị

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Đúng thiết kế ở mọi kích cỡ màn hình dự án hỗ trợ; không tràn, không vỡ bố cục, không có thanh cuộn ngang ngoài ý muốn | Web, Extension | Test so ảnh chụp (Playwright `toHaveScreenshot`, Chromatic) khi có; không thì kiểm thử thủ công bằng chế độ thiết bị | Chắc chắn khi có test so ảnh; không thì Cần người | CI / Review PR | Bố cục, CSS, component |
| Dữ liệu khó không vỡ giao diện: chữ rất dài / không có khoảng trắng (URL, email), số lớn, không có ảnh, danh sách rỗng / rất dài | Web, Extension | Kiểm thử thủ công với dữ liệu mẫu khó; AI liệt kê chỗ hiển thị dữ liệu người dùng | Cần người | Review PR | Hiển thị dữ liệu người dùng |
| Dùng component / biến thiết kế (màu, khoảng cách, cỡ chữ) có sẵn của dự án, không viết giá trị cứng | Web, Extension | Tự động một phần: Stylelint (cấm màu / giá trị ngoài biến); AI review | Cần xem cảnh báo | CI; Review AI | CSS, component mới |
| Có đủ trạng thái: đang tải, rỗng (có hướng dẫn việc tiếp theo), lỗi, thành công | Web, Extension | AI review liệt kê trạng thái; kiểm thử thủ công | Cần người | Review PR | Màn hình gọi dữ liệu |
| Chế độ tối / chủ đề màu (nếu dự án hỗ trợ) hiển thị đúng phần mới | Web, Extension | Kiểm thử thủ công; test so ảnh theo từng chủ đề | Chắc chắn khi có test so ảnh; không thì Cần người | Review PR | CSS, màu |

### Thao tác

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Lỗi gửi form giữ lại dữ liệu đã nhập, chỉ rõ ô sai và cách sửa, đưa focus tới ô sai đầu tiên | Web, Extension | Test đầu-cuối; kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Form |
| Thao tác xoá / không đảo ngược được có bước xác nhận nói rõ hậu quả, hoặc cho hoàn tác | Web, Extension | AI review; kiểm thử thủ công | Có căn cứ | Review AI | Nút xoá, thao tác không đảo ngược |
| Dialog dùng chung: `Esc` / bấm ra ngoài đóng theo quy ước dự án; có thay đổi chưa lưu thì hỏi trước khi đóng | Web, Extension | Test đầu-cuối; kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Dialog, modal |
| Thao tác xong có phản hồi (thông báo, cập nhật danh sách); thông báo không biến mất trước khi kịp đọc | Web, Extension | Kiểm thử thủ công | Cần người | Review PR | Thao tác ghi |
| Nút không dùng được thì nói lý do (chú thích, chữ bên cạnh), không chỉ làm mờ | Web, Extension | Review thủ công | Cần người | Review PR | Nút bị khoá theo điều kiện |
| Chữ, nhãn, thuật ngữ thống nhất với phần còn lại của sản phẩm | Web, Extension | Review thủ công | Cần người | Review PR | Chữ hiển thị mới |
| Luồng mới đã được người dùng thử như người dùng thật (kiểm thử khám phá) | Web, Extension | Kiểm thử thủ công | Cần người | Review PR | Luồng / màn hình mới |

Nơi khác:

- Bấm nhiều lần, gửi lại form: [[Review đúng chức năng - Bất đồng bộ và đồng thời#Thao tác lặp]].
- Reload / đóng tab khi có thay đổi chưa lưu, back giữ bộ lọc, mạng chậm: [[Review danh mục - Trình duyệt và thiết bị]].
- Dùng bằng bàn phím, focus trong dialog: [[Review giao diện - Truy cập được]].

## Bẫy

- Thử với dữ liệu mẫu ngắn, đẹp → chữ dài, danh sách rỗng chỉ lộ trên production.
- Cập nhật ảnh mẫu của test so ảnh hàng loạt mà không xem → test luôn xanh, mất tác dụng.

## Công cụ

- Chế độ thiết bị của DevTools; test so ảnh (Playwright `toHaveScreenshot`, Chromatic cho Storybook).
- Stylelint (`declaration-property-value-allowed-list`, `color-no-hex` khi bắt buộc dùng biến màu).

## Nguồn

- [Nielsen Norman Group — 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Playwright — Visual comparisons](https://playwright.dev/docs/test-snapshots)
