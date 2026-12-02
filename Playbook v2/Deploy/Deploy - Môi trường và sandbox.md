---
chu_de: deploy-moi-truong
cap_nhat: 2026-12-03
---
# Deploy - Môi trường và sandbox

## Mô tả

**Tác dụng:** mỗi môi trường có vai trò, dữ liệu, người deploy rõ ràng. Có sandbox ở máy giống production để thử deploy, quay lui, cấu hình trước khi lên môi trường thật.

**Dùng khi:** thiết lập môi trường cho dự án; thử script deploy / migration / cấu hình production ở máy; viết mục Deploy trong README.

## Quy ước

### Các môi trường

Theo mô hình nhánh của dự án ([[Git - Nhánh#Nhánh dài hạn]]); không có nhánh nào thì bỏ môi trường đó.

| Môi trường | Dùng để | Dữ liệu | Deploy |
|---|---|---|---|
| Sandbox (máy cá nhân) | Thử deploy, quay lui, cấu hình production | Seed giả | Mỗi người, tự dựng |
| `dev` | Kiểm tích hợp | Seed giả | CI tự deploy khi merge vào `dev` |
| `stg` | Kiểm thử nghiệm thu nội bộ; giống production nhất | Seed giả hoặc bản sao đã ẩn danh | CI, theo tag |
| `trial` | Khách dùng thử (UAT) | Dữ liệu của khách dùng thử | CI, sau `stg`, cùng tag |
| `production` | Người dùng thật | Thật | CI, team `release` duyệt |

- Mọi môi trường chạy **cùng một bản build**, chỉ khác giá trị cấu hình ([[Deploy - Quy trình triển khai#Nguyên tắc]]).
- Mỗi môi trường có bí mật, tài khoản dịch vụ, bucket riêng; dùng chung thì lộ ở `stg` là lộ cả `production`. Nên tách tài khoản AWS riêng cho `production` (tuỳ chọn #2).
- Dữ liệu production chỉ xuống môi trường thấp hơn sau khi ẩn danh (tên, mail, số điện thoại, địa chỉ, thông tin thanh toán).
- Môi trường thấp không gửi mail / tin nhắn thật cho người ngoài: mail đi vào Mailpit, hoặc chỉ cho phép địa chỉ của nhóm.

### Sandbox

- Dựng bằng Docker Compose, gồm:
  - App build từ **target production** của Dockerfile, không phải image dev.
  - DB cùng phiên bản production.
  - Mailpit bắt mail, Moto giả lập AWS (S3, SQS, SSM…).
- Thử từ trạng thái trống (`down -v` rồi dựng lại), không thử trên sandbox đang chạy sẵn: lỗi thiếu bước chỉ lộ ra khi dựng từ đầu.
- Dùng để thử:
  - Script deploy / quay lui ([[Deploy - Kiểu triển khai và quay lui]]).
  - Migration trên bản sao dữ liệu đã ẩn danh.
  - Cấu hình theo đúng cách production nạp (cache cấu hình, proxy, HTTPS).

### Mục Deploy trong README

README của dự án ([[Git - Khởi tạo repo#README]]) có mục Deploy:

- Các môi trường, URL, ai duyệt production.
- Lệnh deploy, quay lui; link tới workflow.
- Lấy cấu hình ở đâu, xin quyền ai.
- Dựng sandbox.

Người chưa từng deploy dự án làm theo README được trên sandbox mà không phải hỏi.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Các môi trường | Theo mô hình nhánh của dự án | — | Hạ tầng |
| 2 | Tách tài khoản cloud | Tài khoản riêng cho `production` | Dự án nhỏ, một tài khoản → tách bằng tiền tố tên + IAM theo môi trường | Cloud |
| 3 | Dữ liệu `stg` | Seed giả | Cần dữ liệu giống thật để nghiệm thu → bản sao đã ẩn danh | Môi trường |
| 4 | Giả lập AWS | Moto (không cần tài khoản) | Nhóm đã có tài khoản LocalStack, cần dịch vụ Moto không có → LocalStack | Repo |
| 5 | Mail ở môi trường thấp | Mailpit | `stg` cần mail thật để khách kiểm → chỉ cho phép địa chỉ trong danh sách | Môi trường |

## Thiết lập

### compose.sandbox.yaml

```yaml
services:
  app:
    build: { context: ., target: production }
    env_file: .env.sandbox
    environment:
      AWS_ENDPOINT_URL: http://aws:5000      # SDK AWS gọi Moto thay vì AWS thật
      AWS_ACCESS_KEY_ID: test
      AWS_SECRET_ACCESS_KEY: test
      MAIL_HOST: mail
      MAIL_PORT: "1025"
    ports: ["8080:8080"]
    depends_on:
      db: { condition: service_healthy }
  db:
    image: postgres:16                       # cùng phiên bản production
    environment: { POSTGRES_PASSWORD: sandbox }
    healthcheck: { test: ["CMD", "pg_isready", "-U", "postgres"], interval: 5s, retries: 10 }
  mail:
    image: axllent/mailpit:<phiên bản>       # xem mail ở http://localhost:8025
    ports: ["8025:8025"]
  aws:
    image: motoserver/moto:<phiên bản>
    ports: ["5000:5000"]
```

```bash
docker compose -f compose.sandbox.yaml down -v
docker compose -f compose.sandbox.yaml up -d --build --wait
```

### Khác nhau theo hệ điều hành

- macOS / Windows: Docker Desktop. Linux / máy chủ Ubuntu: Docker Engine + plugin `docker compose`.
- Windows: bật backend WSL 2, để code trong ổ của WSL (`~/…`), không để ở `/mnt/c` vì chậm.
- Container gọi dịch vụ chạy trên máy: dùng `host.docker.internal`. Linux phải thêm `extra_hosts: ["host.docker.internal:host-gateway"]`.

## Bẫy

- Sandbox dùng image dev (có công cụ build, debug bật) → lỗi chỉ có ở image production không lộ ra.
- Script deploy gọi thẳng AWS thật từ sandbox vì quên `AWS_ENDPOINT_URL` → đặt khoá giả `test` để lỡ gọi AWS thật thì bị từ chối.
- LocalStack bản mới cần auth token; MinIO đã ngừng phát hành image miễn phí. Ghi chú cũ dùng hai công cụ này phải kiểm lại.

## Công cụ

- Docker Desktop / Docker Engine, Docker Compose v2.
- Mailpit, Moto server.

## Nguồn

- [Docker Compose — Startup order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Moto — Server mode](https://docs.getmoto.org/en/latest/docs/server_mode.html)
- [Mailpit](https://mailpit.axllent.org/)
- [AWS SDKs — Service-specific endpoints](https://docs.aws.amazon.com/sdkref/latest/guide/feature-ss-endpoints.html)
- [LocalStack — Moving to a single image](https://blog.localstack.cloud/localstack-single-image-next-steps/)
