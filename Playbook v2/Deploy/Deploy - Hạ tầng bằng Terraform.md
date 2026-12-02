---
chu_de: deploy-terraform
cap_nhat: 2026-12-03
---
# Deploy - Hạ tầng bằng Terraform

## Mô tả

**Tác dụng:** thay đổi hạ tầng bằng Terraform mà không xoá hay tạo lại tài nguyên ngoài ý muốn. Thiếu biến thì dừng lại, không âm thầm áp dụng; biết khi hạ tầng thật lệch khỏi code.

**Dùng khi:** thiết lập Terraform cho dự án; mỗi lần `plan` / `apply`; thay thế tài nguyên; hạ tầng bị sửa tay ngoài code.

## Quy ước

### Biến

- Terraform không đọc `.env`. Biến đến từ `*.tfvars` (không commit, có bản `.example`: [[Git - Khởi tạo repo#.env.example và file cấu hình có bí mật]]) hoặc biến môi trường `TF_VAR_<tên>`. CI lấy `TF_VAR_…` từ Environment secrets / variables.
- Biến khác nhau giữa môi trường hoặc là bí mật **không đặt `default`**. Thiếu giá trị thì `plan -input=false` báo lỗi và dừng, không chạy với giá trị rỗng.
- Thêm `validation` cho biến dễ điền sai (rỗng, sai định dạng); bí mật đánh dấu `sensitive = true`.
- Bật / tắt tài nguyên bằng biến kiểu `bool` riêng (`enable_mail = true`). Không suy ra từ việc biến có giá trị hay không (`count = var.x != "" ? 1 : 0`): quên điền là tài nguyên bị xoá.

### Plan và apply

- Luôn `plan -out=tfplan` rồi `apply tfplan`: áp dụng đúng thứ đã xem. State đổi sau khi plan thì Terraform từ chối plan cũ.
- Plan có xoá / tạo lại thì dừng, người duyệt xác nhận rồi mới chạy với `ALLOW_DESTROY=1` ([[#Script plan]]). Cách soi plan: [[Review - Hạ tầng và cấu hình]].
- Apply qua CI sau khi PR merge; `production` chờ team `release` duyệt, cùng khoá `concurrency` với deploy ứng dụng ([[Deploy - Quy trình triển khai#Khoá deploy]]).
- Thay đổi vừa hạ tầng vừa ứng dụng: apply hạ tầng trước, deploy ứng dụng sau, và hạ tầng mới phải chạy được với bản ứng dụng đang chạy.

### Bảo vệ tài nguyên giữ dữ liệu

DB, bucket có dữ liệu, cấu hình gửi mail, DNS:

- `lifecycle { prevent_destroy = true }` trong code.
- Bật chống xoá phía cloud: `deletion_protection = true` (RDS, load balancer); bucket không để `force_destroy`.
- Sao lưu (snapshot) trước khi thay thế.

### State

- State để ở nơi chung có khoá: S3 với `use_lockfile = true` (Terraform ≥ 1.11; khoá bằng DynamoDB đã bị khai tử). Bucket bật versioning, mã hoá, chặn truy cập công khai.
- State chứa bí mật dạng chữ thường → chỉ CI và người quản trị hạ tầng được đọc.
- Mỗi môi trường một state riêng.
- Ghim phiên bản: `required_version`, provider dùng `~>`; commit `.terraform.lock.hcl`.

### Thay thế và đưa tài nguyên vào code

- Tài nguyên hỏng / cần dựng lại: `terraform apply -replace=<địa chỉ>` (không dùng `taint`). Cần không gián đoạn → `lifecycle { create_before_destroy = true }`.
- Tài nguyên đã tạo tay → khối `import` (Terraform ≥ 1.5) rồi `plan` tới khi không còn thay đổi. Không xoá tay để Terraform tạo lại.
- Đổi tên / dời tài nguyên trong code → khối `moved`, nếu không Terraform xoá cái cũ, tạo cái mới.
- Script cấu hình kiểu "chưa có thì tạo" phải cập nhật cả khi đã có. Nếu chỉ bỏ qua khi đã tồn tại thì cấu hình cũ được giữ nguyên mà không ai biết.

### Lệch hạ tầng (drift)

- CI chạy `plan -detailed-exitcode` mỗi ngày trên từng môi trường. Mã thoát `2` (có khác biệt) → báo lên kênh nhóm.
- Có lệch: đưa thay đổi tay vào code, hoặc apply để trả về đúng code. Không để lệch tồn tại.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Công cụ | Terraform | Cần giấy phép mã nguồn mở (MPL) → OpenTofu, cú pháp gần như giống | Repo |
| 2 | Nơi lưu state | S3 + `use_lockfile` | Không dùng AWS → backend của cloud đó (GCS, azurerm); nhóm dùng HCP Terraform → backend `cloud` | Cloud |
| 3 | Tách môi trường | Mỗi môi trường một thư mục `infra/envs/<môi trường>/`, dùng chung `infra/modules/` | Các môi trường giống hệt nhau, chỉ khác biến → workspaces | Repo |
| 4 | Nơi apply | CI, sau khi merge | Dự án cá nhân → apply ở máy, cùng script | Repo |
| 5 | Chặn plan có xoá | Chặn, cần `ALLOW_DESTROY=1` | — | Repo |
| 6 | Kiểm lệch | Mỗi ngày | Hạ tầng ít đổi → mỗi tuần | Repo |

## Thiết lập

### Cấu trúc

```
infra/
├── modules/<tên>/                  ← dùng chung
└── envs/
    ├── stg/
    │   ├── backend.tf  main.tf  variables.tf
    │   └── terraform.tfvars.example
    └── production/  (giống stg)
```

`backend.tf` và biến mẫu:

```hcl
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
  backend "s3" {
    bucket       = "<org>-tfstate"
    key          = "<app>/production.tfstate"
    region       = "ap-northeast-1"
    encrypt      = true
    use_lockfile = true
  }
}

variable "mail_from_domain" {
  type = string                       # không có default: thiếu là dừng
  validation {
    condition     = length(var.mail_from_domain) > 0
    error_message = "mail_from_domain không được rỗng."
  }
}

variable "enable_mail" {
  type    = bool
  default = true
}
```

### Script plan

`scripts/deploy/tf-plan.sh`:

```sh
#!/bin/sh
# Cách dùng: sh scripts/deploy/tf-plan.sh infra/envs/<môi-trường>
set -eu
cd "$1"
terraform init -input=false
terraform plan -input=false -lock-timeout=5m -out=tfplan
DEL=$(terraform show -json tfplan \
  | jq -r '.resource_changes[]? | select(.change.actions | index("delete")) | .address')
if [ -n "$DEL" ]; then
  echo "⚠ Plan xoá hoặc tạo lại:"; echo "$DEL"
  [ "${ALLOW_DESTROY:-0}" = "1" ] || { echo "✖ Dừng. Đã kiểm và chấp nhận thì chạy lại với ALLOW_DESTROY=1." >&2; exit 1; }
fi
echo "✔ Plan lưu ở $1/tfplan. Áp dụng: terraform -chdir=$1 apply -input=false tfplan"
```

### Trong CI

- PR: chạy `tf-plan.sh` cho từng môi trường bị đổi, đưa kết quả plan vào comment của PR để người duyệt đọc.
- Sau merge: job theo Environment chạy lại `tf-plan.sh` rồi `terraform apply -input=false tfplan`. Không dùng plan cũ từ lúc mở PR.
- `hashicorp/setup-terraform` đặt `terraform_wrapper: false`, nếu không thì `terraform show -json` bị chèn thêm dòng, `jq` đọc lỗi.
- Kiểm lệch: workflow chạy theo `schedule`, lệnh `terraform plan -input=false -lock=false -detailed-exitcode`.

## Bẫy

- Xoá khối tài nguyên khỏi code → `prevent_destroy` cũng mất theo, Terraform xoá tài nguyên. Bỏ khỏi quản lý mà không xoá thì dùng khối `removed` với `lifecycle { destroy = false }` (Terraform ≥ 1.7).
- Chạy `terraform` ở máy với biến môi trường `TF_VAR_…` hay `AWS_PROFILE` của môi trường khác → apply nhầm môi trường. Kiểm thư mục và tài khoản (`aws sts get-caller-identity`) trước khi apply.
- `terraform force-unlock` khi người khác đang apply → hai lượt cùng ghi state. Chỉ mở khoá khi chắc lượt giữ khoá đã chết.
- Thay đổi ở provider mới (nâng `~>` bản lớn) đổi cách hiểu thuộc tính → plan bất ngờ có tạo lại. Nâng provider trong PR riêng.

## Công cụ

- Terraform ≥ 1.11 (hoặc OpenTofu), `jq`.
- Lint: [[Playbook common - Các lớp kiểm tra#Danh mục kiểm tra]].

## Nguồn

- [Terraform — Backend S3](https://developer.hashicorp.com/terraform/language/backend/s3)
- [Terraform — Input variables](https://developer.hashicorp.com/terraform/language/values/variables)
- [Terraform — lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle)
- [Terraform — Refactoring (moved)](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)
- [Terraform — removed block](https://developer.hashicorp.com/terraform/language/block/removed)
- [Terraform — Import](https://developer.hashicorp.com/terraform/language/import)
- [Terraform — plan -detailed-exitcode](https://developer.hashicorp.com/terraform/cli/commands/plan)
