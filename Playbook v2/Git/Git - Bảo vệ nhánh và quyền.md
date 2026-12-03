---
chu_de: git-bao-ve-nhanh
cap_nhat: 2026-12-02
---
# Git - Bảo vệ nhánh và quyền

## Mô tả

**Tác dụng:** quy định rõ **ai, bằng tài khoản nào, được làm gì, trên nhánh / tag nào**, rồi cài luật trên GitHub để chỉ đúng những việc đó được phép. Đây là lớp **không bỏ qua được**: [[Review nền tảng - Lớp tích hợp#Các lớp]].

**Dùng khi:** repo mới (sau [[Git - Khởi tạo repo]]); thêm nhánh dài hạn; thêm / bớt người; đổi luật.

## Quy ước

Nguyên tắc: **cấm mặc định, chỉ mở đúng việc cần.** Mọi nhánh dài hạn và tag phát hành bị khoá; bảng dưới là những việc duy nhất được mở.

### Tài khoản

| Loại | Dùng cho | Ghi chú |
|---|---|---|
| Organization | Repo của nhóm / công ty | Repo private cần gói **Team** trở lên mới có luật (ruleset) |
| Tài khoản cá nhân | Repo cá nhân | Repo private cần gói **Pro** mới có luật |
| Tài khoản người | Mỗi người một tài khoản (hoặc nhiều, nếu công ty cấp theo quyền) | Cấu hình trên máy: [[Git - Cấu hình máy cá nhân#Danh tính và tài khoản]] |
| GitHub App (bot) | CI cần ghi: tạo tag, release, bình luận PR | Không dùng token của một người cho bot: [[Git - CI]] |
| Deploy key | Máy chủ kéo code | Chỉ đọc, một repo: [[Git common - Hệ điều hành#Máy chủ]] |

### Nhóm và vai trò

Cấp quyền theo **team**, không cấp lẻ từng người.

| Team | Vai trò repo | Được làm |
|---|---|---|
| `devs` | Write | Tạo nhánh việc đúng mẫu tên, push nhánh của mình, mở PR, review, merge PR vào `dev` khi đủ điều kiện |
| `leads` | Maintain | Như `devs` + duyệt và merge vào `stg` / `trial`; quản lý label, milestone |
| `release` | Write | Merge vào `main`; tạo tag `v*`; duyệt triển khai production |
| `admins` | Admin (1–2 người) | Cài đặt repo, ruleset, secrets, quyền thành viên |
| Bot CI (GitHub App) | Quyền tối thiểu cần | Tạo tag / release, bình luận PR |
| Dependabot | — | Tạo nhánh `dependabot/**`, mở PR: [[Git - Cập nhật dependency tự động]] |

Nhóm nhỏ gộp team được (ví dụ `leads` kiêm `release`). Người ngoài (outside collaborator): quyền thấp nhất đủ dùng, gỡ khi xong việc. Organization bắt buộc 2FA.

### Ai được làm gì trên nhánh nào

Tên và vai trò các nhánh: [[Git - Nhánh#Nhánh dài hạn]].

| Nhánh / tag | Thay đổi vào bằng | Người duyệt tối thiểu | Ai được merge / tạo | Ruleset |
|---|---|---|---|---|
| Nhánh việc | Chủ nhánh push | — | Chủ nhánh (tên phải đúng mẫu) | R4 |
| `dev` | PR từ nhánh việc, `main` (đưa ngược hotfix), `dependabot/*` | 1 người khác (+ CODEOWNERS) | `devs` | R1 |
| `stg`, `trial` | PR từ nhánh dài hạn liền trước, `hotfix/*`, `main` (đưa ngược), `merge/*` (nhánh tạm giải xung đột) | 1 người trong `leads` | `leads`, `release` | R1 + R3 |
| `main` | PR từ `trial` / `stg`, `hotfix/*`, `dependabot/*` (vá bảo mật), `merge/*` | 2 (có 1 người trong `leads`) | `release` | R1 + R2 |
| Tag `v*` | Tạo khi phát hành | — | `release`, bot CI | R5 + R6 |

**Không ai** được: push thẳng, force push, xoá nhánh dài hạn; sửa / xoá tag `v*`. Ngoại lệ duy nhất là bypass ghi trong bảng [[#Thiết lập]].

Cột "Thay đổi vào bằng" phải khớp job `branch-pair` trong CI ([[Git - CI#2. .github/workflows/ci.yml]]); đổi một bên thì đổi cả bên kia.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Cột "Ở đâu": GitHub = cần quyền admin repo / organization.

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Chủ sở hữu repo | Organization | Dự án cá nhân → tài khoản cá nhân | GitHub |
| Gói GitHub đủ cho ruleset (repo private) | Team / Pro | Không có → chỉ có hook chặn ở máy ([[Git - Hook local]]), ghi rõ là **không có bảo vệ trên server** | GitHub |
| Danh sách nhánh dài hạn được bảo vệ | Theo mô hình nhánh đã chọn ở [[Git - Nhánh#Tuỳ chọn áp dụng]] | — | GitHub |
| Các team và vai trò | 4 team như bảng | Nhóm nhỏ → gộp team | GitHub |
| Số người duyệt `dev` / `stg`·`trial` / `main` | 1 / 1 / 2 | Nhóm 2 người → 1 / 1 / 1; repo một người → 0 (vẫn bắt PR + CI) | GitHub |
| Bắt buộc CODEOWNERS duyệt | Bật khi repo có `CODEOWNERS` | Chưa có file → tắt | GitHub |
| Huỷ duyệt cũ khi có commit mới | Bật | — | GitHub |
| Người push cuối không tự duyệt | Bật | Repo một người → tắt | GitHub |
| Phải giải quyết hết hội thoại review | Bật | — | GitHub |
| Kiểu merge cho phép | Theo [[Git - Merge và xung đột]] | — | GitHub |
| Required status checks (tên job) | Job CI chính | — ([[Git - CI]]) | GitHub |
| Nhánh phải cập nhật với nhánh đích trước khi merge | Bật | Repo đông PR → tắt, dùng *Merge queue* | GitHub |
| Merge queue | Tắt | Nhiều PR merge mỗi ngày | GitHub |
| Lịch sử thẳng (linear history) | Tắt | Mọi nhánh chỉ nhận squash / rebase | GitHub |
| Bắt buộc commit có chữ ký | Tắt | Mọi người đã cấu hình ký commit | GitHub |
| Chỉ `release` merge vào `main` (R2) | Bật | Nhóm nhỏ, ai cũng phát hành → tắt | GitHub |
| Chỉ `leads` / `release` merge vào `stg`, `trial` (R3) | Bật | Nhóm nhỏ → tắt | GitHub |
| Bắt tên nhánh theo mẫu (R4) | Bật | — | GitHub |
| Bảo vệ tag `v*` (R5, R6) | Bật | Dự án không đánh tag | GitHub |
| Danh sách bypass | Chỉ như bảng Thiết lập | — | GitHub |

## Thiết lập

Settings → Rules → Rulesets → **New ruleset**. Mỗi ruleset: Enforcement status **Active**. Nhiều ruleset cùng áp lên một nhánh thì **cộng dồn**; cùng một luật khác giá trị thì giá trị **chặt hơn** thắng. Bypass tính **riêng từng ruleset** → muốn mở một việc cho một team mà không mở việc khác, tách thành ruleset riêng.

### R1 — Bảo vệ nhánh dài hạn

Target: mọi nhánh dài hạn. Bypass: **không ai**.

- [x] Restrict deletions
- [x] Block force pushes
- [x] Require a pull request before merging
  - Required approvals: `1` (tuỳ chọn *Số người duyệt `dev` / `stg`·`trial` / `main`*)
  - [x] Dismiss stale pull request approvals when new commits are pushed
  - [x] Require review from Code Owners (tuỳ chọn *Bắt buộc CODEOWNERS duyệt*)
  - [x] Require approval of the most recent reviewable push
  - [x] Require conversation resolution before merging
  - Allowed merge methods: tuỳ chọn *Kiểu merge cho phép*
- [x] Require status checks to pass: thêm `ci-ok` và `pr-title` ([[Git - CI#5. Required check]]; chỉ chọn được sau khi job đã chạy ít nhất một lần)
  - [x] Require branches to be up to date before merging (tuỳ chọn *Nhánh phải cập nhật với nhánh đích trước khi merge*)
- [ ] Require linear history (tuỳ chọn *Lịch sử thẳng (linear history)*)
- [ ] Require signed commits (tuỳ chọn *Bắt buộc commit có chữ ký*)
- [ ] Require merge queue (tuỳ chọn *Merge queue*; CI phải chạy với sự kiện `merge_group`)

### R2 — Chỉ release merge vào main

Target: `main`. Bypass: team `release`, chế độ **For pull requests only**.

- [x] Restrict updates
- [x] Require a pull request before merging → Required approvals: `2`

### R3 — Chỉ leads / release merge vào stg, trial

Target: `stg`, `trial`. Bypass: team `leads`, team `release`, chế độ **For pull requests only**.

- [x] Restrict updates

> R2, R3: "Restrict updates" chỉ cho người trong bypass cập nhật nhánh; chế độ *For pull requests only* nghĩa là họ chỉ được cập nhật **qua merge PR**, vẫn không push thẳng được. Có báo cáo PR vẫn bị chặn ở một số cấu hình → **thử trên repo thử trước khi áp dụng**. Không chạy được → dùng Branch protection rule kiểu cũ của nhánh đó với *Restrict who can push to matching branches*, chỉ thêm team được merge.

### R4 — Tên nhánh theo mẫu

Target: **All branches**, loại trừ (Exclude by pattern):

- Mọi nhánh dài hạn.
- Các tiền tố nhánh việc hợp lệ: [[Git - Nhánh#Tên nhánh việc]] (ví dụ `feat/**`, `fix/**`, `hotfix/**`…).
- Nhánh do bot / GitHub tạo: `dependabot/**`, `gh-readonly-queue/**` (merge queue), và tiền tố của mọi bot khác đang dùng.

Bypass: `admins`.

- [x] Restrict creations → nhánh có tên ngoài các mẫu trên không tạo được.

### R5 — Không ai sửa / xoá tag phát hành

New **tag** ruleset. Target: `v*`. Bypass: **không ai**.

- [x] Restrict updates
- [x] Restrict deletions

### R6 — Chỉ release và bot tạo tag phát hành

New **tag** ruleset. Target: `v*`. Bypass: team `release`, GitHub App của CI.

- [x] Restrict creations

Cách đánh tag: [[Git - Tag, phiên bản và release]].

### Dùng lại cho repo khác

Trang Rulesets → ⋯ → **Export ruleset** (JSON) → repo khác → **Import a ruleset** → sửa tên team / job cho đúng repo mới.

### Liên quan ngoài ruleset

- Ai được **triển khai** production (Settings → Environments: người duyệt, nhánh / tag được triển khai): [[Git - CI]].
- Cài đặt chung của repo (kiểu merge được bật, tự xoá nhánh sau merge): [[Git - Khởi tạo repo#Cài đặt chung của repo]].

## Cách dùng

**Khi là thành viên** (không có quyền admin): xem luật đang áp, so với bảng [[#Ai được làm gì trên nhánh nào]]; khác → AI soạn danh sách đề xuất gửi admin, không tự đổi ([[Playbook common - Áp dụng vào dự án#Vai trò của tôi trong dự án]]).

```bash
gh api repos/<org>/<repo>/rules/branches/main   # luật đang áp cho một nhánh
gh api repos/<org>/<repo>/rulesets              # danh sách ruleset (cần quyền đọc cài đặt)
```

**Sau khi thiết lập / đổi luật**, thử bằng một tài khoản không phải admin:

- [ ] `git push origin HEAD:main` → bị từ chối.
- [ ] `git push --force` lên `dev` → bị từ chối.
- [ ] Tạo nhánh `abc` → bị từ chối; `feat/abc` → được.
- [ ] PR vào `dev` chưa ai duyệt → không merge được; có commit mới sau khi duyệt → duyệt bị huỷ.
- [ ] Người trong `devs` không merge được PR vào `main`; người trong `release` merge được.
- [ ] Tạo / xoá tag `v0.0.0-test` bằng tài khoản thường → bị từ chối.

## Checklist

- [ ] Có đủ R1–R6 theo tuỳ chọn đã chọn, tất cả Active.
- [ ] Target R1 gồm mọi nhánh dài hạn hiện có.
- [ ] Required status check trùng tên job CI đang chạy.
- [ ] R4 đã loại trừ nhánh của mọi bot đang dùng.
- [ ] Bypass chỉ gồm đúng các team trong bảng Thiết lập.
- [ ] Quyền cấp qua team; Admin ≤ 2 người.
- [ ] Đã chạy hết danh sách thử ở Cách dùng.
- [ ] Đã ghi bản ghi thiết lập.

## Bẫy

- Required status check sai tên job, hoặc job không chạy vì lọc theo thư mục → PR treo mãi ở "Expected — Waiting for status to be reported". Cách tránh: [[Git - CI]].
- Bật linear history trên `main` rồi merge `stg` → `main` bằng merge commit → không merge được.
- R4 quên loại trừ `dependabot/**` → Dependabot không tạo được nhánh, không có PR cập nhật.
- Thêm admin vào bypass "cho tiện" → mất ý nghĩa bảo vệ; sửa gấp vẫn đi PR `hotfix/*`: [[Git - Nhánh]].
- Repo private gói Free: giao diện vẫn cho tạo ruleset nhưng không có hiệu lực → tưởng đã bảo vệ.
- PR của bot cũng cần đủ người duyệt; auto-merge chỉ chạy khi đủ điều kiện: [[Git - Cập nhật dependency tự động]].

## Công cụ

- GitHub Rulesets: Settings → Rules, hoặc REST API `repos/{owner}/{repo}/rulesets`.
- GitHub CLI: `gh api` để xem / tạo ruleset bằng dòng lệnh.

## Nguồn

- [GitHub — About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
- [GitHub — Available rules for rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets)
- [GitHub — Creating rulesets for a repository](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)
- [GitHub — Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- [GitHub — Repository roles for an organization](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)
- [GitHub Community — Rulesets chặn merge PR dù có bypass](https://github.com/orgs/community/discussions/113172)
