---
chu_de: git-sua-sai
cap_nhat: 2026-12-02
---
# Git - Sửa sai và khôi phục

## Mô tả

**Tác dụng:** biết lệnh đúng cho từng tình huống lỡ tay, lấy lại thứ tưởng đã mất, và nhận ra lệnh nào có thể làm mất dữ liệu.

**Dùng khi:** commit / push nhầm; mất commit hoặc nhánh; cần lệnh ít dùng (stash, worktree, cherry-pick, bisect); sắp chạy một lệnh trong bảng [[#Lệnh nguy hiểm]].

## Quy ước

- **Đã push lên nhánh người khác dùng → không viết lại lịch sử**, dùng `git revert` (tạo commit đảo ngược). Chưa push, hoặc chỉ trên nhánh việc của mình → được sửa lịch sử (`amend`, `reset`, `rebase`).
- Trước thao tác có rủi ro: `git status` sạch (hoặc `git stash`), và tạo **nhánh dự phòng**: `git branch backup/<tên>-<YYYYMMDD>`. Xong việc mới xoá.
- Gần như mọi commit đã từng có đều lấy lại được bằng `git reflog` **trên máy đã tạo ra nó**, trong khoảng 30–90 ngày. Thay đổi **chưa commit** thì không lấy lại được → commit hoặc stash sớm.
- Ưu tiên lệnh mới, rõ nghĩa: `git switch` (đổi nhánh), `git restore` (khôi phục file) thay cho `git checkout` đa năng.

## Cách dùng

### Commit chưa push

| Tình huống | Lệnh |
|---|---|
| Sửa message commit cuối | `git commit --amend` |
| Quên thêm file vào commit cuối | `git add <file>` → `git commit --amend --no-edit` |
| Bỏ commit cuối, giữ thay đổi để làm lại | `git reset --soft HEAD~1` |
| Bỏ khỏi stage, giữ thay đổi | `git restore --staged <file>` |
| Sai email / tác giả ở commit cuối | Sửa cấu hình ([[Git - Cấu hình máy cá nhân]]) → `git commit --amend --reset-author --no-edit` |
| Sai email ở nhiều commit trên nhánh việc | `git rebase -r <commit-gốc> --exec "git commit --amend --no-edit --reset-author"` |
| Gộp / sắp lại / sửa nhiều commit trên nhánh việc | `git rebase -i origin/dev` (chạy trong terminal của mình; AI không dùng được lệnh tương tác) |

### Commit nhầm nhánh

**Commit lên nhánh dài hạn ở máy** (ví dụ `dev`, push bị chặn):

```bash
git branch feat/SHOP-123-x          # giữ các commit ở nhánh mới
git reset --keep origin/dev         # đưa dev ở máy về giống GitHub
git switch feat/SHOP-123-x
```

`--keep` từ chối chạy nếu làm mất thay đổi chưa commit (an toàn hơn `--hard`).

**Commit lên nhầm nhánh việc khác:**

```bash
git switch <nhánh-đúng>
git cherry-pick <sha>               # chép commit sang
git switch <nhánh-sai>
git reset --keep HEAD~1             # bỏ khỏi nhánh sai (nếu chưa push)
```

### Hoàn tác thứ đã push lên nhánh dùng chung

```bash
git revert <sha>                    # commit thường
git revert -m 1 <sha-merge>         # merge commit: giữ phía nhánh đích (cha thứ nhất)
```

Revert cũng đi qua PR như mọi thay đổi ([[Git - Pull request]]). PR đã merge trên GitHub có sẵn nút **Revert** tạo PR đảo ngược. Đưa lại thay đổi đã revert → revert chính commit revert, không merge lại nhánh cũ.

### Huỷ thao tác đang dở

| Đang dở | Huỷ |
|---|---|
| Merge có xung đột | `git merge --abort` |
| Rebase | `git rebase --abort` |
| Cherry-pick | `git cherry-pick --abort` |
| Rebase / merge / reset **đã xong** nhưng sai | `git reset --keep ORIG_HEAD` (ngay sau thao tác), hoặc tìm trong reflog |

### Lấy lại commit, nhánh đã mất

```bash
git reflog                              # mọi vị trí HEAD đã đi qua, mới nhất ở trên
git reflog show <nhánh>                 # lịch sử của một nhánh
git branch rescue/<tên> <sha>           # tạo nhánh tại commit tìm được
```

| Mất do | Tìm ở |
|---|---|
| `git branch -D` nhầm | `git reflog` → dòng `checkout: moving from <nhánh>` hoặc commit cuối của nhánh |
| `reset` nhầm | `git reflog` → vị trí trước dòng `reset:` |
| Rebase làm hỏng | `git reflog` → vị trí trước dòng `rebase (start)` |
| Stash bị `drop` | `git fsck --unreachable` → các dòng `unreachable commit <sha>` → `git show <sha>` để tìm đúng stash → `git stash apply <sha>` |
| Người khác force push đè | Người còn bản cũ trên máy push lại (`--force-with-lease`); hoặc reflog trên máy mình nếu đã từng fetch |

### Lệnh ít dùng

**Cất thay đổi tạm thời**:

```bash
git stash push -u -m "đang làm dở form login"   # -u: kèm file mới chưa track
git stash list
git stash pop                                     # lấy lại và xoá khỏi danh sách
```

**Làm nhiều nhánh cùng lúc** (sửa gấp mà không cất việc đang dở; mỗi phiên AI một thư mục: [[Git - AI và git]]):

```bash
git worktree add ../<repo>-hotfix -b hotfix/SHOP-130-x origin/main
git worktree list
git worktree remove ../<repo>-hotfix
```

**Chép một commit sang nhánh khác** (backport):

```bash
git cherry-pick -x <sha>     # -x ghi "(cherry picked from commit …)" vào message
```

**Tìm commit gây lỗi:**

```bash
git bisect start
git bisect bad                 # bản hiện tại lỗi
git bisect good v1.4.0         # bản biết chắc chạy đúng
git bisect run npm test        # tự chạy test ở từng bước
git bisect reset
```

Cần mọi commit build và test được: [[Git - Commit#Mỗi commit]].

**Tra lịch sử:**

| Muốn biết | Lệnh |
|---|---|
| Một file đã đổi thế nào (kể cả khi đổi tên) | `git log --follow -p -- <file>` |
| Ai sửa dòng này, lúc nào | `git blame -w -C <file>` |
| Một đoạn / hàm thay đổi qua thời gian | `git log -L <dòng-đầu>,<dòng-cuối>:<file>` |
| Commit nào thêm / xoá một chuỗi | `git log -S "<chuỗi>" -p` |
| Nhánh có gì mà `dev` chưa có | `git log origin/dev..<nhánh> --oneline` |

### Lệnh nguy hiểm

Trước khi chạy: `git status`; có thay đổi chưa commit **không phải của mình** → dừng, hỏi. AI không tự chạy các lệnh này: [[Git - AI và git]].

| Lệnh | Mất gì | Dùng thay |
|---|---|---|
| `git reset --hard` | Mọi thay đổi chưa commit | `git reset --keep`; hoặc `git stash` trước |
| `git clean -fd` | File chưa track | `git clean -nd` xem trước danh sách |
| `git restore .`, `git checkout -- .` | Mọi thay đổi chưa commit | Khôi phục từng file đã xem diff |
| `git push --force` | Commit trên GitHub mà mình chưa có | `git push --force-with-lease`, chỉ nhánh việc của mình |
| `git branch -D` | Commit chưa merge | `git branch -d`; nhánh squash: [[Git - Nhánh#Dọn nhánh]] |
| `git rebase` nhánh người khác đang dùng | Lịch sử trên máy họ lệch | `git merge` |
| `amend` / `rebase` commit đã push lên nhánh chung | Như trên | `git revert` |
| `git stash drop`, `git stash clear` | Stash | `git stash pop` / `apply` |
| `git filter-repo`, `git filter-branch` | Viết lại toàn bộ lịch sử | Chỉ khi xử lý lộ bí mật: [[Git - Bảo mật và lộ bí mật]] |
| `git gc --prune=now`, `git reflog expire` | Khả năng khôi phục bằng reflog | Không dùng |

## Checklist

Trước thao tác sửa lịch sử:

- [ ] Biết commit đã push hay chưa, nhánh có ai khác dùng không.
- [ ] `git status` sạch hoặc đã stash.
- [ ] Đã tạo nhánh `backup/…`.
- [ ] Lệnh không nằm trong bảng [[#Lệnh nguy hiểm]], hoặc đã có lý do và đã dùng bản an toàn.

## Bẫy

- `git reset --hard` để "làm sạch" khi còn file chưa commit → mất vĩnh viễn, reflog không cứu được.
- Revert merge commit mà quên `-m 1` → lỗi; sai số cha → đảo ngược nhầm phía.
- Merge lại nhánh đã bị revert → thay đổi không quay lại (git coi như đã merge) → phải revert cái revert.
- Reflog chỉ có trên máy đã làm thao tác; máy khác / GitHub không có.
- `git stash` khi có file mới mà quên `-u` → file mới vẫn nằm lại, lẫn sang nhánh khác.

## Công cụ

- Lệnh git sẵn có. Trên GitHub: nút **Revert** ở PR đã merge.

## Nguồn

- [Git — git-reset (`--keep`)](https://git-scm.com/docs/git-reset)
- [Git — git-reflog](https://git-scm.com/docs/git-reflog)
- [Git — git-revert](https://git-scm.com/docs/git-revert)
- [Git — git-worktree](https://git-scm.com/docs/git-worktree)
- [Git — git-bisect](https://git-scm.com/docs/git-bisect)
- [GitHub — Reverting a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/reverting-a-pull-request)
