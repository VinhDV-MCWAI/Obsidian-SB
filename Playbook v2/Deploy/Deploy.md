---
loai: ban-do
cap_nhat: 2026-12-03
---
# Deploy

Đưa một bản đã qua CI lên một môi trường. Bản đồ cấp trên: [[Playbook v2]].

| File | Làm gì |
|---|---|
| [[Deploy - Quy trình triển khai]] | Thiết lập workflow deploy; các bước mỗi lần deploy; khoá khi nhiều người cùng deploy; bước lỗi thì dừng hay quay lui; deploy tay |
| [[Deploy - Cấu hình và bí mật]] | Lưu biến môi trường / bí mật cho từng môi trường; kiểm đủ và còn dùng được trước deploy; thêm khoá mới; Lambda đọc bí mật từ SSM |
| [[Deploy - Kiểu triển khai và quay lui]] | Chọn cách đổi bản (symlink, container, rolling, Lambda alias, blue-green, canary); quay lui theo loại thay đổi; cờ tính năng; diễn tập quay lui |
| [[Deploy - Hạ tầng bằng Terraform]] | Thiết lập Terraform, biến, state; plan / apply an toàn, chặn xoá ngoài ý muốn; thay thế, import tài nguyên; phát hiện hạ tầng lệch khỏi code |
| [[Deploy - Môi trường và sandbox]] | Vai trò, dữ liệu, người deploy của từng môi trường; dựng sandbox giống production ở máy; mục Deploy trong README |
