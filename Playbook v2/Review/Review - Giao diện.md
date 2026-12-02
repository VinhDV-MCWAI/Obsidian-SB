---
chu_de: review-giao-dien
cap_nhat: 2026-12-02
---
# Review - Giao diện

## Mô tả

**Tác dụng:** khi đọc diff, kiểm giao diện hiển thị đúng (UI), dùng thuận (UX), ai cũng dùng được (truy cập được), và trang công khai tìm được trên công cụ tìm kiếm (SEO).

**Dùng khi:** thay đổi chạm tới template, component, style, chữ hiển thị, route trang ([[Review - Quy trình#Các mặt cần soi]]). Mọi dòng trong file này chỉ dùng cho FE.

## Quy ước

- Phần lớn mặt này phải **nhìn và bấm thật**. AI chỉ đọc code được, nên liệt kê cho người review: trang, khu vực, kích cỡ màn hình, ngôn ngữ cần tự xem.
- Kích cỡ màn hình, trình duyệt, ngôn ngữ cần xem: theo danh sách dự án hỗ trợ, ghi trong `docs/review.md`.
- SEO chỉ áp dụng cho trang công khai cần được tìm thấy; trang sau đăng nhập bỏ qua nhóm SEO.

## Checklist

### UI

- [ ] Đúng thiết kế ở mọi kích cỡ màn hình dự án hỗ trợ; không tràn, không vỡ bố cục.
- [ ] Đúng trên các trình duyệt / hệ điều hành dự án hỗ trợ.
- [ ] Mọi ngôn ngữ: chữ dài hơn không vỡ bố cục; không có chữ viết cứng ngoài đa ngôn ngữ; ngày, số, tiền định dạng theo ngôn ngữ.

### UX

- [ ] Có đủ trạng thái: đang tải, rỗng, lỗi, thành công.
- [ ] Lỗi gửi form giữ lại dữ liệu đã nhập, chỉ rõ ô sai.
- [ ] Thao tác xoá / không đảo ngược được có bước xác nhận.
- [ ] Quay lại, tải lại trang không làm mất trạng thái quan trọng (bộ lọc, trang đang xem).

### Truy cập được

- [ ] Dùng được hoàn toàn bằng bàn phím; thấy được ô đang focus.
- [ ] Ảnh có `alt`; ô nhập có nhãn; nút / link dùng đúng thẻ (`button`, `a`).
- [ ] Độ tương phản chữ đạt WCAG AA; không chỉ dùng màu để báo thông tin.

### SEO

- [ ] Mỗi trang có `title` và `meta description` riêng; heading đúng thứ bậc (một `h1`).
- [ ] Nội dung cần index có trong HTML trả về (render ở server / dựng sẵn), không chỉ sinh ra sau khi chạy script.
- [ ] Đổi URL có chuyển hướng 301; có `canonical`; trang không muốn index có `noindex`.
- [ ] Trang mới có trong sitemap; trang nhiều ngôn ngữ có `hreflang`.

## Bẫy

- Ẩn phần tử bằng CSS nhưng vẫn focus được bằng bàn phím.

## Công cụ

- Lighthouse (tab trong Chrome DevTools): truy cập được, SEO, hiệu năng.
- Chế độ thiết bị của DevTools để thử nhiều kích cỡ màn hình.

## Nguồn

- [WCAG 2.2 — Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [Google Search Central — SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
