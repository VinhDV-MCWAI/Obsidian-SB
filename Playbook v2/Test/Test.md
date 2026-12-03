---
loai: ban-do
cap_nhat: 2026-12-04
---
# Test

Viết và chạy test cho một dự án. Đọc theo thứ tự.

| File | Làm gì |
|---|---|
| [[Test - Chiến lược và mức kiểm thử]] | Chọn mức test (đơn vị, tích hợp, hợp đồng, đầu-cuối, smoke) cho từng loại code; thứ không cần test; độ phủ, mutation testing; thiết lập mức test cho dự án |
| [[Test - Ca kiểm cho một việc]] | Lập kế hoạch test cho một việc / một lỗi: lấy ca từ yêu cầu, kỹ thuật chọn ca (phân vùng, giá trị biên, bảng quyết định, chuyển trạng thái), ca cần xác nhận trước khi chạy, mẫu kế hoạch |
| [[Test - Dữ liệu test]] | Tạo dữ liệu cho test bằng factory; tách và dọn DB test; chạy song song; cố định thời gian, ngẫu nhiên |
| [[Test - Giả lập dịch vụ ngoài]] | Thay API bên thứ ba, mail, AWS bằng bản giả; giả lập lỗi, chậm, mất kết nối, dữ liệu lạ; chặn request ra ngoài |
| [[Test - Test đầu-cuối và trình duyệt]] | Thiết lập Playwright; viết test đầu-cuối, ca trình duyệt (tải lại, back, nhiều tab, mất mạng); đăng nhập dùng lại; so ảnh chụp; smoke sau deploy |
| [[Test - Chạy test ở máy và CI]] | Script test; chạy gì ở máy / pre-push / CI / hằng đêm; thứ tự ngẫu nhiên; song song, chia máy; độ phủ phần thay đổi; job CI; xử lý test chập chờn |
