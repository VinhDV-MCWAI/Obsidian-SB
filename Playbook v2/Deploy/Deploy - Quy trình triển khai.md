---
chu_de: deploy-quy-trinh
cap_nhat: 2026-12-03
---
# Deploy - Quy trình triển khai

## Mô tả

**Tác dụng:** đưa một bản đã qua CI lên một môi trường theo các bước cố định. Mỗi lần chỉ một người deploy, bước nào lỗi cũng biết phải dừng hay quay lui.

**Dùng khi:** thiết lập deploy cho dự án; mỗi lần deploy; deploy bị lỗi giữa chừng.

## Quy ước

### Nguyên tắc

- **Deploy qua CI**: workflow `deploy.yml` chạy theo GitHub Environment ([[Git - CI#Môi trường triển khai (Environments)]]). Deploy tay chỉ khi CI không dùng được, và vẫn đi đủ các bước ([[#Deploy tay]]).
- **Build một lần.** CI build image / gói gắn SHA của commit. Mọi môi trường dùng đúng bản đó, không build lại.
- Cài package, lint, test, build, quét bảo mật là việc của CI ([[Git - CI#Nội dung CI]]). Lúc deploy chỉ kiểm CI của commit đó đã xanh, không chạy lại.
- Mỗi lần deploy một tag phiên bản. Không gộp nhiều thay đổi lớn vào một tag: lỗi thì không biết do cái nào. Bản đang chạy do GitHub Deployments ghi lại ([[Git - Tag, phiên bản và release#Bản đang chạy trên production]]).

### Các bước

| # | Bước | Lỗi thì |
|---|---|---|
| 1 | Giữ khoá của môi trường ([[#Khoá deploy]]) | Chờ (CI) / dừng (tay) |
| 2 | Kiểm git ([[Git - Tag, phiên bản và release#Kiểm git trước triển khai]]) và CI của commit xanh | Dừng |
| 3 | Không lùi phiên bản: tag cũ hơn bản đang chạy chỉ được deploy khi chủ động quay lui | Dừng |
| 4 | Kiểm cấu hình đủ và còn dùng được ([[Deploy - Cấu hình và bí mật]]) | Dừng |
| 5 | Sao lưu dữ liệu, khi lần này có migration / đổi dữ liệu | Dừng |
| 6 | Migrate, rồi seed dữ liệu danh mục (chạy lại an toàn). Migration phải chạy được với code đang chạy ([[Review - Dữ liệu và migration#Quy ước]]) | Dừng, xem có cần khôi phục bản sao lưu không |
| 7 | Đẩy bản theo kiểu triển khai của dự án | Quay lui |
| 8 | Smoke test: endpoint sức khoẻ trả đúng tag vừa deploy; luồng chính tối thiểu | Quay lui |
| 9 | Xoá cache bị ảnh hưởng: HTML trên CDN; cache dữ liệu đổi cấu trúc (đổi tiền tố khoá theo phiên bản) | Chỉ báo |
| 10 | Báo kết quả lên kênh của nhóm (tag, môi trường, đạt / lỗi) | Chỉ báo |
| 11 | Theo dõi 30 phút: tỉ lệ lỗi, thời gian phản hồi, hàng đợi, log lỗi mới | Lỗi nặng → quay lui trước, điều tra sau |

Đi lên theo thứ tự `stg` → `production` với cùng một tag. Hotfix cũng đi đủ các bước ([[Git - Tag, phiên bản và release#Sửa gấp production (hotfix)]]).

### Khoá deploy

- **CI**: đặt `concurrency` theo môi trường, `cancel-in-progress: false`.
  - Mỗi lúc chỉ một lượt chạy và một lượt chờ. Lượt mới vào thì lượt chờ cũ bị huỷ, nên bản mới nhất thắng.
  - Lượt đang chạy không bị huỷ, vì huỷ giữa lúc migrate sẽ để dữ liệu dở dang.
- **Tay**: `flock` trên máy chủ. Có người đang giữ khoá thì dừng và báo người đó là ai.
- Khoá tự nhả khi lượt chạy kết thúc, kể cả khi lỗi hoặc tiến trình chết.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Cách kích hoạt | Push tag `v*` → tự deploy `stg`; `production` chạy tay, cần team `release` duyệt | Chỉ có một môi trường → tag deploy thẳng, vẫn cần duyệt | Repo, GitHub |
| 2 | Deploy tay | Chỉ khi CI không dùng được | Không có CI → đây là cách chính | Máy chủ |
| 3 | Bản build | Image container trên GHCR, gắn SHA | Không dùng container → file nén build gắn SHA (S3, GitHub Release asset) | Repo, registry |
| 4 | Sao lưu trước deploy | Khi có migration / đổi dữ liệu | Dữ liệu nhỏ, sao lưu nhanh → mọi lần | Môi trường |
| 5 | Smoke test | Endpoint sức khoẻ trả `version` | Dự án có test đầu cuối nhẹ → chạy thêm luồng chính | Repo |
| 6 | Thời gian theo dõi | 30 phút | Thay đổi lớn → lâu hơn | Người deploy |
| 7 | Kênh báo kết quả | Slack webhook | Nhóm dùng kênh khác | Repo |

## Thiết lập

### 1. Build một lần trong CI

Thêm vào job build của CI trên `main` ([[Git - CI#2. .github/workflows/ci.yml]]); job cần `permissions: packages: write`:

```yaml
      - uses: docker/login-action@<sha> # v3
        with: { registry: ghcr.io, username: '${{ github.actor }}', password: '${{ secrets.GITHUB_TOKEN }}' }
      - run: echo "IMAGE=ghcr.io/${GITHUB_REPOSITORY,,}:${GITHUB_SHA}" >> "$GITHUB_ENV"
      - uses: docker/build-push-action@<sha> # v6
        with: { push: true, tags: '${{ env.IMAGE }}' }
```

### 2. .github/workflows/deploy.yml

Các script `scripts/deploy/{backup,migrate,release,purge-cache,rollback}.sh` tuỳ hạ tầng của dự án. Script kiểm cấu hình ở [[Deploy - Cấu hình và bí mật#Thiết lập]].

```yaml
name: deploy

on:
  push:
    tags: ['v*']
  workflow_dispatch:
    inputs:
      tag:         { description: 'Tag cần deploy', required: true }
      environment: { type: choice, options: [stg, production], required: true }
      rollback:    { type: boolean, default: false, description: 'Cho deploy bản cũ hơn bản đang chạy' }

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    environment:
      name: ${{ inputs.environment || 'stg' }}
      url: ${{ vars.APP_URL }}
    concurrency:
      group: deploy-${{ inputs.environment || 'stg' }}
      cancel-in-progress: false
    permissions:
      contents: read
      checks: read
      deployments: read
      id-token: write            # OIDC lên cloud
    env:
      TAG: ${{ inputs.tag || github.ref_name }}
      ENV_NAME: ${{ inputs.environment || 'stg' }}
      ROLLBACK: ${{ inputs.rollback || false }}
      APP_URL: ${{ vars.APP_URL }}
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@<sha> # v4
        with: { ref: '${{ env.TAG }}', fetch-depth: 0 }

      - name: Kiểm git
        run: sh scripts/preflight-git.sh "$TAG"

      - name: CI của commit đã xanh
        run: |
          r=$(gh api "repos/$GITHUB_REPOSITORY/commits/$(git rev-parse HEAD)/check-runs" \
              --jq '.check_runs[] | select(.name=="ci-ok") | .conclusion')
          [ "$r" = "success" ] || { echo "✖ ci-ok: ${r:-chưa có}"; exit 1; }

      - name: Không lùi phiên bản
        run: |
          cur=$(gh api "repos/$GITHUB_REPOSITORY/deployments?environment=$ENV_NAME&per_page=20" \
                --jq "[.[] | select(.ref != \"$TAG\")][0].ref // \"\"")
          sh scripts/deploy/check-version.sh "$TAG" "$cur" "$ROLLBACK"

      - name: Kiểm cấu hình
        env:
          SECRETS_JSON: ${{ toJSON(secrets) }}
          VARS_JSON: ${{ toJSON(vars) }}
        run: |
          jq -rn --argjson s "$SECRETS_JSON" --argjson v "$VARS_JSON" \
            '[$s, $v][] | to_entries[] | select(.value != "") | .key' \
          | sh scripts/deploy/check-config.sh .env.example

      - run: sh scripts/deploy/backup.sh
      - run: sh scripts/deploy/migrate.sh

      - id: release
        run: sh scripts/deploy/release.sh "$TAG"

      - name: Smoke test
        run: sh scripts/deploy/smoke.sh "$TAG"

      - name: Xoá cache
        continue-on-error: true
        run: sh scripts/deploy/purge-cache.sh

      - name: Quay lui
        if: failure() && steps.release.outcome != 'skipped'
        run: sh scripts/deploy/rollback.sh

      - name: Báo kết quả
        if: always()
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
          STATUS: ${{ job.status }}
        run: |
          curl -fsS -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"Deploy $TAG lên $ENV_NAME: $STATUS\"}" "$SLACK_WEBHOOK_URL"
```

`scripts/deploy/check-version.sh`:

```sh
#!/bin/sh
# Cách dùng: sh scripts/deploy/check-version.sh <tag-sắp-deploy> <tag-đang-chạy> [rollback=false]
set -eu
NEW="$1"; CUR="${2:-}"; ROLLBACK="${3:-false}"
[ -z "$CUR" ] && { echo "✔ Môi trường chưa có bản nào."; exit 0; }
[ "$NEW" = "$CUR" ] && { echo "⚠ $NEW đang chạy rồi, deploy lại cùng bản."; exit 0; }
LOWER=$(printf '%s\n%s\n' "$NEW" "$CUR" | sort -V | head -n1)
if [ "$LOWER" = "$NEW" ] && [ "$ROLLBACK" != "true" ]; then
  echo "✖ $NEW cũ hơn bản đang chạy $CUR. Quay lui thì chạy lại với rollback=true." >&2
  exit 1
fi
echo "✔ $CUR → $NEW"
```

Đã chạy thử (2026-12-03): chặn bản cũ hơn khi không có `rollback`; cho qua khi có `rollback=true`, bản mới hơn (kể cả `v1.9.3` → `v1.10.0`), môi trường trống, cùng bản.

### 3. Smoke test

Ứng dụng có `GET /health` trả `{"version": "<tag>"}` và chỉ trả 200 khi đã nối được DB, cache, hàng đợi. Tag đưa vào lúc build (biến môi trường / file trong image).

`scripts/deploy/smoke.sh`:

```sh
#!/bin/sh
# Cách dùng: APP_URL=https://… sh scripts/deploy/smoke.sh <tag>
set -eu
TAG="$1"
body=$(curl -fsS --retry 10 --retry-delay 6 --retry-all-errors "$APP_URL/health") \
  || { echo "✖ $APP_URL/health không trả 200" >&2; exit 1; }
printf '%s' "$body" | jq -e --arg t "$TAG" '.version == $t' >/dev/null \
  || { echo "✖ Bản đang chạy không phải $TAG: $body" >&2; exit 1; }
echo "✔ $APP_URL chạy $TAG"
# Thêm lệnh kiểm luồng chính của dự án ở đây (tuỳ chọn #5)
```

## Cách dùng

### Deploy qua CI

```bash
git push origin v1.4.0                       # tự deploy stg
gh workflow run deploy.yml -f tag=v1.4.0 -f environment=production
gh run watch                                  # theo dõi; production chờ team release duyệt
```

Quay lui: `gh workflow run deploy.yml -f tag=v1.3.2 -f environment=production -f rollback=true`.

### Deploy tay

Chạy trên máy chủ, trong thư mục code đã checkout đúng tag:

```sh
#!/bin/sh
# scripts/deploy/manual.sh <tag> [rollback=false]
set -eu
TAG="$1"; ROLLBACK="${2:-false}"
APP_DIR=/srv/app                               # thư mục của dự án trên máy chủ
exec 9>>"$APP_DIR/deploy.lock"
flock -n 9 || { echo "✖ Đang có người deploy: $(cat "$APP_DIR/deploy.lock.info" 2>/dev/null)" >&2; exit 1; }
echo "$(id -un) $TAG $(date '+%F %T')" > "$APP_DIR/deploy.lock.info"
trap 'rm -f "$APP_DIR/deploy.lock.info"' EXIT

sh scripts/preflight-git.sh "$TAG"
sh scripts/deploy/check-version.sh "$TAG" "$(cat "$APP_DIR/CURRENT" 2>/dev/null || true)" "$ROLLBACK"
sh scripts/deploy/check-config.sh .env.example "$APP_DIR/shared/.env"
sh scripts/deploy/backup.sh
sh scripts/deploy/migrate.sh
if ! { sh scripts/deploy/release.sh "$TAG" && sh scripts/deploy/smoke.sh "$TAG"; }; then
  sh scripts/deploy/rollback.sh; exit 1
fi
echo "$TAG" > "$APP_DIR/CURRENT"
sh scripts/deploy/purge-cache.sh || echo "⚠ Xoá cache lỗi, xoá tay."
```

Kiểm CI xanh bằng tay trước khi chạy: [[Git - Tag, phiên bản và release#Kiểm git trước triển khai]].

## Checklist

Sau mỗi lần deploy:

- [ ] Kênh nhóm có báo kết quả kèm tag và môi trường.
- [ ] Release của tag ghi việc đã làm khi deploy (migration, cấu hình, cache).
- [ ] Lỗi gặp khi deploy đã ghi lại để sửa script / tài liệu.

## Bẫy

- Chạy migrate trong lệnh khởi động container → nhiều instance cùng migrate một lúc.
- Smoke test đi qua CDN → nhận trang cũ trong cache, báo đạt sai. Kiểm `version` hoặc gọi thẳng máy chủ.
- Endpoint sức khoẻ chỉ kiểm tiến trình còn sống → báo đạt khi chưa nối được DB.
- Bấm *Re-run* một lượt deploy cũ trên GitHub → deploy lại bản cũ. Bước "Không lùi phiên bản" chặn việc này.
- Tên repo có chữ hoa → tên image không hợp lệ. Đổi sang chữ thường như ở bước build mẫu.

## Công cụ

- GitHub Actions, GitHub CLI `gh`, `jq`, `curl` ≥ 7.71 (`--retry-all-errors`).
- `flock` (gói `util-linux`, có sẵn trên Ubuntu) cho deploy tay.

## Nguồn

- [GitHub — Control the concurrency of workflows and jobs](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
- [GitHub — Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
- [GitHub — REST API endpoints for deployments](https://docs.github.com/en/rest/deployments/deployments)
