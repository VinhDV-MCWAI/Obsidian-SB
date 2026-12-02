---
chu_de: git-pull-request
cap_nhat: 2026-12-02
---
# Git - Pull request

## Mô tả

**Tác dụng:** PR đúng nhánh đích, đủ thông tin để người duyệt hiểu nhanh, không thiếu tài liệu / cấu hình đi kèm, sẵn sàng để review.

**Dùng khi:** tạo PR; tạo PR đưa thay đổi lên nhánh dài hạn kế tiếp; thiết lập mẫu PR / issue / nhãn cho repo. Review: [[Git - Review và duyệt]]. Merge: [[Git - Merge và xung đột]].

## Quy ước

- **Nhỏ**: dưới ~400 dòng thay đổi (không tính file sinh ra, lockfile). Lớn hơn → tách, hoặc ghi lý do trong mô tả.
- **Một việc**: không kèm format lại cả file, nâng dependency, sửa chỗ khác ngoài phạm vi việc. Thấy vấn đề khác → issue / PR riêng.
- **Title theo định dạng commit**: [[Git - Commit#Định dạng]]. Squash merge lấy title PR làm commit trên nhánh đích.
- **Nhánh đích đúng chiều**: [[Git - Nhánh#Chiều đi của thay đổi]]. PR từ nhánh việc vào `dev` (mô hình A: `main`).
- **Mở ở trạng thái Draft**, tự review và chờ CI xanh, rồi mới chuyển *Ready for review*.
- **Đi kèm trong cùng PR**: tài liệu, README, `.env.example` (khi thêm / đổi biến môi trường: [[Git - Khởi tạo repo#.env.example và file cấu hình có bí mật]]), test.
- **Liên kết việc**: ticket ở mô tả; issue GitHub dùng `Closes #<số>`. Từ khoá này chỉ tự đóng issue khi PR merge vào **nhánh mặc định** (`main`); PR vào `dev` → issue phải đóng tay hoặc đóng khi phát hành.
- **Người**: Assignee là tác giả; người duyệt tự gán qua `CODEOWNERS` ([[Git - Khởi tạo repo#CODEOWNERS]]) + chọn thêm khi cần; nhãn theo [[#Nhãn]].
- Trong lúc review: sửa bằng **commit mới**, không force push (người duyệt xem được "thay đổi từ lần review trước"). Gọn lịch sử bằng squash khi merge.

### PR đưa lên nhánh kế tiếp

PR giữa các nhánh dài hạn (ví dụ `dev` → `stg`):

- Title: `chore(release): dev → stg <YYYY-MM-DD>`.
- Mô tả: danh sách PR / commit được đưa lên: `git log --oneline --no-merges origin/stg..origin/dev`; ghi chú việc cần làm khi triển khai (gộp từ các PR con).
- Kiểu merge: merge commit ([[Git - Merge và xung đột#Kiểu merge]]). Có xung đột: [[Git - Merge và xung đột#Xung đột giữa nhánh dài hạn]].

### Mẫu mô tả PR

`.github/pull_request_template.md`:

```markdown
## Làm gì
<!-- 1–3 câu: hành vi người dùng / hệ thống thấy -->

## Vì sao
- Ticket / issue: <!-- SHOP-123, Closes #12 -->
- Vấn đề được giải quyết:

## Thay đổi chính
<!-- Theo phần: DB, server, giao diện, tài liệu, test. Bỏ phần không đổi. -->

## Ảnh hưởng và triển khai
- Hợp đồng API / cấu trúc DB / cấu hình:
- Biến môi trường mới / đổi (đã sửa .env.example?):
- Việc cần làm khi triển khai (migration, xoá cache, cấu hình):
- Phá tương thích: không / có — cách nâng cấp:

## Đã kiểm tra
| Lệnh / thao tác | Kết quả |
|---|---|
| | |

Chưa kiểm và vì sao:

## Rủi ro và quay lui

## Ảnh chụp (khi đổi giao diện)

## Người duyệt nên xem kỹ
- <file / chỗ khó — lý do>

## Checklist
- [ ] Title theo định dạng commit.
- [ ] Nhỏ (< ~400 dòng) hoặc đã ghi lý do.
- [ ] Đã tự review diff; CI xanh.
- [ ] Tài liệu, README, .env.example đã cập nhật (nếu cần).
- [ ] Không có bí mật, dữ liệu thật, lệnh debug.
- [ ] Nhánh đích đúng; nhánh đã cập nhật với nhánh đích.
```

### Mẫu issue

`.github/ISSUE_TEMPLATE/config.yml`:

```yaml
blank_issues_enabled: false
```

`.github/ISSUE_TEMPLATE/bug_report.yml`:

```yaml
name: Báo lỗi
description: Lỗi đang xảy ra
labels: ["fix"]
body:
  - type: textarea
    id: steps
    attributes:
      label: Các bước tái hiện
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Kết quả mong đợi
    validations:
      required: true
  - type: textarea
    id: actual
    attributes:
      label: Kết quả thực tế (kèm ảnh, log)
    validations:
      required: true
  - type: input
    id: env
    attributes:
      label: Môi trường (dev / stg / prod, trình duyệt, thiết bị, phiên bản)
```

`.github/ISSUE_TEMPLATE/feature_request.yml`:

```yaml
name: Yêu cầu tính năng
description: Đề xuất tính năng hoặc thay đổi
labels: ["feat"]
body:
  - type: textarea
    id: problem
    attributes:
      label: Vấn đề cần giải quyết
    validations:
      required: true
  - type: textarea
    id: proposal
    attributes:
      label: Đề xuất
  - type: textarea
    id: acceptance
    attributes:
      label: Tiêu chí chấp nhận
```

### Nhãn

| Nhóm | Nhãn | Dùng khi |
|---|---|---|
| Loại | Trùng tên loại commit: `feat`, `fix`, `refactor`, `docs`, `test`, `ci`, `build`, `chore`, `perf` ([[Git - Commit#Loại commit]]) | Mọi PR / issue |
| Ảnh hưởng | `breaking` | Phá tương thích |
| Ảnh hưởng | `risk:high` | Đụng thanh toán, phân quyền, dữ liệu, migration lớn |
| Trạng thái | `do-not-merge` | Chưa được merge dù đã duyệt |
| Bot | `dependencies` | PR của Dependabot (nhãn mặc định của bot) |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Giới hạn kích thước PR | ~400 dòng | — | Quy ước nhóm |
| 2 | Mở Draft trước | Có | — | Quy ước nhóm |
| 3 | Kiểm title PR ở CI | Có | — ([[Git - CI]]) | Repo |
| 4 | Kiểm cặp nhánh nguồn → đích ở CI | Có | — ([[Git - CI]]) | Repo |
| 5 | Mẫu mô tả PR | Như [[#Mẫu mô tả PR]] | Nhóm có mẫu riêng → dùng mẫu nhóm | Repo |
| 6 | Mẫu issue, tắt issue trống | Có | Repo không dùng issue GitHub (dùng hệ thống ticket khác) | Repo |
| 7 | Bộ nhãn | Như [[#Nhãn]] | Nhóm có bộ nhãn riêng | GitHub |
| 8 | Bắt buộc liên kết ticket / issue | Có | Repo cá nhân | Quy ước nhóm |
| 9 | Định dạng title PR đưa lên nhánh kế tiếp | `chore(release): <nguồn> → <đích> <ngày>` | — | Quy ước nhóm |
| 10 | Bật auto-merge cho PR khi đủ điều kiện | Cho phép, tác giả tự bật | — ([[Git - Merge và xung đột]]) | GitHub |

## Thiết lập

1. Thêm mẫu PR, mẫu issue vào `.github/` (vị trí file: [[Git - Khởi tạo repo#File nền]]).
2. Tạo nhãn:

```bash
for l in feat fix refactor docs test ci build chore perf breaking risk:high do-not-merge; do
  gh label create "$l" --force
done
```

## Cách dùng

Bước 1 chi tiết: [[Git - Nhánh#Cập nhật nhánh việc từ nhánh tích hợp]].

```bash
# 1. Cập nhật nhánh và xử lý xung đột trước
git fetch origin && git rebase origin/dev

# 2. Chạy kiểm tra như CI, push
git push --force-with-lease

# 3. Tạo PR Draft, đúng nhánh đích (gh mở editor kèm mẫu mô tả)
gh pr create --draft --base dev \
  --title "feat(checkout): apply coupon before tax" \
  --assignee @me --label feat

# 4. Tự review diff trên GitHub, chờ CI
gh pr checks --watch

# 5. Sẵn sàng
gh pr ready
```

Sau đó: trả lời góp ý theo [[Git - Review và duyệt]]; merge theo [[Git - Merge và xung đột]].

## Checklist

- [ ] Nhánh đích đúng chiều (không phải mặc định `main` khi việc phải vào `dev`).
- [ ] Title đúng định dạng commit.
- [ ] Mô tả đủ các mục của mẫu; mục không áp dụng ghi "không".
- [ ] Thay đổi chỉ thuộc một việc; dưới ~400 dòng hoặc có lý do.
- [ ] Tài liệu, README, `.env.example`, test đi kèm.
- [ ] Đã cập nhật với nhánh đích, không xung đột.
- [ ] Đã tự review; CI xanh; chuyển Ready for review.

## Bẫy

- Nhánh mặc định của repo là `main` → `gh pr create` / nút "Compare & pull request" **mặc định nhắm `main`**. Quên `--base dev` → PR nhắm production. CI kiểm cặp nhánh để chặn (tuỳ chọn #4).
- `Closes #12` trong PR vào `dev` → issue không tự đóng.
- Force push giữa lúc review → người duyệt mất dấu chỗ đã xem.
- PR kèm nâng dependency hoặc format lại cả file → diff lớn, che mất thay đổi thật, khó quay lui.
- Thêm biến môi trường mà không ghi ở mục "Ảnh hưởng và triển khai" → người triển khai không biết.

## Công cụ

- GitHub CLI: `gh pr create`, `gh pr checks`, `gh pr ready`, `gh pr edit`, `gh label create`.

## Nguồn

- [GitHub — Creating a pull request template](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
- [GitHub — Syntax for issue forms](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms)
- [GitHub — Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub CLI — gh pr create](https://cli.github.com/manual/gh_pr_create)
