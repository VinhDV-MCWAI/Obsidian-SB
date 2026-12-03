---
chu_de: review-danh-muc-ha-tang-trien-khai
cap_nhat: 2026-12-03
---
# Review danh mục - Hạ tầng và triển khai

## Mô tả

**Tác dụng:** thay đổi hạ tầng không mở thêm quyền / cổng ngoài ý muốn, không xoá hay tạo lại tài nguyên ngoài ý muốn, build ra cùng kết quả mỗi lần, chạy lại an toàn, và bản mới thật sự chạy sau deploy.

**Dùng khi:** thay đổi chạm tới Dockerfile, compose, workflow CI, IaC (Terraform…), script triển khai, cấu hình máy chủ / proxy, cấu hình môi trường. Quy định nằm ở phần Git và Deploy; file này chỉ liệt kê cách kiểm:

- Workflow CI: [[Git - CI]].
- Terraform: [[Deploy - Hạ tầng bằng Terraform]].
- Môi trường: [[Deploy - Môi trường và sandbox]]; bí mật và cấu hình: [[Deploy - Cấu hình và bí mật]].
- Các bước deploy, smoke test: [[Deploy - Quy trình triển khai]]; quay lui: [[Deploy - Kiểu triển khai và quay lui]].

## Quy ước

- Cú pháp và lỗi phổ biến do máy kiểm (actionlint, hadolint, shellcheck, `terraform validate`, tflint, Checkov / Trivy). Review soi **ý nghĩa**: quyền, bí mật, ảnh hưởng lên môi trường thật.
- IaC: đọc kết quả `terraform plan`, không chỉ đọc diff code.

## Checklist

### Container

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Dockerfile đúng cú pháp và thói quen tốt | Hạ tầng | Tự động: hadolint | Chắc chắn | CI; sớm: lúc gõ | Dockerfile |
| File compose hợp lệ | Hạ tầng | Tự động: `docker compose config` | Chắc chắn | CI | File compose |
| Image gốc ghim phiên bản cụ thể (hoặc digest), không dùng `latest` | Hạ tầng | Tự động: hadolint (`DL3007`) | Chắc chắn | CI | Dockerfile |
| Container không chạy bằng `root` | Hạ tầng | Công cụ hỗ trợ: Checkov / Trivy config; AI review | Cần xem cảnh báo | CI; Review AI | Dockerfile |
| Không chép bí mật / `.env` vào image; có `.dockerignore`; bí mật lúc build dùng `--mount=type=secret`, không dùng `ARG` / `ENV` | Hạ tầng | Công cụ hỗ trợ: Trivy (quét bí mật trong image); AI review | Cần xem cảnh báo | CI; Review AI | Dockerfile, `.dockerignore` |
| Image production không chứa công cụ build (nhiều giai đoạn — multi-stage) | Hạ tầng | AI review | Có căn cứ | Review AI | Dockerfile |
| Image không có lỗ hổng mức cao đã biết | Hạ tầng | Công cụ hỗ trợ: Trivy image, Docker Scout | Cần xem cảnh báo | CI; Định kỳ | Image gốc, gói cài trong image |
| Compose / cấu hình chạy production không mở cổng DB, cache ra ngoài | Hạ tầng | AI review | Có căn cứ | Review AI | Cổng, mạng trong compose |

### Workflow CI

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Workflow đúng cú pháp, biểu thức hợp lệ | Hạ tầng | Tự động: actionlint | Chắc chắn | CI; sớm: lúc gõ | Workflow |
| Workflow theo [[Git - CI#Bảo mật của Actions]]: token chỉ đọc, action ghim SHA, không `pull_request_target` chạy code PR, không chèn giá trị người dùng vào `run:` | Hạ tầng | Công cụ hỗ trợ: zizmor; AI review | Cần xem cảnh báo | CI; Review AI | Workflow |
| Job có `timeout-minutes`; `concurrency` huỷ lượt cũ; khoá cache có mã băm lockfile | Hạ tầng | AI review | Có căn cứ | Review AI | Workflow |
| Secret chỉ cấp cho job / environment cần nó; deploy production qua environment có người duyệt | Hạ tầng | AI review | Có căn cứ | Review AI | Workflow deploy, secrets |

### IaC

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Code Terraform đúng định dạng, hợp lệ | Hạ tầng | Tự động: `terraform fmt -check`, `terraform validate`, tflint | Chắc chắn | CI | File `.tf` |
| `plan` không có xoá / tạo lại tài nguyên ngoài ý muốn ([[Deploy - Hạ tầng bằng Terraform#Plan và apply]]) | Hạ tầng | Đọc kết quả plan trong CI | Cần người | Review PR | File `.tf`, biến |
| Không mở cổng, bucket, DB ra công khai ngoài ý muốn; quyền IAM chỉ đủ việc | Hạ tầng | Công cụ hỗ trợ: Checkov / Trivy config; AI review | Cần xem cảnh báo | CI; Review AI | Mạng, bucket, IAM |
| Tài nguyên giữ dữ liệu có chống xoá ([[Deploy - Hạ tầng bằng Terraform#Bảo vệ tài nguyên giữ dữ liệu]]) | Hạ tầng, DB | AI review; Checkov | Cần xem cảnh báo | Review AI | DB, bucket, DNS mới |
| Bí mật lấy từ kho bí mật; file state không commit vào repo ([[Deploy - Hạ tầng bằng Terraform#State]]) | Hạ tầng | Tự động: quét bí mật; `.gitignore`; AI review | Chắc chắn | Commit; CI | File `.tf`, `.gitignore` |
| Chi phí thay đổi đã xem khi thêm / nâng tài nguyên lớn | Hạ tầng | Công cụ hỗ trợ: Infracost; người quyết | Cần người | Review PR | Tài nguyên mới, đổi cỡ máy |
| Hạ tầng thật không lệch khỏi code ([[Deploy - Hạ tầng bằng Terraform#Lệch hạ tầng (drift)]]) | Hạ tầng | Tự động: `plan` định kỳ | Cần xem cảnh báo | Định kỳ | — |

### Script, máy chủ và môi trường

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Script shell không có lỗi phổ biến (thiếu ngoặc kép, biến chưa đặt) | Hạ tầng | Tự động: shellcheck | Chắc chắn | CI; sớm: lúc gõ | Script shell |
| Script dừng ngay khi có lỗi (`set -euo pipefail`); chạy lại không hỏng | Hạ tầng | AI review | Có căn cứ | Review AI | Script triển khai |
| Thay đổi áp dụng đúng môi trường (dev / staging / production) | Hạ tầng | AI review | Có căn cứ | Review AI | Cấu hình theo môi trường |
| Mỗi môi trường dùng đúng tài nguyên của mình: DB, bucket, hàng đợi, mail của dev / test không trỏ vào production và ngược lại | Hạ tầng | AI review cấu hình; review thủ công giá trị trên môi trường | Cần người | Review PR | Biến môi trường, cấu hình kết nối |
| Đổi đường dẫn / cổng của ứng dụng → health check, proxy, load balancer đã sửa theo | Hạ tầng | AI review; smoke test sau deploy | Chắc chắn khi smoke test chạy | Sau deploy | Cổng, đường dẫn, proxy |
| Có cách quay lui cho đúng loại thay đổi ([[Deploy - Kiểu triển khai và quay lui#Quay lui theo loại thay đổi]]) | Hạ tầng | Review thủ công | Cần người | Review PR | Thay đổi hạ tầng, deploy |

### Build và sau deploy

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Build chạy được (script build, `docker build`) | Mọi | Tự động: CI | Chắc chắn | CI | Mọi thay đổi |
| Build một lần trong CI, deploy đúng bản đã build cho mọi môi trường ([[Deploy - Quy trình triển khai#1. Build một lần trong CI]]) | Hạ tầng | AI review workflow | Có căn cứ | Review AI | Workflow build / deploy |
| Thứ tự deploy đúng: migration, hạ tầng trước ứng dụng; bản mới chạy được với cấu trúc / hạ tầng cũ trong lúc chuyển ([[Review dữ liệu - Migration và seeder#Quy ước]]) | Hạ tầng, DB | Review thủ công | Cần người | Review PR | Thay đổi vừa hạ tầng / DB vừa ứng dụng |
| Sau deploy: bản đang chạy đúng tag, health check đạt ([[Deploy - Quy trình triển khai#3. Smoke test]]) | Hạ tầng | Tự động: smoke test | Chắc chắn | Sau deploy | Mọi lần deploy |
| Sau deploy: tỉ lệ lỗi, độ trễ không tăng so với trước | API, Web, Service | Xem công cụ theo dõi lỗi / số đo | Cần người | Sau deploy | Mọi lần deploy |

## Bẫy

- Duyệt PR Terraform chỉ đọc diff code; plan lại có dòng tạo lại DB vì một thuộc tính bắt buộc thay thế.
- Đặt bí mật bằng `ARG` lúc build → bí mật nằm trong lịch sử layer của image.
- Biến môi trường của staging chép từ production, quên đổi chuỗi kết nối → staging ghi vào DB production.

## Công cụ

- hadolint, actionlint, zizmor, shellcheck, tflint.
- Checkov, Trivy (`trivy config` cho IaC / Dockerfile, `trivy image` cho image), Docker Scout.
- Infracost (chi phí của plan Terraform).

## Nguồn

- [Docker — Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Docker — Build secrets](https://docs.docker.com/build/building/secrets/)
- [Terraform — terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan)
- [hadolint](https://github.com/hadolint/hadolint)
- [zizmor](https://docs.zizmor.sh/)
- [Checkov](https://www.checkov.io/)
- [Trivy](https://trivy.dev/)
