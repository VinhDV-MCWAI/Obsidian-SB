---
loai: ban-do
cap_nhat: 2026-12-04
---
# Playbook v2

Tri thức cá nhân về quy trình phát triển phần mềm. Là bản mặc định; quy định của công ty / nhóm / dự án thắng khi khác nhau.

## Cách đọc

Áp dụng cho mọi yêu cầu, ở mọi cấp thư mục:

1. Xác định yêu cầu nói về **chủ đề** nào và cần **gì** (hiểu, làm, áp dụng, kiểm tra, xử lý lỗi, viết tài liệu…).
2. Ở bản đồ đang đọc, chọn dòng có mô tả khớp chủ đề; nhiều chủ đề thì chọn từng dòng khớp, bỏ qua dòng không khớp.
3. Mở link của dòng đã chọn:
   - Là **bản đồ** (bảng File | Làm gì) → quay lại bước 2 với bản đồ đó.
   - Là **file nội dung** → đọc danh sách tiêu đề mục, chỉ đọc mục có tiêu đề khớp điều yêu cầu cần.
4. Mục đang đọc có link → chỉ mở khi thiếu thông tin để làm tiếp, và chỉ đọc đúng mục được link tới.
5. Đủ thông tin thì dừng đọc. Không dòng nào khớp, hoặc tài liệu không đủ → hỏi, không đoán.

## Bản đồ

| Phần | Làm gì |
|---|---|
| [[Git]] | Git và GitHub: cấu hình máy, repo, nhánh, commit, hook, PR, review, merge, CI, bảo mật, dependency, phát hành |
| [[Coding]] | Viết code: quy ước, chia lớp và phần dùng chung, giá trị dùng chung FE / BE, lỗi / log / phản hồi API, DB, validate, giao diện, thiết kế trước khi làm; giải pháp cho đăng nhập và phân quyền, upload, xoá và nhật ký, tìm kiếm, việc nền, cache và dịch vụ ngoài, URL và SEO |
| [[Review]] | Sách về kiểm tra một thay đổi: phân loại kiểm tra, mức tin cậy, lớp tích hợp (editor, hook, CI…), vòng đời không chạy trùng; chọn kiểm tra theo hồ sơ dự án, công cụ, cấu hình review của dự án; review trước commit / PR, review PR, checklist, báo cáo; thuật ngữ |
| [[Test]] | Viết và chạy test: chọn mức test, lập ca kiểm cho một việc |
| [[Công cụ AI]] | Làm việc với công cụ AI viết code: quy tắc cho AI, câu giao việc, đọc báo cáo; thiết lập AI cho dự án (`AGENTS.md`, chặn đọc bí mật) |
| [[Deploy]] | Đưa bản đã qua CI lên môi trường: quy trình và khoá deploy, cấu hình và bí mật, kiểu triển khai và quay lui, Terraform, môi trường và sandbox |
| [[Playbook common]] | Mang Playbook vào dự án; quy ước viết, sửa, refactor tài liệu Playbook; tiến độ viết Playbook |
