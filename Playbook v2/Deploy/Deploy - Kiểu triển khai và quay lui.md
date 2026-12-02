---
chu_de: deploy-kieu-trien-khai
cap_nhat: 2026-12-03
---
# Deploy - Kiểu triển khai và quay lui

## Mô tả

**Tác dụng:** chọn cách đổi bản đang chạy sang bản mới sao cho quay lui nhanh. Biết cách quay lui theo từng loại thay đổi trước khi deploy.

**Dùng khi:** thiết lập bước *Đẩy bản* và *Quay lui* của [[Deploy - Quy trình triển khai#Các bước]]; chọn hạ tầng; deploy lỗi cần quay lui; thay đổi rủi ro cần cờ tính năng.

## Quy ước

### Chọn kiểu triển khai

| Hạ tầng | Kiểu | Quay lui |
|---|---|---|
| Một máy chủ, không container | Mỗi bản một thư mục `releases/<tag>`, symlink `current` trỏ bản đang chạy ([[#Thư mục release và symlink]]) | Trỏ `current` về bản trước |
| Container trên một máy | Compose kéo image theo SHA ([[#Container trên một máy]]) | Chạy lại image SHA trước |
| ECS / Kubernetes | Rolling: thay dần từng instance, có sẵn trong nền tảng | ECS bật *deployment circuit breaker* tự quay lui; Kubernetes `kubectl rollout undo deployment/<app>` |
| Lambda | Version + alias ([[#Lambda version và alias]]) | Trỏ alias về version trước |

Khi cần giảm rủi ro hơn:

- **Blue-green**: dựng đủ bản mới song song bản cũ, kiểm xong mới chuyển toàn bộ lưu lượng ở load balancer. Quay lui là chuyển lại. Tốn gấp đôi tài nguyên trong lúc chuyển.
- **Canary**: chuyển một phần lưu lượng (10%) sang bản mới, theo dõi rồi tăng dần. Lambda làm bằng trọng số của alias; ECS dùng CodeDeploy.
- Cả hai đều dùng chung DB, nên migration vẫn phải chạy được với cả hai bản ([[Review - Dữ liệu và migration#Quy ước]]).

### Quay lui theo loại thay đổi

| Thay đổi | Cách quay lui |
|---|---|
| Chỉ code | Trỏ về bản trước theo kiểu triển khai; hoặc deploy lại tag trước với `rollback=true` ([[Deploy - Quy trình triển khai#Deploy qua CI]]) |
| Migration thêm (cột, bảng) | Chỉ quay code. Code cũ vẫn chạy với cấu trúc mới |
| Migration xoá / đổi | Không quay được dễ dàng → phải làm hai bước qua nhiều lần deploy ([[Review - Dữ liệu và migration#Quy ước]]) |
| Tính năng sau cờ | Tắt cờ, không cần deploy |
| Cấu hình | Đặt lại giá trị cũ. SSM giữ lịch sử: `aws ssm get-parameter-history --name <tên>` |
| Dữ liệu đã hỏng | Khôi phục từ bản sao lưu của bước 5 |

- Không chạy migration *down* trên production để quay lui: xoá cột mới là mất dữ liệu đã ghi vào đó. Ngoại lệ: migration vừa lỗi giữa chừng, chưa có dữ liệu mới.
- Ghi cách quay lui vào Release trước khi deploy ([[Git - Tag, phiên bản và release#Ghi chú phát hành]]).

### Cờ tính năng

- Thay đổi rủi ro (luồng thanh toán, thay thuật toán, giao diện lớn) để sau cờ: deploy khi cờ tắt, bật dần, lỗi thì tắt.
- Mỗi cờ có người chịu trách nhiệm và ngày gỡ. Bật 100% ổn định → gỡ cờ và code của nhánh cũ.
- Code đọc cờ qua một chỗ chung, không rải `if` đọc thẳng cấu hình.

### Thử quay lui

- Khi thiết lập và mỗi khi đổi script deploy: thử quay lui trên `stg`.
- Mỗi quý: khôi phục bản sao lưu vào một DB riêng, ghi lại thời gian khôi phục.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Kiểu triển khai | Theo hạ tầng, bảng [[#Chọn kiểu triển khai]] | Không được phép gián đoạn, có ngân sách → blue-green / canary | Hạ tầng |
| 2 | Số bản cũ giữ lại | 5 | Ổ đĩa nhỏ → 3 (tối thiểu 2) | Máy chủ |
| 3 | Canary | Không | Lưu lượng lớn, lỗi ảnh hưởng nhiều người → 10% trong 10 phút rồi 100% | Hạ tầng |
| 4 | Cờ tính năng | Cờ trong cấu hình của ứng dụng | Cần bật theo % người dùng / nhóm người dùng → Unleash, GrowthBook, AWS AppConfig | Repo |
| 5 | Diễn tập khôi phục sao lưu | Mỗi quý | Dữ liệu quan trọng → mỗi tháng | Môi trường |

## Thiết lập

### Thư mục release và symlink

```
/srv/app/
├── releases/v1.3.2/  releases/v1.4.0/
├── shared/.env                      ← cấu hình, file người dùng tải lên…
├── current -> releases/v1.4.0
└── PREVIOUS                         ← đường dẫn bản trước
```

`scripts/deploy/release.sh` (chạy trên máy chủ; CI gọi qua SSH):

```sh
#!/bin/sh
# Cách dùng: sh release.sh <tag> [file-build=/srv/app/builds/<tag>.tar.gz]
set -eu
TAG="$1"
APP_DIR="${APP_DIR:-/srv/app}"; KEEP="${KEEP:-5}"
BUILD="${2:-$APP_DIR/builds/$TAG.tar.gz}"
DEST="$APP_DIR/releases/$TAG"

rm -rf "$DEST.tmp"; mkdir -p "$DEST.tmp"
tar -xzf "$BUILD" -C "$DEST.tmp"
ln -s "$APP_DIR/shared/.env" "$DEST.tmp/.env"
rm -rf "$DEST"; mv "$DEST.tmp" "$DEST"

[ -L "$APP_DIR/current" ] && readlink "$APP_DIR/current" > "$APP_DIR/PREVIOUS"
ln -sfn "$DEST" "$APP_DIR/current.new"
mv -T "$APP_DIR/current.new" "$APP_DIR/current"     # đổi bản trong một bước
${RELOAD:-sudo systemctl reload app}               # lệnh tải lại của dự án

# Giữ KEEP bản mới nhất, không xoá bản đang chạy và bản trước
cd "$APP_DIR/releases"
for d in $(ls -1t | tail -n +"$((KEEP + 1))"); do
  case "$APP_DIR/releases/$d" in "$(readlink "$APP_DIR/current")"|"$(cat "$APP_DIR/PREVIOUS" 2>/dev/null)") continue ;; esac
  rm -rf "$d"
done
```

`scripts/deploy/rollback.sh`:

```sh
#!/bin/sh
set -eu
APP_DIR="${APP_DIR:-/srv/app}"
PREV=$(cat "$APP_DIR/PREVIOUS" 2>/dev/null || true)
[ -n "$PREV" ] && [ -d "$PREV" ] || { echo "✖ Không có bản trước để quay lui" >&2; exit 1; }
CUR=$(readlink "$APP_DIR/current")
ln -sfn "$PREV" "$APP_DIR/current.new"
mv -T "$APP_DIR/current.new" "$APP_DIR/current"
echo "$CUR" > "$APP_DIR/PREVIOUS"
${RELOAD:-sudo systemctl reload app}
echo "✔ Đã quay lui về $PREV"
```

Đã chạy thử (2026-12-03), 4 bản liên tiếp với `KEEP=2`: chỉ giữ 2 bản, không xoá bản đang chạy và bản trước, `.env` trỏ đúng `shared/`. Quay lui 2 lần thì về lại bản mới; không có bản trước thì dừng và báo.

### Container trên một máy

`compose.yaml` dùng `image: ghcr.io/<org>/<app>:${IMAGE_SHA}`.

```sh
# release.sh <sha>
cat .deploy-sha 2>/dev/null > .deploy-sha.prev || true
echo "$1" > .deploy-sha
IMAGE_SHA="$1" docker compose pull app && IMAGE_SHA="$1" docker compose up -d --no-deps app

# rollback.sh
IMAGE_SHA=$(cat .deploy-sha.prev) docker compose up -d --no-deps app && cp .deploy-sha.prev .deploy-sha
```

### Lambda version và alias

Nơi gọi hàm (API Gateway, lịch chạy, hàng đợi) trỏ tới alias `live` (`<hàm>:live`).

```sh
F=app
aws lambda update-function-code --function-name $F --image-uri "$IMAGE"
aws lambda wait function-updated --function-name $F
VER=$(aws lambda publish-version --function-name $F --description "$TAG" --query Version --output text)
PREV=$(aws lambda get-alias --function-name $F --name live --query FunctionVersion --output text)
echo "$PREV" > .lambda-prev

# Chuyển hết
aws lambda update-alias --function-name $F --name live --function-version "$VER"
# Hoặc canary 10%: giữ bản cũ, đẩy 10% sang bản mới
aws lambda update-alias --function-name $F --name live --function-version "$PREV" \
  --routing-config "{\"AdditionalVersionWeights\":{\"$VER\":0.1}}"

# Quay lui
aws lambda update-alias --function-name $F --name live --function-version "$(cat .lambda-prev)" \
  --routing-config '{"AdditionalVersionWeights":{}}'
```

- Mỗi version đóng băng code và biến môi trường. Đổi biến môi trường → `update-function-configuration` rồi publish version mới.
- Giá trị trong SSM không bị đóng băng: đổi là mọi version thấy ở lần cold start sau ([[Deploy - Cấu hình và bí mật#Lambda]]).

## Bẫy

- Tải lại web nhưng worker, lịch chạy vẫn chạy code cũ → khởi động lại cả chúng trong `RELOAD`.
- Ứng dụng giữ đường dẫn thật của bản cũ sau khi đổi symlink (PHP OPcache, realpath cache) → phải reload tiến trình, không chỉ đổi symlink.
- Job trong hàng đợi do bản mới tạo, bản cũ không đọc được sau khi quay lui → dữ liệu job phải đọc được ở cả hai bản.
- Nơi gọi Lambda trỏ `$LATEST` thay vì alias → bỏ qua version, quay lui không có tác dụng.
- Cờ tính năng không bao giờ gỡ → code có nhiều nhánh chết, không ai dám xoá.

## Công cụ

- Unleash, GrowthBook (tự host được), AWS AppConfig: cờ tính năng.
- AWS CodeDeploy: blue-green / canary cho ECS, Lambda.

## Nguồn

- [AWS — Lambda aliases](https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html)
- [AWS — ECS deployment circuit breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html)
- [Kubernetes — Rolling back a Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)
- [Martin Fowler — Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
