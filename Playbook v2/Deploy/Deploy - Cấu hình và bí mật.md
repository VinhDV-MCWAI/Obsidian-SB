---
chu_de: deploy-cau-hinh
cap_nhat: 2026-12-03
---
# Deploy - Cấu hình và bí mật

## Mô tả

**Tác dụng:** mỗi môi trường có đủ cấu hình đúng, còn dùng được, trước khi deploy. Bí mật nằm ở kho bí mật, không lộ ở console, log hay chat.

**Dùng khi:** chọn nơi lưu cấu hình cho môi trường; thêm / đổi khoá; bước kiểm cấu hình khi deploy ([[Deploy - Quy trình triển khai#Các bước]]); Lambda cần bí mật.

## Quy ước

### Nơi lưu

| Loại | Lưu ở |
|---|---|
| Bí mật dùng lúc deploy | GitHub Environment secrets; quyền vào cloud bằng OIDC ([[Git - CI#Bảo mật của Actions]]) |
| Giá trị không bí mật (URL, tên bucket) | GitHub Environment variables, hoặc tham số thường của cloud |
| Bí mật ứng dụng đọc lúc chạy, trên AWS | SSM Parameter Store, kiểu `SecureString`, đường dẫn `/<app>/<môi trường>/<KHOÁ>`. Cần tự xoay vòng (mật khẩu DB) → Secrets Manager |
| Hosting có trang quản lý env | Env của hosting |
| Máy chủ tự quản | `.env` ở `<thư mục app>/shared/`, ngoài thư mục code được deploy; quyền `600`, chủ là user chạy app |

`.env.example` là danh sách khoá của mọi môi trường ([[Git - Khởi tạo repo#.env.example và file cấu hình có bí mật]]). Khoá được để trống ở một số môi trường thì đánh dấu `# @optional` ở dòng ngay trên:

```dotenv
# Webhook Slack nhận cảnh báo
# @optional
SLACK_WEBHOOK_URL=
```

### Thêm hoặc đổi khoá

1. PR thêm khoá vào `.env.example` và ghi vào mục việc cần làm khi triển khai ([[Git - Pull request#Mẫu mô tả PR]]).
2. Người quản lý môi trường đặt giá trị vào nơi lưu của **từng** môi trường, trước khi deploy.
3. Giá trị gửi cho người khác qua link có hạn của trình quản lý mật khẩu (Bitwarden Send, 1Password), không qua chat / mail.
4. Lúc deploy, bước kiểm cấu hình dừng lại nếu còn khoá bắt buộc thiếu hoặc rỗng.

### Còn dùng được

Có khoá không có nghĩa là khoá còn dùng được: key bị thu hồi, API đổi địa chỉ, mail đổi mật khẩu.

- Khoá đổi trong lần deploy này → thử trước khi đẩy bản:
  - AWS: `aws sts get-caller-identity`.
  - SMTP: `swaks --server <host>:587 --tls --auth-user <u> --auth-password <p> --quit-after AUTH` (chỉ đăng nhập, không gửi mail).
  - API ngoài: gọi một endpoint chỉ đọc.
- Sau deploy, smoke test gọi endpoint sức khoẻ có kiểm kết nối tới các dịch vụ ([[Deploy - Quy trình triển khai#3. Smoke test]]).
- Ứng dụng kiểm cấu hình khi khởi động: thiếu / sai thì dừng với thông báo rõ, không chạy với giá trị rỗng. Cách viết: [[Coding - Chia lớp và phần dùng chung#Cấu hình]].

### Lambda

- Biến môi trường của Lambda ai có quyền đọc cấu hình hàm cũng xem được (console, API) → chỉ để **tên / đường dẫn** tham số, không để bí mật.
- Bí mật để ở SSM. Hàm đọc một lần lúc cold start (ngoài handler) rồi giữ trong bộ nhớ; không log giá trị.
- Quyền của hàm: `ssm:GetParametersByPath` trên đúng đường dẫn của môi trường, `kms:Decrypt` trên khoá mã hoá.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Nơi lưu bí mật lúc chạy | Theo bảng [[#Nơi lưu]] | Công ty đã có kho bí mật (Vault, Doppler) → dùng kho đó | Cloud / máy chủ |
| Nguồn để kiểm cấu hình lúc deploy | GitHub secrets + variables | Bí mật ở SSM → kiểm theo SSM; deploy tay → kiểm file `.env` trên máy chủ | Repo |
| Kiểm còn dùng được | Khoá đổi trong lần deploy | Dịch vụ ngoài hay đổi → mọi lần | Người deploy |
| Lambda đọc bí mật | SDK lúc cold start | Nhiều hàm, cần làm mới theo thời gian → AWS Parameters and Secrets Lambda Extension | Repo |
| Kênh gửi giá trị bí mật | Bitwarden Send | Nhóm dùng trình quản lý mật khẩu khác | Nhóm |

## Thiết lập

`scripts/deploy/check-config.sh`:

```sh
#!/bin/sh
# Cách dùng:
#   sh scripts/deploy/check-config.sh <file-mẫu> <file-env>
#   <lệnh in tên các khoá có giá trị> | sh scripts/deploy/check-config.sh <file-mẫu>
# Khoá có dòng "# @optional" ngay phía trên được phép thiếu.
set -eu
EXAMPLE="$1"; ENVFILE="${2:-}"
[ -f "$EXAMPLE" ] || { echo "✖ Không có $EXAMPLE" >&2; exit 1; }

if [ -n "$ENVFILE" ]; then
  [ -f "$ENVFILE" ] || { echo "✖ Không có $ENVFILE" >&2; exit 1; }
  # Tên các khoá có giá trị khác rỗng; "" và '' tính là rỗng
  present=$(tr -d '\r' < "$ENVFILE" \
    | sed -nE 's/^(export )?([A-Za-z_][A-Za-z0-9_]*)=[[:space:]]*(.*)$/\2 \3/p' \
    | awk -v q="'" '$2 != "" && $2 != "\"\"" && $2 != q q {print $1}')
else
  present=$(cat)
fi

required=$(tr -d '\r' < "$EXAMPLE" | awk '
  /^#[[:space:]]*@optional/   { opt = 1; next }
  /^[A-Za-z_][A-Za-z0-9_]*=/  { split($0, a, "="); if (!opt) print a[1]; opt = 0; next }
                              { opt = 0 }')

missing=""
for key in $required; do
  printf '%s\n' "$present" | grep -qx "$key" || missing="$missing $key"
done
if [ -n "$missing" ]; then
  echo "✖ Thiếu hoặc rỗng:$missing" >&2
  echo "  Đặt giá trị ở nơi lưu cấu hình của môi trường rồi chạy lại." >&2
  exit 1
fi
echo "✔ Đủ $(printf '%s\n' $required | grep -c .) khoá bắt buộc."
```

Đã chạy thử (2026-12-03): báo đúng khoá rỗng, khoá `""` / `''`, file CRLF, đọc tên khoá từ stdin; bỏ qua khoá `@optional`; báo khi không có file.

Gọi theo nguồn (tuỳ chọn *Nguồn để kiểm cấu hình lúc deploy*):

- GitHub secrets + variables: bước *Kiểm cấu hình* trong [[Deploy - Quy trình triển khai#2. .github/workflows/deploy.yml]].
- File trên máy chủ: `sh scripts/deploy/check-config.sh .env.example /srv/app/shared/.env`.
- SSM (tham số không lưu được giá trị rỗng, nên có tên là có giá trị):

```sh
aws ssm get-parameters-by-path --path "/<app>/production/" --recursive \
  --query 'Parameters[].Name' --output text \
| tr '\t' '\n' | sed 's|.*/||' \
| sh scripts/deploy/check-config.sh .env.example
```

## Bẫy

- Đổi giá trị trong SSM nhưng Lambda đang chạy vẫn giữ giá trị cũ tới lần cold start sau. Muốn áp dụng ngay → cập nhật cấu hình hàm để Lambda dựng instance mới.
- Khoá nhiều dòng (khoá PEM) trong `.env` → mỗi thư viện đọc một kiểu. Lưu dạng base64, ứng dụng tự giải mã.

## Công cụ

- AWS CLI v2; `swaks` (`apt install swaks`, `brew install swaks`) để thử đăng nhập SMTP.
- Bitwarden Send hoặc 1Password để gửi bí mật.

## Nguồn

- [AWS — Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [AWS — Lambda environment variables](https://docs.aws.amazon.com/lambda/latest/dg/configuration-envvars.html)
- [AWS — Parameters and Secrets Lambda Extension](https://docs.aws.amazon.com/systems-manager/latest/userguide/ps-integration-lambda-extensions.html)
- [GitHub — Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)
