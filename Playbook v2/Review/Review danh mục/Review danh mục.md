---
loai: ban-do
cap_nhat: 2026-12-03
---
# Review danh mục

Tra kiểm tra theo nhóm vấn đề. Mỗi dòng có hồ sơ, cách kiểm, mức tin cậy, bước chính, khi thay đổi chạm ([[Review nền tảng - Phân loại kiểm tra#Sáu thuộc tính của một kiểm tra]]). Chỉ mở nhóm mà thay đổi chạm tới.

| Nhóm | Làm gì |
|---|---|
| [[Review mã nguồn]] | Định dạng, chính tả, lint, kiểu (input / output / return), thiết kế, đặt tên, comment, trùng lặp, độ phức tạp, code thừa, xoá / thêm đủ, commit |
| [[Review đúng chức năng]] | Đúng yêu cầu, nơi gọi, nhập liệu, giá trị biên, rỗng / null, bất đồng bộ, bấm lặp, đồng thời, thao tác hàng loạt, nhập / xuất file |
| [[Review bảo mật]] | Xác thực, phiên, phân quyền, đầu vào / đầu ra (injection, XSS, SSRF), file upload, chống lạm dụng, bí mật, cấu hình, thư viện |
| [[Review dữ liệu]] | Migration (chạy được, quay lui, hai bước, bảng lớn), kiểu cột, seeder; ràng buộc, giao dịch, xoá / xoá mềm, sao lưu và phục hồi |
| [[Review danh mục - Hợp đồng và tương thích]] | Khớp hai đầu (đặc tả, tên trường, sự kiện, key đa ngôn ngữ), client cũ và phá tương thích, cấu hình / biến môi trường, nâng thư viện |
| [[Review hiệu năng]] | Truy vấn, xử lý, chịu tải; cache ứng dụng, trình duyệt, CDN; tải trang (bundle, ảnh, font), hiển thị, Core Web Vitals |
| [[Review danh mục - Tin cậy và vận hành]] | Xử lý lỗi, nguồn lỗi; dịch vụ ngoài (timeout, thử lại, ngắt mạch, giả lập lỗi, webhook); việc nền, lịch chạy; log, theo dõi, nhật ký kiểm toán, health check |
| [[Review giao diện]] | UI, UX (trạng thái, form, dialog, phản hồi), truy cập được (WCAG 2.2 AA), đa ngôn ngữ và văn bản (chữ cứng, chữ dài, định dạng, tiếng Nhật, bộ gõ) |
| [[Review danh mục - SEO]] | Thẻ và nội dung (`meta description`, HTML có nội dung, dữ liệu có cấu trúc), thu thập và lập chỉ mục (301, `canonical`, 404, `noindex`, staging, sitemap, `hreflang`) |
| [[Review danh mục - Trình duyệt và thiết bị]] | Tải lại, đóng tab, back / forward, URL sâu, nhiều tab, phiên, mạng chậm / mất; nhiều trình duyệt, hệ điều hành, điện thoại |
| [[Review danh mục - Hạ tầng và triển khai]] | Container, workflow CI, IaC (plan, công khai, IAM, chống xoá, chi phí, lệch), script, máy chủ, môi trường; build, thứ tự deploy, sau deploy |
| [[Review danh mục - Test]] | Test chạy và đủ (đúng mức, độ phủ phần thay đổi, test tái hiện lỗi), test kiểm đúng (mutation, assert, mock), test ổn định (độc lập, thời gian, chập chờn, `skip` / `only`) |
| [[Review danh mục - Extension trình duyệt]] | Manifest và quyền, service worker và vòng đời (Manifest V3), bảo mật (code từ xa, tin nhắn, CSP), content script, chính sách store |
| [[Review danh mục - Tài liệu]] | README, tài liệu tính năng / API, ghi chú phát hành, quyết định thiết kế (ADR), hướng dẫn vận hành, Markdown và link, ví dụ code |
