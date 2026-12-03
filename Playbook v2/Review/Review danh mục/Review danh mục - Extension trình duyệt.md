---
chu_de: review-danh-muc-extension-trinh-duyet
cap_nhat: 2026-12-03
---
# Review danh mục - Extension trình duyệt

## Mô tả

**Tác dụng:** extension xin đúng quyền cần dùng, chạy đúng với vòng đời service worker của Manifest V3, không mở đường cho trang web tấn công vào extension, không làm hỏng trang nó chạy trên, và qua được duyệt của store.

**Dùng khi:** thay đổi chạm tới `manifest.json`, service worker (background), content script, popup / trang tuỳ chọn, gửi tin nhắn giữa các phần, lưu trữ của extension, bản phát hành lên store. Các nhóm khác vẫn áp dụng cho phần giao diện của extension (hồ sơ *Extension* trong từng bảng).

## Quy ước

- Theo Manifest V3. Extension cho Firefox / Safari dùng cùng mã thì ghi rõ trình duyệt hỗ trợ và khác biệt API.
- Coi trang web nơi content script chạy là **không tin cậy**: DOM, tin nhắn từ trang, dữ liệu đọc từ trang đều có thể bị kẻ xấu điều khiển.

## Checklist

### Manifest và quyền

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| `manifest.json` hợp lệ theo Manifest V3 | Extension | Tự động: `web-ext lint` (Firefox); build / nạp extension trong CI | Chắc chắn | CI | `manifest.json` |
| Chỉ xin quyền cần dùng; quyền dùng thỉnh thoảng để ở `optional_permissions`, xin lúc cần | Extension | AI review: mỗi quyền có nơi dùng trong code | Có căn cứ | Review AI | `permissions`, `optional_permissions` |
| Quyền truy cập trang (`host_permissions`, `matches` của content script) hẹp nhất có thể; dùng `activeTab` thay `<all_urls>` khi chỉ cần trang đang mở | Extension | AI review | Có căn cứ | Review AI | `host_permissions`, `content_scripts` |
| Thêm quyền gây cảnh báo ở bản cập nhật đã được tính tới: Chrome tắt extension cho tới khi người dùng đồng ý | Extension | Review thủ công | Cần người | Review PR | Thêm quyền |
| Số phiên bản tăng đúng quy ước trước khi phát hành | Extension | Tự động: script so với bản đã phát hành; AI review | Chắc chắn khi có script | CI | `version` |

### Service worker và vòng đời

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không giữ trạng thái trong biến toàn cục của service worker (bị dừng sau khoảng 30 giây không có sự kiện); trạng thái cần giữ lưu ở `chrome.storage` | Extension | AI review | Có căn cứ | Review AI | Service worker |
| Đăng ký listener ngay ở cấp trên cùng, đồng bộ (không đăng ký trong `await` / callback) | Extension | AI review | Có căn cứ | Review AI | Service worker |
| Hẹn giờ dùng `chrome.alarms`, không dùng `setTimeout` / `setInterval` dài | Extension | AI review | Có căn cứ | Review AI | Hẹn giờ, việc định kỳ |
| Cập nhật bản mới chuyển dữ liệu đã lưu sang dạng mới (`chrome.runtime.onInstalled` với `reason: "update"`) | Extension | Kiểm thử thủ công: cài bản cũ, cập nhật lên bản mới | Cần người | Review PR | Dạng dữ liệu trong storage |
| Luồng chính đã chạy thử trong trình duyệt thật với extension được nạp | Extension | Test đầu-cuối (Playwright nạp extension vào Chromium); kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Luồng chính |

### Bảo mật

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không chạy code tải từ xa (`eval`, script từ CDN, chuỗi thành code); mọi code nằm trong gói | Extension | AI review; store từ chối khi duyệt | Có căn cứ | Review AI | Tải script, `eval` |
| Không nới CSP mặc định của trang extension (`content_security_policy`) | Extension | AI review `manifest.json` | Có căn cứ | Review AI | `content_security_policy` |
| Tin nhắn nhận vào (`runtime.onMessage`, `onMessageExternal`, `window.postMessage`) kiểm người gửi và dạng dữ liệu trước khi làm việc nhạy cảm | Extension | AI review | Có căn cứ | Review AI | Xử lý tin nhắn |
| `externally_connectable` / `web_accessible_resources` chỉ mở cho trang và file cần | Extension | AI review | Có căn cứ | Review AI | `manifest.json` |
| Token / dữ liệu nhạy cảm không lưu dạng rõ trong `chrome.storage.sync` / `local` khi không cần; không đưa vào content script | Extension | AI review | Có căn cứ | Review AI | Lưu trữ, đăng nhập |

Dữ liệu đọc từ trang đưa vào giao diện của extension (escape, lọc HTML): [[Review bảo mật - Đầu vào và đầu ra]].

### Content script

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Giao diện chèn vào trang không bị CSS của trang làm vỡ và không làm vỡ trang (Shadow DOM, tiền tố class) | Extension | Kiểm thử thủ công trên các trang mục tiêu | Cần người | Review PR | Giao diện chèn vào trang |
| Trang dạng SPA đổi URL không tải lại: content script nhận ra và chạy lại đúng lúc | Extension | Kiểm thử thủ công; AI review | Cần người | Review PR | Content script trên SPA |
| Trang mục tiêu đổi cấu trúc thì extension báo / bỏ qua an toàn, không lỗi liên tục | Extension | AI review selector; kiểm thử thủ công | Có căn cứ | Review AI | Selector đọc trang |

### Store và phát hành

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Extension làm một mục đích rõ ràng (chính sách single purpose); mô tả trên store khớp chức năng | Extension | Review thủ công | Cần người | Review PR | Tính năng mới lệch mục đích |
| Thu thập dữ liệu người dùng mới đã khai trong mục quyền riêng tư của store và chính sách quyền riêng tư | Extension | Review thủ công | Cần người | Review PR | Dữ liệu thu thập mới |
| Lý do cho từng quyền đã cập nhật ở trang quản lý của store | Extension | Review thủ công | Cần người | Review PR | Thêm quyền |

## Bẫy

- Lưu trạng thái trong biến của service worker, thử ngay thì chạy, để yên một lúc thì mất vì worker bị dừng.
- Xin `<all_urls>` "cho tiện" → cảnh báo quyền đáng sợ khi cài, store duyệt lâu hoặc từ chối.
- Thêm một quyền ở bản cập nhật → extension bị tắt ở máy người dùng tới khi họ bấm đồng ý.

## Công cụ

- `web-ext lint` (Mozilla) cho manifest và mã.
- Playwright nạp extension vào Chromium (`launchPersistentContext` với `--load-extension`).
- `chrome://extensions` (chế độ nhà phát triển, xem service worker, lỗi).

## Nguồn

- [Chrome for Developers — Manifest V3 overview](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)
- [Chrome for Developers — The extension service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle)
- [Chrome for Developers — Declare permissions](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions)
- [Chrome for Developers — Stay secure](https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure)
- [Chrome Web Store — Program Policies](https://developer.chrome.com/docs/webstore/program-policies/)
- [Playwright — Chrome extensions](https://playwright.dev/docs/chrome-extensions)
- [MDN — Browser extensions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions)
