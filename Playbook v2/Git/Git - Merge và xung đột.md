---
chu_de: git-merge-xung-dot
cap_nhat: 2026-12-02
---
# Git - Merge và xung đột

## Mô tả

**Tác dụng:** merge đúng kiểu cho từng chiều nhánh để lịch sử gọn mà các nhánh dài hạn không lệch nhau; giải xung đột đúng, không làm mất thay đổi của người khác.

**Dùng khi:** merge PR; chọn kiểu merge cho repo; gặp xung đột. Ai được merge vào nhánh nào: [[Git - Bảo vệ nhánh và quyền#Ai được làm gì trên nhánh nào]].

## Quy ước

### Kiểu merge

| Từ → vào | Kiểu | Lý do |
|---|---|---|
| Nhánh việc → `dev` (mô hình A: → `main`) | **Squash** | Mỗi PR một commit, title PR thành commit message; lịch sử nhánh tích hợp gọn, dễ revert cả việc |
| `hotfix/*` → `main` | **Squash** | Như trên |
| `dev` → `stg` → `trial` → `main` | **Merge commit** | Giữ nguyên commit giữa các nhánh dài hạn; squash ở đây làm các nhánh **lệch nhau**, lần sau xung đột lại chính những thay đổi cũ |
| `main` → `trial` / `stg` / `dev` (đưa ngược hotfix) | **Merge commit** | Như trên |

- Rebase merge: tắt (tuỳ chọn *Cho phép rebase merge*). Chỉ bật khi nhóm muốn giữ từng commit của nhánh việc và ai cũng viết commit sạch.
- Vì có merge commit giữa nhánh dài hạn → **không bật linear history** cho các nhánh đó: [[Git - Bảo vệ nhánh và quyền#R1 — Bảo vệ nhánh dài hạn]].

### Khi nào merge

Đủ người duyệt, CI xanh, nhánh đã cập nhật với nhánh đích, hội thoại đã resolve: ruleset tự kiểm. Đang chờ CI / người duyệt → bật **auto-merge** để tự merge khi đủ điều kiện. Repo bật merge queue → bấm *Merge when ready*, PR vào hàng chờ.

### Tránh xung đột

- Nhánh việc sống ngắn, cập nhật từ nhánh tích hợp thường xuyên: [[Git - Nhánh#Cập nhật nhánh việc từ nhánh tích hợp]].
- PR nhỏ, một việc; không format lại cả file kèm thay đổi logic.
- Báo trước với người cùng sửa file dùng chung (cấu hình, route, hằng số, migration).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Kiểu merge theo từng chiều | Bảng [[#Kiểu merge]] | Mô hình một nhánh → chỉ squash | Quy ước nhóm + GitHub |
| Cho phép rebase merge | Tắt | Nhóm muốn giữ từng commit | GitHub |
| Message mặc định khi squash | *Pull request title and commit details* | Muốn thân commit là mô tả PR → *title and description* | GitHub |
| Message mặc định khi merge commit | *Pull request title* | — | GitHub |
| Dùng auto-merge | Có | — | GitHub |
| Merge queue | Theo [[Git - Bảo vệ nhánh và quyền#Tuỳ chọn áp dụng]]: *Merge queue* | — | GitHub |
| Ai giải xung đột ở PR đưa lên nhánh kế tiếp | Người tạo PR (thường `leads`) | — | Quy ước nhóm |
| Kiểu hiển thị xung đột, nhớ cách giải | `zdiff3`, `rerere` ([[Git - Cấu hình máy cá nhân#1. Cấu hình chung]]) | — | Máy |

## Thiết lập

Settings → General → Pull Requests (cùng chỗ với [[Git - Khởi tạo repo#Cài đặt chung của repo]]):

- [x] Allow merge commits → Default commit message: *Pull request title* (tuỳ chọn *Message mặc định khi merge commit*)
- [x] Allow squash merging → Default commit message: *Pull request title and commit details* (tuỳ chọn *Message mặc định khi squash*)
- [ ] Allow rebase merging (tuỳ chọn *Cho phép rebase merge*)
- [x] Allow auto-merge

Cài đặt trên là chung cho cả repo. Giới hạn kiểu merge theo **nhánh đích** bằng luật *Allowed merge methods* trong ruleset:

- R1 (mọi nhánh dài hạn): cho phép **merge** + **squash** ([[Git - Bảo vệ nhánh và quyền#R1 — Bảo vệ nhánh dài hạn]]).
- Muốn ép `dev` chỉ nhận squash → thêm một ruleset riêng target `dev`, *Allowed merge methods* = squash. Hai ruleset cùng áp thì luật chặt hơn thắng; **cần thử** trên repo thử để chắc kết quả đúng là chỉ còn squash.
- Không ép được theo **nhánh nguồn** (ví dụ "từ `dev` vào `stg` phải là merge commit") → người merge chọn đúng kiểu theo bảng [[#Kiểu merge]]; PR đưa lên nhánh kế tiếp ghi rõ trong title ([[Git - Pull request#PR đưa lên nhánh kế tiếp]]).

## Cách dùng

### Merge

```bash
gh pr merge <số> --squash --auto      # nhánh việc → dev; tự merge khi đủ điều kiện
gh pr merge <số> --merge              # dev → stg, stg → main, đưa ngược hotfix
```

Sau khi merge: nhánh trên GitHub tự xoá; ở máy `git switch dev && git pull`, dọn nhánh theo [[Git - Nhánh#Dọn nhánh]].

### Giải xung đột ở nhánh việc

```bash
git fetch origin
git rebase origin/dev            # hoặc: git merge origin/dev (nhánh nhiều người dùng)
git status                       # danh sách file xung đột
# sửa từng file, xoá dấu <<<<<<< ||||||| ======= >>>>>>>
git add <file>
git rebase --continue            # khi merge: git commit
# chạy lại lint / test phần bị đụng
git push --force-with-lease      # sau rebase; sau merge chỉ cần git push
```

Hiểu **cả hai phía** trước khi sửa:

```bash
git log --merge -p -- <file>     # commit hai phía đã đổi file này
git log -p origin/dev -- <file>  # phía nhánh đích đã đổi gì
```

Với `merge.conflictStyle zdiff3`, giữa `|||||||` và `=======` là **bản gốc chung**, so với nó để biết mỗi phía đã đổi gì.

| Loại file xung đột | Cách xử lý |
|---|---|
| Code thường | Giữ ý định của **cả hai** phía, không chọn bừa một bên |
| Lockfile (`package-lock.json`, `composer.lock`…) | Không sửa tay. Lấy bản của nhánh đích rồi sinh lại: `git checkout origin/dev -- package-lock.json && npm install` |
| File sinh tự động (kiểu từ đặc tả API, file build) | Lấy một bên rồi chạy lại lệnh sinh |
| Migration trùng số / thứ tự | Đổi tên / số migration **của mình** cho đứng sau; kiểm thứ tự chạy |
| Hai phía cùng đổi **hành vi** (logic khác nhau) | Hỏi người viết phía kia, không tự quyết |

Rối quá → huỷ và làm lại: [[Git - Sửa sai và khôi phục#Huỷ thao tác đang dở]].

Sau khi giải: xem lại toàn bộ thay đổi của nhánh so với nhánh đích: `git diff origin/dev...HEAD`.

### Xung đột giữa nhánh dài hạn

PR `dev` → `stg` báo xung đột. Không push thẳng vào `stg`, không merge `stg` ngược vào `dev`. Giải trên một nhánh tạm:

```bash
git fetch origin
git switch -c merge/dev-into-stg origin/stg
git merge origin/dev             # giải xung đột như trên
git push
gh pr create --base stg --title "chore(release): dev → stg <YYYY-MM-DD>"
```

Đóng PR cũ, dùng PR mới; merge bằng **merge commit**. Xung đột lặp lại mỗi lần đưa lên → kiểm có ai squash giữa nhánh dài hạn không.

## Checklist

- [ ] Kiểu merge đúng bảng [[#Kiểu merge]] cho chiều nhánh của PR.
- [ ] Xung đột đã hiểu cả hai phía; lockfile / file sinh không sửa tay.
- [ ] Đã chạy lại kiểm tra sau khi giải xung đột.
- [ ] Không còn dấu `<<<<<<<`, `=======`, `>>>>>>>` trong code.
- [ ] Sau merge: đã cập nhật nhánh ở máy, dọn nhánh việc.

## Bẫy

- Squash PR `dev` → `stg` → `stg` có commit mà `dev` không có → lần sau xung đột lại đúng những thay đổi đó.
- Trong **rebase**, `--ours` là nhánh đích, `--theirs` là commit của mình (ngược với merge) → dùng `git checkout origin/dev -- <file>` cho rõ ràng thay vì `--ours` / `--theirs`.
- Giải xung đột bằng trình sửa trên web GitHub → GitHub tạo merge commit từ nhánh đích vào nhánh việc; chỉ dùng cho xung đột rất đơn giản.
- Chọn "giữ bên mình" cho cả file để xong nhanh → mất thay đổi của người khác mà không ai biết.
- Merge xong không chạy lại test → hai thay đổi đúng riêng lẻ, gộp lại thì lỗi.

## Công cụ

- GitHub CLI: `gh pr merge`.
- Công cụ so sánh / giải xung đột của editor (VS Code merge editor, JetBrains).

## Nguồn

- [GitHub — About merge methods on GitHub](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)
- [GitHub — Configuring commit squashing for pull requests](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/configuring-commit-squashing-for-pull-requests)
- [GitHub — Automatically merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)
- [Git — git-merge, conflictStyle](https://git-scm.com/docs/git-merge#_how_conflicts_are_presented)
