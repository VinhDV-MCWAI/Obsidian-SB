---
chu_de: review-giao-dien-truy-cap-duoc
cap_nhat: 2026-12-03
---
# Review giao diện - Truy cập được

## Mô tả

**Tác dụng:** mọi người dùng được giao diện: người chỉ dùng bàn phím, người dùng trình đọc màn hình, người nhìn kém, người phóng to chữ, người khó thao tác chính xác. Mức mục tiêu thường là WCAG 2.2 mức AA.

**Dùng khi:** thay đổi chạm tới component, form, dialog, menu, màu, ảnh, icon, chuyển động, cấu trúc trang.

## Quy ước

- Máy (lint truy cập được, axe) chỉ bắt một phần lỗi, chủ yếu lỗi có trong markup. Dùng bàn phím, đọc bằng trình đọc màn hình, phóng to vẫn phải người thử.
- Dùng thẻ HTML đúng nghĩa trước (`button`, `a`, `label`, `nav`, `h1`–`h6`); chỉ thêm ARIA khi HTML không có thẻ phù hợp. ARIA sai còn tệ hơn không có ARIA.

## Checklist

### Đánh dấu và nội dung

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Ảnh có `alt` (ảnh trang trí: `alt=""`); icon không kèm chữ có tên đọc được (`aria-label`) | Web, Extension | Tự động: eslint-plugin-jsx-a11y / eslint-plugin-vuejs-accessibility; axe | Chắc chắn | Lúc gõ; CI | Ảnh, icon, nút chỉ có icon |
| Ô nhập có nhãn gắn với ô (`label`); lỗi của ô được đọc kèm ô (`aria-describedby`) | Web, Extension | Tự động một phần: lint truy cập được, axe; kiểm thử với trình đọc màn hình | Cần xem cảnh báo | CI; Review PR | Form |
| Phần tử bấm được là `button` (hành động) hoặc `a` có `href` (điều hướng; nhờ vậy mở được ở tab mới), không phải `div` / `span` gắn sự kiện click | Web, Extension | Tự động: lint truy cập được (`click-events-have-key-events`, `no-static-element-interactions`, `anchor-is-valid`) | Chắc chắn | Lúc gõ; CI | Phần tử bấm được, link, nút điều hướng |
| Trang có `title` riêng, một `h1`, heading đúng thứ bậc, vùng chính (`main`, `nav`) | Web | Tự động một phần: axe, Lighthouse; AI review | Cần xem cảnh báo | CI; Review AI | Trang mới, bố cục |
| ARIA dùng đúng (vai trò, trạng thái như `aria-expanded` cập nhật theo thao tác) | Web, Extension | Công cụ hỗ trợ: axe; kiểm thử với trình đọc màn hình | Cần xem cảnh báo | CI; Review PR | Component tự làm (menu, tab, combobox) |
| Thông báo xuất hiện động (lưu xong, lỗi) được trình đọc màn hình đọc (`aria-live` / `role="status"`) | Web, Extension | AI review; kiểm thử với trình đọc màn hình | Cần người | Review PR | Toast, thông báo |

### Bàn phím và focus

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Dùng được hoàn toàn bằng bàn phím (`Tab`, `Enter`, `Space`, `Esc`, phím mũi tên cho menu / tab); thứ tự focus theo thứ tự đọc | Web, Extension | Kiểm thử thủ công bằng bàn phím; test đầu-cuối bằng phím | Chắc chắn khi có test; không thì Cần người | Review PR | Mọi thao tác mới |
| Thấy được ô đang focus; ô đang focus không bị che (header dính, banner cookie) | Web, Extension | Kiểm thử thủ công | Cần người | Review PR | CSS `outline`, phần tử dính |
| Dialog: mở thì focus vào dialog, `Tab` không ra ngoài, đóng thì focus trả về nút đã mở | Web, Extension | Test đầu-cuối; kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | Review PR | Dialog, menu thả |
| Phần tử ẩn bằng CSS không nhận focus (`hidden`, `inert`, `display: none`) | Web, Extension | Kiểm thử thủ công bằng `Tab`; axe | Cần xem cảnh báo | Review PR | Phần tử ẩn / hiện |
| Thao tác kéo thả có cách làm khác không cần kéo (nút, menu) | Web, Extension | Review thủ công | Cần người | Review PR | Kéo thả |

### Nhìn và thao tác

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Tương phản chữ ≥ 4,5:1 (chữ lớn ≥ 3:1); viền ô nhập, icon, trạng thái focus ≥ 3:1 | Web, Extension | Tự động một phần: axe, Lighthouse (chữ); kiểm thử thủ công (thành phần giao diện) | Cần xem cảnh báo | CI; Review PR | Màu |
| Không chỉ dùng màu để báo thông tin (lỗi, trạng thái, biểu đồ) | Web, Extension | Review thủ công | Cần người | Review PR | Trạng thái, biểu đồ |
| Phóng to 200% / màn hình rộng 320 px không mất nội dung, không cuộn hai chiều | Web | Kiểm thử thủ công | Cần người | Review PR | Bố cục |
| Vùng bấm đủ lớn (tối thiểu 24 × 24 px hoặc đủ khoảng cách) | Web, Extension | Kiểm thử thủ công; Lighthouse | Cần xem cảnh báo | Review PR | Nút nhỏ, icon bấm được |
| Chuyển động lớn tôn trọng `prefers-reduced-motion`; không nhấp nháy quá 3 lần / giây | Web | AI review CSS | Có căn cứ | Review AI | Animation |
| Đăng nhập không bắt nhớ / chép tay: cho dán vào ô mật khẩu, cho trình quản lý mật khẩu điền | Web | AI review; kiểm thử thủ công | Có căn cứ | Review AI | Form đăng nhập, mã xác thực |

## Bẫy

- Ẩn phần tử bằng CSS (`opacity: 0`, đưa ra ngoài màn hình) nhưng vẫn focus được bằng bàn phím → focus "biến mất".
- Bỏ `outline` của focus vì "xấu" mà không thay bằng kiểu focus khác → người dùng bàn phím không biết mình đang ở đâu.
- Lighthouse 100 điểm truy cập được rồi coi là xong → bàn phím, trình đọc màn hình chưa ai thử.

## Công cụ

- eslint-plugin-jsx-a11y (React), eslint-plugin-vuejs-accessibility (Vue).
- axe (extension axe DevTools, `@axe-core/playwright` trong test đầu-cuối), Lighthouse.
- Trình đọc màn hình: NVDA (Windows), VoiceOver (macOS / iOS), TalkBack (Android).

## Nguồn

- [WCAG 2.2 — Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [W3C — What's New in WCAG 2.2](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/)
- [W3C — ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Playwright — Accessibility testing](https://playwright.dev/docs/accessibility-testing)
