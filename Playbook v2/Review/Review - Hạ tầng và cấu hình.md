---
chu_de: review-ha-tang
cap_nhat: 2026-12-02
---
# Review - Hạ tầng và cấu hình

## Mô tả

**Tác dụng:** khi đọc diff, kiểm thay đổi hạ tầng không mở thêm quyền / cổng ngoài ý muốn, không xoá hay tạo lại tài nguyên ngoài ý muốn, build ra cùng kết quả mỗi lần, và chạy lại an toàn.

**Dùng khi:** thay đổi chạm tới Dockerfile, compose, workflow CI, IaC (Terraform…), script triển khai ([[Review - Quy trình#Các mặt cần soi]]). Mọi dòng trong file này chỉ dùng cho DevOps.

## Quy ước

- Cú pháp đã do máy kiểm (hadolint, actionlint, shellcheck, `terraform validate`: [[Playbook common - Các lớp kiểm tra#Danh mục kiểm tra]]). Review soi **ý nghĩa**: quyền, bí mật, ảnh hưởng lên môi trường thật.
- IaC: đọc kết quả `terraform plan` trước khi duyệt, không chỉ đọc diff code.
- Workflow GitHub Actions: theo [[Git - CI#Bảo mật của Actions]].

## Checklist

### Container

- [ ] Image gốc ghim phiên bản cụ thể, không dùng `latest`.
- [ ] Container không chạy bằng `root`.
- [ ] Không chép bí mật / `.env` vào image; có `.dockerignore`.
- [ ] Image chạy production không chứa công cụ build (dùng multi-stage).

### IaC

- [ ] `plan` không có xoá / tạo lại tài nguyên ngoài ý muốn.
- [ ] Không mở cổng, bucket, DB ra công khai ngoài ý muốn; quyền IAM chỉ đủ việc.
- [ ] Bí mật lấy từ kho bí mật; file state không commit vào repo.

### Script triển khai và cấu hình máy chủ

- [ ] Script dừng ngay khi có lỗi (`set -euo pipefail`), chạy lại không hỏng.
- [ ] Thay đổi áp dụng đúng môi trường (dev / staging / production).
- [ ] Đổi đường dẫn / cổng của ứng dụng → health check, proxy, load balancer đã sửa theo.
- [ ] Có cách quay lui ([[Deploy - Kiểu triển khai và quay lui#Quay lui theo loại thay đổi]]).

## Nguồn

- [Docker — Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Terraform — terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
