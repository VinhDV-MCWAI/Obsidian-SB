---
chu_de: git-ci
cap_nhat: 2026-12-04
---
# Git - CI

## Mô tả

**Tác dụng:** mỗi push / PR được kiểm trong **môi trường sạch từ đầu** (cài, migrate, build, chạy) bằng đúng các lệnh dự án đã định nghĩa; kết quả là điều kiện bắt buộc để merge. CI là **nguồn sự thật** của các lớp kiểm tra: [[Review nền tảng - Lớp tích hợp#Các lớp]].

**Dùng khi:** viết / sửa workflow GitHub Actions; thêm job kiểm tra; CI tốn nhiều phút chạy; thiết lập quyền, secrets, môi trường triển khai cho Actions. Workflow **triển khai** (deploy) thuộc phần deploy riêng của Playbook v2, viết sau.

## Quy ước

### Nội dung CI

| Job | Việc | Chạy khi |
|---|---|---|
| `pr-meta` | Title PR đúng định dạng commit; cặp nhánh nguồn → đích hợp lệ | Mở / sửa PR |
| `check` | Cài sạch theo lockfile → lint → type check → test → migrate từ DB trống + seed → build → chạy thử (smoke) | Mọi PR, push vào nhánh dài hạn, merge queue |
| `e2e` | Test đầu-cuối (Playwright): [[Test - Chạy test ở máy và CI#Job CI]] | Mọi PR, khi dự án có giao diện |
| `secrets` | Quét bí mật trong các commit của PR | Mọi PR |
| `ci-ok` | Job tổng: xanh khi mọi job trên xanh hoặc được bỏ qua hợp lệ | Luôn chạy |

- **Môi trường sạch**: runner mới mỗi lần; cài bằng lệnh theo lockfile (`npm ci`, `composer install`, `poetry install --sync`…); DB là service mới, migrate từ đầu. Không dựa vào cache để đúng, cache chỉ để nhanh.
- **Cùng lệnh với máy**: mỗi bước gọi script của dự án ([[Review nền tảng - Vòng đời kiểm tra#Không chạy trùng]]). Thêm script tổng `ci` chạy đúng các bước của job `check` để chạy ở máy trước khi push.
- **Một required check duy nhất là `ci-ok`** (+ `pr-title`): ruleset chỉ cần trỏ tên này, thêm / bớt job không phải sửa ruleset ([[Git - Bảo vệ nhánh và quyền#R1 — Bảo vệ nhánh dài hạn]]).
- **Đỡ tốn phút chạy**: huỷ lượt cũ khi có commit mới; PR Draft không chạy job nặng; đặt thời gian tối đa cho job; cache dependency; bỏ job nặng khi chỉ đổi tài liệu; chạy ở máy trước ([[#Chạy CI ở máy]]).
- Đặt `LEFTHOOK=0` trong CI để không cài hook: [[Git - Hook local#Tuỳ chọn áp dụng]].

### Bảo mật của Actions

- Token mặc định `GITHUB_TOKEN` **chỉ đọc**; job nào cần ghi thì cấp riêng trong `permissions:` của job đó.
- **Ghim action theo SHA** của commit (kèm chú thích phiên bản), không theo tag. Dependabot tự cập nhật SHA: [[Git - Cập nhật dependency tự động]].
- **Không dùng `pull_request_target`** để checkout và chạy code của PR: sự kiện này chạy với secrets và quyền ghi của repo gốc.
- Giá trị do người dùng điều khiển (`github.head_ref`, title, nội dung PR) **không chèn thẳng** vào `run:` bằng `${{ }}` → truyền qua `env:` rồi dùng `"$BIEN"` (tránh chèn lệnh).
- Secrets: chỉ để trong GitHub Secrets (repo hoặc environment); giá trị không bí mật để trong Variables. Không `echo` secret; giá trị suy ra từ secret thì che bằng `::add-mask::`.
- Truy cập cloud bằng **OIDC** (token ngắn hạn theo từng lượt chạy), không lưu access key dài hạn trong secrets.
- Job cần ghi và cần kích hoạt workflow khác (tạo tag, commit changelog) → dùng token của **GitHub App** (`actions/create-github-app-token`). Thứ do `GITHUB_TOKEN` tạo ra không kích hoạt workflow khác.

### Môi trường triển khai (Environments)

Settings → Environments, mỗi môi trường (`dev`, `stg`, `trial`, `production`) một mục:

| Cài đặt | `production` | Môi trường khác |
|---|---|---|
| Required reviewers | Team `release` ([[Git - Bảo vệ nhánh và quyền#Nhóm và vai trò]]) | Không |
| Prevent self-review | Bật | — |
| Deployment branches and tags | `main` và tag `v*` | Nhánh cùng tên |
| Environment secrets | Secrets của production, chỉ ở đây | Secrets của môi trường đó |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Sự kiện chạy CI | PR + push nhánh dài hạn + `merge_group` | Không dùng merge queue → bỏ `merge_group` | Repo |
| Bỏ job nặng khi PR là Draft | Có | — | Repo |
| Huỷ lượt chạy cũ (`concurrency`) | Có | — | Repo |
| Các bước của `check` | Lint, type, test, migrate + seed, build, smoke | Bỏ bước dự án không có | Repo |
| Service DB trong CI | Có, cùng loại và phiên bản với production | Dự án không có DB | Repo |
| Hệ điều hành runner | `ubuntu-latest` | Thư viện / app chạy trên nhiều hệ điều hành → thêm ma trận `windows-latest`, `macos-latest` | Repo |
| Thời gian tối đa mỗi job | 20 phút | — | Repo |
| Bỏ job nặng khi chỉ đổi tài liệu | Có | — | Repo |
| Kiểm title PR | Có, bằng commitlint ([[Git - Commit#Thiết lập]]) | — | Repo |
| Kiểm cặp nhánh nguồn → đích | Có | Mô hình một nhánh → bỏ | Repo |
| Quét bí mật trong CI | Có, gitleaks CLI | — ([[Git - Bảo mật và lộ bí mật]]) | Repo |
| Phân tích chất lượng (SonarQube Cloud) | Không | Nhóm dùng Sonar | Repo + dịch vụ ngoài |
| AI review bằng Action | Không | Theo [[Git - Review và duyệt#Tuỳ chọn áp dụng]]: *AI review*, *AI review tự động trên mọi PR* | Repo |
| Chạy CI ở máy | Script `ci` của dự án; `act` để thử workflow | — | Máy |
| Ghim action theo SHA | Có | — | Repo |
| Action được phép dùng | Của GitHub + nhà cung cấp đã xác minh + danh sách chọn | Repo cá nhân → cho phép tất cả | GitHub |
| Quyền mặc định của `GITHUB_TOKEN` | Chỉ đọc | — | GitHub |
| Cho Actions tạo / duyệt PR | Tắt | — | GitHub |
| Environments và người duyệt triển khai | Như [[#Môi trường triển khai (Environments)]] | Dự án không triển khai từ Actions | GitHub |
| Truy cập cloud | OIDC | Nhà cung cấp không hỗ trợ OIDC → secret, xoay vòng định kỳ | GitHub + cloud |
| Thời gian giữ log / artifact | 30 ngày | — | GitHub |

## Thiết lập

### 1. Cài đặt Actions của repo

Settings → Actions → General:

- Actions permissions: *Allow \<owner\>, and select non-\<owner\>, actions and reusable workflows* → bật *Allow actions created by GitHub* và *Allow actions by Marketplace verified creators*; thêm action khác vào danh sách khi cần (tuỳ chọn *Action được phép dùng*).
- Workflow permissions: **Read repository contents and packages permissions** (tuỳ chọn *Quyền mặc định của `GITHUB_TOKEN`*).
- [ ] Allow GitHub Actions to create and approve pull requests (tuỳ chọn *Cho Actions tạo / duyệt PR*).
- Artifact and log retention: 30 ngày (tuỳ chọn *Thời gian giữ log / artifact*).

### 2. .github/workflows/ci.yml

Ví dụ cho dự án Node + PostgreSQL; dự án khác thay lệnh cài / chạy, giữ cấu trúc. `<sha>` là SHA commit của phiên bản mới nhất của action, tra trên trang release của action đó.

```yaml
name: CI

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
  push:
    branches: [dev, stg, trial, main]
  merge_group:

permissions:
  contents: read

concurrency:
  group: ci-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

env:
  LEFTHOOK: 0

jobs:
  branch-pair:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - name: Kiểm nhánh nguồn → đích
        env:
          BASE: ${{ github.base_ref }}
          HEAD: ${{ github.head_ref }}
        run: |
          case "$BASE:$HEAD" in
            dev:stg|dev:trial) ok=0 ;;                       # ngược chiều
            dev:*) ok=1 ;;                                   # nhánh việc, hotfix đưa ngược, bot
            stg:dev|stg:main|stg:hotfix/*|stg:merge/*) ok=1 ;;
            trial:stg|trial:main|trial:hotfix/*|trial:merge/*) ok=1 ;;
            main:trial|main:hotfix/*|main:merge/*|main:dependabot/*) ok=1 ;;
            *) ok=0 ;;
          esac
          [ "$ok" = 1 ] || { echo "✖ Không được PR từ '$HEAD' vào '$BASE'"; exit 1; }

  check:
    if: github.event_name != 'pull_request' || github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    timeout-minutes: 20
    services:
      db:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-retries 10
    env:
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
    steps:
      - uses: actions/checkout@<sha>        # vX.Y.Z
      - uses: actions/setup-node@<sha>      # vX.Y.Z
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run db:migrate && npm run db:seed
      - run: npm run build
      - run: npm run smoke                   # khởi động app, gọi endpoint sức khoẻ

  secrets:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>        # vX.Y.Z
        with:
          fetch-depth: 0
      - name: gitleaks
        env:
          BASE: ${{ github.base_ref }}
        run: |
          docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:<phiên-bản> \
            git /repo --redact --no-banner --log-opts="origin/$BASE..HEAD"

  ci-ok:
    if: always()
    needs: [branch-pair, check, secrets]
    runs-on: ubuntu-latest
    steps:
      - name: Mọi job xanh hoặc được bỏ qua hợp lệ
        run: |
          if [ "${{ contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled') }}" = "true" ]; then
            echo "✖ Có job lỗi"; exit 1
          fi
```

- Ghi cặp nhánh hợp lệ trong `branch-pair` theo đúng [[Git - Nhánh#Chiều đi của thay đổi]] của dự án; `merge/*` là nhánh tạm giải xung đột ([[Git - Merge và xung đột#Xung đột giữa nhánh dài hạn]]); `main:dependabot/*` cho bản vá bảo mật ([[Git - Cập nhật dependency tự động]]).
- Cấu hình gitleaks dùng chung với hook: [[Git - Bảo mật và lộ bí mật#Thiết lập]].

### 3. .github/workflows/pr-title.yml

Tách riêng vì phải chạy cả khi **sửa** title (`edited`), mà sửa title không nên chạy lại toàn bộ CI.

```yaml
name: PR title
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]
permissions:
  contents: read
jobs:
  pr-title:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>        # vX.Y.Z
      - uses: actions/setup-node@<sha>      # vX.Y.Z
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - name: Title theo định dạng commit
        env:
          TITLE: ${{ github.event.pull_request.title }}
        run: printf '%s\n' "$TITLE" | npx commitlint
```

### 4. Bỏ job nặng khi chỉ đổi tài liệu

Theo tuỳ chọn *Bỏ job nặng khi chỉ đổi tài liệu*.

Không dùng `paths-ignore` ở cấp workflow: workflow không chạy → `ci-ok` không có → PR treo ở "Expected — Waiting for status". Lọc ở **cấp job** để `ci-ok` vẫn chạy:

```yaml
  changes:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: read
    outputs:
      code: ${{ steps.filter.outputs.code }}
    steps:
      - uses: dorny/paths-filter@<sha>      # vX.Y.Z
        id: filter
        with:
          filters: |
            code:
              - '!**/*.md'
```

Rồi thêm `changes` vào `needs` của `check` và điều kiện `needs.changes.outputs.code == 'true'`.

### 5. Required check

Sau lần chạy đầu tiên: ruleset R1 → Require status checks → thêm `ci-ok` và `pr-title`.

## Cách dùng

### Chạy CI ở máy

| Cách | Khi | Lệnh |
|---|---|---|
| Script `ci` của dự án | **Trước mỗi lần push** việc lớn | `npm run ci` (chạy đúng các bước của job `check`) |
| `act` | Sửa file workflow, muốn thử trước khi push | `act pull_request -j check` |

`act` chạy workflow trong Docker trên máy:

```bash
# cài: macOS / Linux: brew install act · Windows: scoop install act   (cần Docker)
act -l                                   # liệt kê job
act pull_request -j check \
  -P ubuntu-latest=catthehacker/ubuntu:act-latest \
  --secret-file .secrets                 # .secrets không commit
```

`act` **không giống hệt** GitHub (OIDC, token GitHub App, một số action, cache khác) → dùng để bắt lỗi cấu hình sớm; CI trên GitHub vẫn là kết quả quyết định.

### Theo dõi

```bash
gh pr checks --watch            # trạng thái check của PR hiện tại
gh run list --limit 10
gh run view <id> --log-failed   # chỉ log của bước lỗi
gh run rerun <id> --failed      # chạy lại job lỗi
```

## Checklist

- [ ] `permissions: contents: read` ở cấp workflow; job cần ghi khai báo riêng.
- [ ] Action ghim theo SHA, có chú thích phiên bản.
- [ ] Không có `pull_request_target` chạy code của PR.
- [ ] Không chèn `${{ github.head_ref }}`, title, nội dung PR thẳng vào `run:`.
- [ ] `check` cài theo lockfile, migrate từ DB trống, build, smoke.
- [ ] `concurrency` huỷ lượt cũ; `timeout-minutes` có giá trị.
- [ ] `ci-ok` và `pr-title` là required check trong ruleset.
- [ ] Mở PR thử: sai title → đỏ; sai cặp nhánh → đỏ; Draft → không chạy `check`.
- [ ] Environments `production` có người duyệt và giới hạn nhánh / tag.

## Bẫy

- Required check đặt tên job bị lọc theo đường dẫn → job không chạy → PR treo mãi. Dùng job tổng `ci-ok`.
- CI chỉ chạy trên môi trường có cache cũ → lỗi chỉ lộ khi dựng lại từ đầu ở production.
- Lệnh trong CI khác lệnh ở máy → "máy chạy được, CI lỗi" hoặc ngược lại. Mọi bước gọi script của dự án.
- Lỗi chỉ trên CI do khác hệ điều hành (hoa thường tên file, CRLF, bit thực thi): [[Git common - Hệ điều hành#CI runner]].
- Tag / commit do `GITHUB_TOKEN` tạo không kích hoạt workflow phát hành → dùng token GitHub App.
- `gitleaks/gitleaks-action` chính thức cần license cho repo của Organization → chạy thẳng gitleaks CLI / image như mẫu.
- Action theo tag (`@v4`) bị chủ action đổi nội dung tag → chạy code khác mà không biết.

## Công cụ

- **GitHub Actions**; **act** (chạy ở máy); GitHub CLI `gh run`, `gh pr checks`.
- **gitleaks** (image `ghcr.io/gitleaks/gitleaks`).
- **dorny/paths-filter** (lọc theo đường dẫn ở cấp job).
- **actions/create-github-app-token** (token GitHub App).
- **pinact** / **ratchet**: chuyển action từ tag sang SHA hàng loạt.
- SonarQube Cloud (`SonarSource/sonarqube-scan-action`), tuỳ chọn.

## Nguồn

- [GitHub — Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub — Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions)
- [GitHub — Managing environments for deployment](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)
- [GitHub — About security hardening with OpenID Connect](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect)
- [GitHub — Managing a merge queue (`merge_group`)](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- [nektos/act](https://nektosact.com/)
- [gitleaks-action — README (license)](https://raw.githubusercontent.com/gitleaks/gitleaks-action/v2.3.9/README.md)
