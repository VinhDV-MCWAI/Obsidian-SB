---
loai: ban-do
cap_nhat: 2026-12-02
---
# Review

Review một thay đổi trước commit, trước PR, khi review PR. Bản đồ cấp trên: [[Playbook v2]].

| File | Làm gì |
|---|---|
| [[Review - Quy trình]] | Phễu review máy → AI → người, việc AI hay làm sai, chọn mặt cần soi, các bước, thêm vấn đề mới vào checklist, thiết lập lệnh review cho dự án |
| [[Review - Checklist và báo cáo]] | Lập checklist cho một lần review, ghi phát hiện, mẫu báo cáo, đưa lên PR |
| [[Review - Bảo mật]] | Soi quyền, đầu vào, chống lạm dụng (rate limit, spam, vòng qua gateway), bí mật, cấu hình, thư viện |
| [[Review - Đúng nghiệp vụ và trường hợp biên]] | Soi đúng yêu cầu, nơi gọi, giá trị biên, rỗng / null, kiểu dữ liệu lúc chạy, bất đồng bộ, đồng thời |
| [[Review - Hợp đồng và tương thích]] | Soi khớp hai đầu (trường, route, env, đa ngôn ngữ, sự kiện), client cũ, nâng thư viện |
| [[Review - Dữ liệu và migration]] | Soi migration (quay lui, dữ liệu thật, hai bước, bảng lớn), ràng buộc, giao dịch, xoá |
| [[Review - Hiệu năng]] | Soi N+1, index, phân trang, xử lý theo lô, cache và làm mới cache, bundle, ảnh, Core Web Vitals |
| [[Review - Lỗi, log và vận hành]] | Soi xử lý lỗi, tách lỗi người dùng / hệ thống / dịch vụ ngoài, timeout, thử lại, việc nền, log, cấu hình theo môi trường |
| [[Review - Giao diện]] | Soi UI, UX, truy cập được (a11y), SEO; trang người phải tự xem |
| [[Review - Hạ tầng và cấu hình]] | Soi Dockerfile, IaC (`terraform plan`), script triển khai, cấu hình máy chủ |
| [[Review - Thiết kế và quy ước]] | Soi đúng lớp, dùng lại phần chung, trùng lặp, đặt tên, hằng số, phạm vi truy cập, kiểu, comment |
| [[Review - Xoá, thêm và rác]] | Soi xoá hết tham chiếu, thêm đủ nơi đăng ký, rác, phạm vi commit |
| [[Review - Test]] | Soi test viết có kiểm đúng hành vi không: fail khi bỏ thay đổi, ca biên / lỗi, mock, độc lập |
