---
chu_de: review-danh-muc-trinh-duyet-thiet-bi
cap_nhat: 2026-12-03
---
# Review danh mục - Trình duyệt và thiết bị

## Mô tả

**Tác dụng:** ứng dụng vẫn đúng khi người dùng làm những việc bình thường với trình duyệt: tải lại, đóng tab, back / forward, mở thẳng link, mở nhiều tab, mạng chậm hoặc mất. Ứng dụng cũng phải chạy đúng trên các trình duyệt, hệ điều hành, thiết bị mà dự án hỗ trợ. Đọc code ít khi thấy những lỗi này. Phải có test đầu-cuối hoặc người thử thật.

**Dùng khi:** thay đổi chạm tới route, form, trạng thái trang (bộ lọc, phân trang), đăng nhập / phiên, thao tác nhiều bước, lưu dữ liệu ở trình duyệt, CSS bố cục, tính năng web mới. Danh sách trình duyệt / thiết bị dự án hỗ trợ ghi ở [[Review áp dụng - Cấu hình review của dự án#Tuỳ chọn áp dụng]] (môi trường cần xem tay).

## Quy ước

- Mỗi dòng có test đầu-cuối thì mức là Chắc chắn. Chưa có test thì mức là Cần người. AI review chỉ liệt kê ca cần thử cho người.
- Trạng thái người dùng muốn giữ khi back / reload / chia sẻ link (bộ lọc, trang, tab, sắp xếp) nằm trong URL, không chỉ nằm trong bộ nhớ của trang.
- Không dùng sự kiện `unload`. Chỉ gắn `beforeunload` khi có thay đổi chưa lưu, và gỡ khi đã lưu. `unload` làm trang không vào được bfcache (bộ nhớ đệm back / forward); `beforeunload` gắn thường trực cũng không đáng tin.

## Checklist

### Tải lại, đóng tab, rời trang

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Form có thay đổi chưa lưu: reload / đóng tab / chuyển trang thì hỏi xác nhận, hoặc giữ bản nháp | Web, Extension | Test đầu-cuối; chưa có thì kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Form, trình soạn thảo |
| Reload ở mọi route hiển thị đúng trang; SPA thì server trả trang cho mọi route | Web | Test đầu-cuối | Chắc chắn khi có test | CI | Route mới |
| Đóng tab / tắt máy giữa thao tác nhiều bước (upload, thanh toán, form nhiều bước): server không để dữ liệu dở dang mãi (có trạng thái, có việc dọn) | Web + Service | AI review luồng server + kiểm thử thủ công | Cần người | Review PR | Upload, thao tác nhiều bước |
| Thao tác lâu có tiến trình / trạng thái đang xử lý; rời trang giữa chừng thì cảnh báo | Web | Kiểm thử thủ công | Cần người | Review PR | Upload, xuất file, xử lý lâu |
| Trang không dùng `unload`; `beforeunload` chỉ gắn khi có thay đổi chưa lưu | Web | AI review (tìm trong code); Lighthouse báo trang không vào được bfcache | Cần xem cảnh báo | Review AI | Code gắn sự kiện rời trang |

### Back, forward và URL

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Back / forward giữ đúng bộ lọc, trang, tab, sắp xếp | Web | Test đầu-cuối; kiểm thử thủ công | Chắc chắn khi có test | CI / Review PR | Danh sách, bộ lọc, tab |
| Trang được khôi phục từ bfcache cập nhật dữ liệu có thể đã cũ (sự kiện `pageshow` có `persisted`) | Web | AI review + kiểm thử thủ công | Cần người | Review PR | Trang có số liệu thay đổi nhanh (giỏ hàng, số dư, thông báo) |
| Mở thẳng URL sâu / link chia sẻ: chưa đăng nhập → đăng nhập xong quay về đúng URL; không có quyền → 403; id không tồn tại → 404 | Web, API | Test đầu-cuối | Chắc chắn khi có test | CI | Route mới, route có id |
| Đăng xuất rồi bấm back không xem được dữ liệu riêng | Web | Kiểm thử thủ công | Cần người | Review PR | Đăng xuất, trang dữ liệu riêng |

Link mở được ở tab mới (Ctrl / Cmd + click, chuột giữa) nhờ điều hướng bằng thẻ `a` có `href`: [[Review giao diện - Truy cập được#Đánh dấu và nội dung]].

### Nhiều tab và phiên

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Đăng xuất / đổi tài khoản ở một tab thì tab khác không thao tác tiếp bằng phiên cũ | Web | Kiểm thử thủ công | Cần người | Review PR | Đăng nhập, phiên |
| Phiên hết hạn khi đang nhập: không mất dữ liệu đã nhập, đăng nhập lại rồi gửi tiếp được | Web | Kiểm thử thủ công | Cần người | Review PR | Form dài, phiên |
| Dữ liệu lưu ở trình duyệt (`localStorage`, IndexedDB) đồng bộ giữa tab khi cần (sự kiện `storage`, `BroadcastChannel`) | Web, Extension | AI review | Có căn cứ | Review AI | Code dùng storage |

Sửa cùng dữ liệu ở hai tab: [[Review đúng chức năng - Bất đồng bộ và đồng thời#Đồng thời]].

### Mạng chậm, mất mạng

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Mạng chậm: có trạng thái đang xử lý; nút gửi khoá trong lúc chờ | Web, Extension | Kiểm thử thủ công (DevTools giả lập mạng chậm) | Cần người | Review PR | Form, thao tác gọi API |
| Request lỗi / quá thời gian: giao diện không treo ở trạng thái tải, có thông báo, thử lại được | Web, Extension | Test đầu-cuối giả lập lỗi mạng (Playwright `page.route`) | Chắc chắn khi có test | CI | Thao tác gọi API |
| Mất mạng: báo rõ, không mất dữ liệu đã nhập; có mạng lại thì gửi lại không bị trùng | Web, Extension | Kiểm thử thủ công (DevTools offline) | Cần người | Review PR | Form, thao tác ghi |

### Nhiều trình duyệt, hệ điều hành, thiết bị

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Tính năng web / CSS dùng có trong mọi trình duyệt dự án hỗ trợ (danh sách ghi bằng browserslist) | Web, Extension | Công cụ hỗ trợ: eslint-plugin-compat, stylelint-no-unsupported-browser-features; tra Baseline | Cần xem cảnh báo | CI | Dùng API web / CSS mới |
| Luồng chính chạy trên Chromium, Firefox, WebKit (Safari) | Web | Test đầu-cuối nhiều trình duyệt (Playwright projects) | Chắc chắn khi có test | CI | Luồng chính |
| Đúng trên điện thoại: chiều cao màn hình (`dvh` thay `100vh`), bàn phím ảo không che ô nhập, không dựa vào hover | Web | Kiểm thử thủ công trên máy thật hoặc dịch vụ thiết bị | Cần người | Review PR | CSS bố cục, form |
| Khác biệt hệ điều hành: phím tắt (Cmd / Ctrl), font, tên file tải về có ký tự đặc biệt / tiếng Nhật, định dạng ngày theo locale | Web | Kiểm thử thủ công | Cần người | Review PR | Phím tắt, tải file, hiển thị ngày |

## Thiết lập

Danh sách trình duyệt hỗ trợ, dùng chung cho eslint-plugin-compat, Autoprefixer, Babel, trong `package.json`:

```json
{
  "browserslist": ["defaults", "not dead"]
}
```

Chạy test đầu-cuối trên nhiều trình duyệt, trích `playwright.config.ts`:

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-safari', use: { ...devices['iPhone 13'] } },
  ],
});
```

## Cách dùng

### Thử nhanh bằng DevTools

| Muốn thử | Chrome DevTools |
|---|---|
| Kích cỡ màn hình, thiết bị cảm ứng | Device mode (Ctrl / Cmd + Shift + M) |
| Mạng chậm, mất mạng | Tab Network → Throttling: *Slow 4G*, *Offline* |
| Trang có vào bfcache không, vì sao không | Tab Application → *Back/forward cache* → *Test back/forward cache* |
| Dữ liệu lưu ở trình duyệt | Tab Application → Storage |

Giả lập không thay được máy thật: Safari iOS và bàn phím ảo phải thử trên máy thật hoặc dịch vụ thiết bị.

## Bẫy

- Giữ bộ lọc trong state của component → reload / back là mất, link chia sẻ không đúng.
- Thử trên DevTools device mode rồi coi là đã thử trên điện thoại → bỏ sót lỗi `100vh`, bàn phím ảo của Safari iOS.

## Công cụ

- Playwright (Chromium, Firefox, WebKit; giả lập thiết bị; `page.route` để giả lập lỗi mạng).
- browserslist, eslint-plugin-compat, stylelint-no-unsupported-browser-features.
- Chrome DevTools; dịch vụ thiết bị thật khi cần (BrowserStack, Sauce Labs…).

## Nguồn

- [web.dev — Back/forward cache](https://web.dev/articles/bfcache)
- [MDN — beforeunload event](https://developer.mozilla.org/en-US/docs/Web/API/Window/beforeunload_event)
- [Playwright — Browsers, Emulation](https://playwright.dev/docs/browsers)
- [browserslist](https://github.com/browserslist/browserslist)
- [eslint-plugin-compat](https://github.com/amilajack/eslint-plugin-compat)
- [web.dev — Baseline](https://web.dev/baseline)
