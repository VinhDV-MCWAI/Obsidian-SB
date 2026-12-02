---
chu_de: git-tag-release
cap_nhat: 2026-12-02
---
# Git - Tag, phiên bản và release

## Mô tả

**Tác dụng:** mỗi lần phát hành có số phiên bản rõ ràng, tag không đổi được trỏ đúng commit đã qua kiểm tra, ghi chú phát hành tự sinh; luôn biết production đang chạy bản nào và quay lui về bản nào; trạng thái git đúng trước khi triển khai.

**Dùng khi:** phát hành; sửa gấp production; chuẩn bị triển khai. Cách triển khai, khoá triển khai, kiểm biến môi trường thuộc phần deploy riêng của Playbook v2, viết sau.

## Quy ước

### Phiên bản

Theo **SemVer**: `vMAJOR.MINOR.PATCH`.

| Tăng | Khi | Từ loại commit ([[Git - Commit#Loại commit]]) |
|---|---|---|
| MAJOR | Phá tương thích | `!` / `BREAKING CHANGE:` |
| MINOR | Thêm tính năng, tương thích | `feat` |
| PATCH | Sửa lỗi, tương thích | `fix`, `perf` |

- Bản thử trước phát hành: `v1.4.0-rc.1`, `v1.4.0-rc.2`.
- Trước bản ổn định đầu tiên: `v0.x.y`; bản `v1.0.0` khi hợp đồng API / dữ liệu ổn định.
- **Tag là nguồn sự thật của phiên bản.** Build lấy phiên bản từ tag (`git describe --tags`), không sửa tay số phiên bản ở nhiều nơi.

### Tag

- Chỉ đánh tag trên **`main`**, tại commit đã merge PR phát hành và CI xanh.
- Tag **annotated + ký**: `git tag -s v1.4.0 -m "v1.4.0"` (ký tự động nếu đã đặt `tag.gpgsign`: [[Git - Cấu hình máy cá nhân#3. Tách danh tính theo tài khoản]]).
- Tag phiên bản **không bao giờ sửa / xoá / dời**. Phát hành lỗi → phát hành bản mới. Ruleset R5, R6: [[Git - Bảo vệ nhánh và quyền#R5 — Không ai sửa / xoá tag phát hành]].
- Chỉ team `release` hoặc bot CI tạo tag.

### Bản đang chạy trên production

- Biết production đang chạy bản nào qua **GitHub Deployments / Environments** (mỗi lần triển khai ghi tag + SHA), không qua một tag `live` bị dời liên tục.
- Lý do: tag dời đi không tự cập nhật trên máy người khác khi `fetch` (git giữ tag cũ), và xung đột với luật cấm sửa tag.
- Nhóm vẫn muốn con trỏ trong git → dùng tên ngoài mẫu `v*` (ví dụ `deployed/production`), chỉ bot triển khai dời bằng force push, ai cần thì `git fetch --tags --force`. Ghi vào bản ghi thiết lập.
- **Quay lui** = triển khai lại tag phiên bản ổn định trước đó (ví dụ `v1.3.2`): [[Deploy - Kiểu triển khai và quay lui#Quay lui theo loại thay đổi]].

### Ghi chú phát hành

Mỗi tag có một **GitHub Release**, ghi chú tự sinh từ các PR theo nhãn ([[Git - Pull request#Nhãn]]), rồi bổ sung tay:

- Thêm gì, sửa gì, phá tương thích gì.
- Cách nâng cấp (migration, biến môi trường mới, cấu hình).
- Cách quay lui.

### Sửa gấp production (hotfix)

1. Nhánh `hotfix/<mã>-<mô-tả>` tách từ `main` ([[Git - Nhánh#Chiều đi của thay đổi]]).
2. Sửa phạm vi nhỏ nhất, có test; biết cách quay lui **trước** khi sửa.
3. PR vào `main` (squash), đủ duyệt + CI.
4. Tag **PATCH** mới (ví dụ `v1.4.1`), Release có ghi chú.
5. Đưa ngược `main` → `trial` / `stg` / `dev`.

Dự án cần duy trì phiên bản cũ (thư viện, app cài trên máy khách): nhánh `release/1.x` từ tag cuối của 1.x; sửa trên `main` rồi chép sang bằng `git cherry-pick -x` ([[Git - Sửa sai và khôi phục#Lệnh ít dùng]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Quy tắc phiên bản | SemVer, tiền tố `v` | Ứng dụng nội bộ phát hành theo ngày → CalVer (`v2026.12.02`) | Quy ước nhóm |
| 2 | Cách phát hành | Tag tay + GitHub Release ghi chú tự sinh | Muốn `CHANGELOG.md` trong repo + tự tính phiên bản → release-please (mô hình A, B) | Repo |
| 3 | Ai tạo tag | Team `release`, bot CI | — | GitHub |
| 4 | Ký tag | Có | — | Máy |
| 5 | Bản thử `-rc.N` | Có, trước bản MINOR / MAJOR | Dự án nhỏ → bỏ | Quy ước nhóm |
| 6 | Theo dõi bản trên production | GitHub Deployments / Environments | Nhóm muốn con trỏ trong git → tag `deployed/<môi-trường>` | GitHub |
| 7 | Nhánh duy trì bản cũ `release/N.x` | Không | Thư viện / app cài trên máy khách | Repo |
| 8 | Phiên bản nằm trong file (`package.json`…) | Không, lấy từ tag | Gói được xuất bản (npm, PyPI), app di động | Repo |
| 9 | Phân loại ghi chú phát hành | Theo nhãn như `.github/release.yml` bên dưới | — | Repo |
| 10 | Kiểm git trước triển khai | Có, script [[#Kiểm git trước triển khai]] | — | Repo / máy triển khai |

## Thiết lập

### Phân loại ghi chú phát hành

`.github/release.yml`:

```yaml
changelog:
  exclude:
    labels: [do-not-merge]
  categories:
    - title: ⚠️ Phá tương thích
      labels: [breaking]
    - title: Tính năng mới
      labels: [feat]
    - title: Sửa lỗi
      labels: [fix, perf]
    - title: Dependency
      labels: [dependencies]
    - title: Khác
      labels: ["*"]
```

### Release-please (tuỳ chọn #2)

Chỉ khi chọn: bot mở và cập nhật một PR phát hành trên `main` (đổi phiên bản + `CHANGELOG.md`), merge PR đó → tag + Release. Cần thêm:

- Token GitHub App để tag tạo ra kích hoạt được workflow triển khai: [[Git - CI#Bảo mật của Actions]].
- Ruleset R4 và CI `branch-pair` cho phép nhánh `release-please--**`.
- Mô hình theo môi trường: PR phát hành đổi file trên `main` → phải đưa ngược về `dev`.

## Cách dùng

### Phát hành

```bash
# Sau khi PR stg/trial → main đã merge và CI xanh
git switch main && git pull
git tag -s v1.4.0 -m "v1.4.0"
git push origin v1.4.0
gh release create v1.4.0 --generate-notes --verify-tag
# Sửa ghi chú: thêm cách nâng cấp, cách quay lui
gh release edit v1.4.0 --notes-file notes.md
```

Bản thử: `gh release create v1.4.0-rc.1 --generate-notes --prerelease`.

### Kiểm git trước triển khai

Chạy trên máy / runner sẽ triển khai, ngay trước khi triển khai (từ ghi chú Deploy: tránh triển khai nhánh lạ, commit cũ, trạng thái dở dang, hoặc lệch vì ai đó vừa merge).

`scripts/preflight-git.sh`:

```sh
#!/bin/sh
# Cách dùng: sh scripts/preflight-git.sh <tag-hoặc-nhánh-được-phép> [nhánh-gốc=main]
set -e
TARGET="$1"; BASE="${2:-main}"
fail() { echo "✖ $1" >&2; exit 1; }

git fetch origin --tags --prune --quiet

git rev-parse -q --verify MERGE_HEAD >/dev/null && fail "Đang dở merge."
[ -d "$(git rev-parse --git-path rebase-merge)" ] || [ -d "$(git rev-parse --git-path rebase-apply)" ] \
  && fail "Đang dở rebase."
[ -z "$(git status --porcelain)" ] || fail "Có thay đổi chưa commit."

HEAD_SHA=$(git rev-parse HEAD)
TARGET_SHA=$(git rev-parse -q --verify "$TARGET^{commit}") || fail "Không tìm thấy '$TARGET'."
[ "$HEAD_SHA" = "$TARGET_SHA" ] || fail "HEAD không trùng '$TARGET'."

git merge-base --is-ancestor "$HEAD_SHA" "origin/$BASE" \
  || fail "Commit không nằm trên origin/$BASE."

BEHIND=$(git rev-list --count "HEAD..origin/$BASE")
[ "$BEHIND" -eq 0 ] || echo "⚠ origin/$BASE có $BEHIND commit mới hơn bản sắp triển khai. Kiểm lại có cần lấy không."

echo "✔ Git sẵn sàng triển khai $TARGET ($HEAD_SHA)"
```

Đã chạy thử (2026-12-02) trên repo giả: chặn đúng khi có file lạ, đang dở merge, tag không tồn tại, commit không nằm trên `origin/main`; cho qua và cảnh báo khi `origin/main` có commit mới hơn.

Kiểm CI của commit đó đã xanh: `gh api repos/<org>/<repo>/commits/<sha>/check-runs --jq '.check_runs[] | select(.name=="ci-ok") | .conclusion'` → phải là `success`.

## Checklist

- [ ] Tag đánh trên `main`, tại commit CI xanh; annotated + ký.
- [ ] Phiên bản đúng SemVer theo các commit từ tag trước (`git log v1.3.2..HEAD --oneline`).
- [ ] Release có ghi chú: thêm, sửa, phá tương thích, nâng cấp, quay lui.
- [ ] Hotfix: tag PATCH, đã đưa ngược về các nhánh dài hạn.
- [ ] Preflight git qua trước khi triển khai.

## Bẫy

- Dời / xoá rồi tạo lại tag cùng tên → máy khác, cache, registry vẫn giữ bản cũ; hai người thấy hai "v1.4.0" khác nhau.
- Đánh tag trên `dev` / `stg` → bản phát hành chứa thay đổi chưa qua kiểm thử nghiệm thu.
- Tag lightweight (`git tag v1.4.0` không `-a` / `-s`) → không có người tạo, ngày, chữ ký.
- Tag tạo bằng `GITHUB_TOKEN` → workflow triển khai theo tag không chạy.
- Triển khai từ thư mục có sửa tay / đang dở merge trên máy chủ → bản chạy khác bản trong git.
- Tăng `feat` thành PATCH (hoặc ngược lại) → người dùng thư viện nâng cấp gặp lỗi bất ngờ.

## Công cụ

- `git tag`, `git describe`; GitHub CLI `gh release`.
- GitHub Releases (ghi chú tự sinh, `.github/release.yml`); GitHub Deployments / Environments.
- **release-please**, **semantic-release** (tự động hoàn toàn), **git-cliff** (chỉ sinh changelog), **changesets** (monorepo JS).

## Nguồn

- [Semantic Versioning 2.0.0](https://semver.org/)
- [GitHub — Automatically generated release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)
- [GitHub CLI — gh release create](https://cli.github.com/manual/gh_release_create)
- [Git — git-tag](https://git-scm.com/docs/git-tag)
- [release-please](https://github.com/googleapis/release-please)
