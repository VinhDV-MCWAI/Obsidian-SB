---
loai: ban-do
cap_nhat: 2026-12-03
---
# Review hiệu năng

Nhóm Hiệu năng: không chậm, không tốn tài nguyên khi dữ liệu và người dùng thật lớn; cache không trả dữ liệu cũ hay của người khác; trang tải nhanh, phản hồi ngay. Có ngân sách / ngưỡng thì máy đo; không có thì AI review có căn cứ và người đo bằng số.

| File | Làm gì |
|---|---|
| [[Review hiệu năng - Truy vấn, xử lý và chịu tải]] | N+1, index, phân trang (keyset), chỉ lấy cột cần, đếm trên bảng lớn, tìm kiếm; gọi mạng trong vòng lặp, xử lý theo lô, stream, vòng lặp lồng, việc lâu ra việc nền; test tải, pool kết nối, bộ nhớ tăng mãi |
| [[Review hiệu năng - Cache]] | Khoá, làm mới ở mọi đường ghi, dữ liệu liên quan, TTL và dồn request, cache lỗi, đổi dạng dữ liệu; tên file có mã băm, `Cache-Control` riêng tư, `Vary`, xoá cache CDN, service worker |
| [[Review hiệu năng - Tải trang và hiển thị]] | Ngân sách bundle, thư viện mới, lazy load, script bên thứ ba, nén; ảnh (kích thước, định dạng, lazy, ảnh LCP), font, icon; render lại, debounce, ảo hoá, long task, animation, Core Web Vitals |
