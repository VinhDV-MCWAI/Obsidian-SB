---
chu_de: git-dependency
cap_nhat: 2026-12-02
---
# Git - Cập nhật dependency tự động

## Mô tả

**Tác dụng:** dependency (thư viện, action CI) luôn được vá lỗ hổng nhanh và cập nhật đều đặn bằng PR tự động; ít PR, gom nhóm, an toàn để merge; không nâng cấp lẫn vào việc khác.

**Dùng khi:** thiết lập repo; nhận PR của Dependabot; có cảnh báo lỗ hổng.

## Quy ước

### Hai loại cập nhật

| Loại | Kích hoạt | Nhánh đích | Nhịp | Merge |
|---|---|---|---|---|
| **Vá bảo mật** (security update) | Có cảnh báo lỗ hổng | **Luôn là nhánh mặc định `main`** (GitHub cố định, không đổi được) | Ngay khi có | Ưu tiên: kiểm, merge `main`, rồi **đưa ngược** về `trial`, `stg`, `dev` như hotfix ([[Git - Nhánh#Chiều đi của thay đổi]]) |
| **Cập nhật phiên bản** (version update) | Theo lịch | `dev` (`target-branch`) | Hằng tuần; action CI hằng tháng | Theo luồng thường `dev` → `stg` → `main` |

- Vá bảo mật cần thử trên môi trường thật trước khi merge `main` → triển khai nhánh của PR đó lên môi trường dev / stg để kiểm tra, rồi mới merge.
- **Gom nhóm**: một PR cho mọi bản minor + patch của một hệ sinh thái; bản major tách PR riêng vì dễ phá tương thích.
- **Chờ ổn định (cooldown)**: bản mới phát hành chưa được đề xuất ngay; bản major chờ lâu hơn. Mặc định Dependabot chờ 3 ngày với cập nhật phiên bản; vá bảo mật không chờ.
- **Tự merge** chỉ với minor / patch, sau khi CI xanh **và** có người duyệt (ruleset vẫn áp cho PR của bot: [[Git - Bảo vệ nhánh và quyền]]).
- Bản major: người đọc ghi chú phát hành / hướng dẫn nâng cấp, sửa code nếu cần, kiểm giao diện và luồng chính.
- Nâng dependency **không đi kèm** PR tính năng: [[Git - Pull request#Quy ước]].
- Cảnh báo lỗ hổng (Dependabot alerts) và dependency graph: bật cho mọi repo, miễn phí.

### Review PR dependency

- [ ] Đọc ghi chú phát hành / changelog của gói: có thay đổi phá tương thích, đổi hành vi mặc định không.
- [ ] Diff chỉ gồm file khai báo + lockfile; không có thay đổi lạ khác.
- [ ] CI xanh (gồm build, migrate, smoke: [[Git - CI]]).
- [ ] Gói ảnh hưởng giao diện (UI kit, CSS, editor) → chạy thử, xem các màn hình chính.
- [ ] Gói ảnh hưởng dữ liệu / bảo mật (ORM, driver DB, auth, crypto) → kiểm luồng liên quan.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Công cụ | Dependabot | Cần hệ sinh thái Dependabot không hỗ trợ, repo không ở GitHub, muốn bảng tổng hợp → Renovate | Repo |
| Dependabot alerts + dependency graph | Bật | — | GitHub |
| Dependabot security updates | Bật | — | GitHub |
| Gom nhóm vá bảo mật | Bật | — | GitHub + repo |
| Hệ sinh thái cần theo dõi | Mọi hệ sinh thái dự án dùng + `github-actions` (+ `docker` nếu có Dockerfile) | — | Repo |
| Nhánh đích của cập nhật phiên bản | `dev` | Mô hình một nhánh → bỏ `target-branch` | Repo |
| Lịch | Gói: hằng tuần; action CI: hằng tháng | Dự án ít thay đổi → hằng tháng | Repo |
| Gom nhóm minor + patch | Có, mỗi hệ sinh thái một nhóm | — | Repo |
| Cooldown | 7 ngày; major 30 ngày | — | Repo |
| Số PR mở tối đa | 5 | — | Repo |
| Nhãn, tiền tố commit | `dependencies`; `build(deps)` / `ci(deps)` | — | Repo |
| Tự merge | Minor + patch, sau CI + người duyệt | Không tin bộ test → tắt | Repo + GitHub |
| Ai duyệt PR dependency | Người trực theo tuần / `leads` | — | Quy ước nhóm |
| Kiểm dependency mới trong PR (dependency review) | Bật nếu có (repo public, hoặc private có Code Security) | Không có gói → bỏ | Repo |

## Thiết lập

### 1. Trên GitHub

Settings → Advanced Security → Dependabot:

- [x] Dependency graph
- [x] Dependabot alerts
- [x] Dependabot security updates
- [x] Grouped security updates

### 2. .github/dependabot.yml

```yaml
version: 2
updates:
  - package-ecosystem: npm          # đổi theo dự án: composer, pip, gomod, maven, docker…
    directory: /
    target-branch: dev
    schedule:
      interval: weekly
      day: monday
      time: "06:00"
      timezone: Asia/Ho_Chi_Minh
    open-pull-requests-limit: 5
    labels: [dependencies]
    commit-message:
      prefix: build
      include: scope                # → "build(deps): bump …"
    cooldown:
      default-days: 7
      semver-major-days: 30
    groups:
      npm-minor-patch:
        applies-to: version-updates
        update-types: [minor, patch]
      npm-security:
        applies-to: security-updates
        patterns: ["*"]

  - package-ecosystem: github-actions   # cập nhật cả action ghim theo SHA
    directory: /
    target-branch: dev
    schedule:
      interval: monthly
    labels: [dependencies, ci]
    commit-message:
      prefix: ci
      include: scope
    groups:
      actions:
        patterns: ["*"]
```

Liên quan ở các file khác:

- Ruleset R4 đã loại trừ `dependabot/**`: [[Git - Bảo vệ nhánh và quyền#R4 — Tên nhánh theo mẫu]].
- CI cho phép cặp `main:dependabot/*` (vá bảo mật): [[Git - CI#2. .github/workflows/ci.yml]].
- Workflow chạy từ PR của Dependabot chỉ đọc được **Dependabot secrets** (Settings → Secrets → Dependabot), không đọc được Actions secrets → job cần secret phải thêm secret vào mục Dependabot.

### 3. Tự merge

Theo tuỳ chọn *Tự merge*.

`.github/workflows/dependabot-automerge.yml`:

```yaml
name: Dependabot auto-merge
on: pull_request
permissions:
  contents: write
  pull-requests: write
jobs:
  automerge:
    if: github.event.pull_request.user.login == 'dependabot[bot]'
    runs-on: ubuntu-latest
    steps:
      - id: meta
        uses: dependabot/fetch-metadata@<sha>   # vX.Y.Z
      - if: steps.meta.outputs.update-type != 'version-update:semver-major'
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: gh pr merge --auto --squash "$PR_URL"
```

Lệnh này chỉ **bật** auto-merge; PR merge khi đủ điều kiện ruleset (CI xanh + người duyệt). Không cho bot tự duyệt ([[Git - CI#Tuỳ chọn áp dụng]]: *Cho Actions tạo / duyệt PR* tắt): một người duyệt nhanh theo [[#Review PR dependency]].

## Cách dùng

```bash
gh pr list --label dependencies                  # PR dependency đang mở
gh pr checkout <số>                              # lấy về chạy thử
gh pr review <số> --approve                      # duyệt → auto-merge chạy
```

Bình luận lệnh cho Dependabot trên PR: `@dependabot rebase`, `@dependabot recreate`, `@dependabot ignore this major version`.

Sau khi merge vá bảo mật vào `main`: mở PR `main` → `trial` / `stg` / `dev` để đưa ngược ([[Git - Merge và xung đột#Kiểu merge]]: merge commit).

## Checklist

- [ ] Alerts, security updates, grouped security updates bật.
- [ ] `dependabot.yml` có đủ hệ sinh thái + `github-actions`.
- [ ] Cập nhật phiên bản nhắm `dev`; vá bảo mật được đưa ngược sau khi merge `main`.
- [ ] Bản major không tự merge.
- [ ] R4 loại trừ `dependabot/**`; CI cho phép `main:dependabot/*`.
- [ ] Secret cần cho CI đã có trong mục Dependabot secrets.

## Bẫy

- Đặt `target-branch` → một số tuỳ chọn (nhãn, tiền tố commit…) **không áp** cho PR vá bảo mật nhắm `main` → title có thể sai định dạng, `pr-title` đỏ. Sửa title trước khi merge: `gh pr edit <số> --title "build(deps): …"`.
- Vá bảo mật merge vào `main` nhưng quên đưa ngược → lần phát hành sau từ `dev` mang lại bản có lỗ hổng.
- Để PR dependency tồn đọng → xung đột lockfile chồng chất, Dependabot phải rebase liên tục. Có người trực duyệt hằng tuần.
- Tự merge mà bộ test mỏng → lỗi giao diện / hành vi lọt lên.
- CI của PR Dependabot lỗi vì thiếu secret → thêm vào Dependabot secrets, không phải Actions secrets.

## Công cụ

- **Dependabot** (alerts, security updates, version updates); **dependabot/fetch-metadata**.
- **Renovate**: thay thế, cấu hình phong phú hơn, có bảng tổng hợp.
- **actions/dependency-review-action**: chặn PR thêm dependency có lỗ hổng (tuỳ chọn *Kiểm dependency mới trong PR (dependency review)*).

## Nguồn

- [GitHub — Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)
- [GitHub — Configure security updates](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configure-security-updates)
- [GitHub — Optimizing PR creation for version updates](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/optimizing-pr-creation-version-updates)
- [GitHub Blog — Tame Dependabot](https://github.blog/security/supply-chain-security/tame-dependabot-group-your-updates-slow-the-cadence-keep-security-fast/)
- [dependabot/fetch-metadata](https://github.com/dependabot/fetch-metadata)
- [Renovate](https://docs.renovatebot.com/)
