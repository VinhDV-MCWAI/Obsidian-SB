---
chu_de: git-cau-hinh-may
cap_nhat: 2026-12-02
---
# Git - Cấu hình máy cá nhân

## Mô tả

**Tác dụng:** máy nào cũng commit đúng danh tính, đúng tài khoản, đúng kiểu xuống dòng, có chữ ký; mỗi máy, mỗi tài khoản, mỗi dự án tuỳ chỉnh riêng được mà không ảnh hưởng nhau.

**Dùng khi:** máy mới (macOS, Linux, Windows), cài lại git, thêm tài khoản (cá nhân / công ty / nhiều tài khoản cùng công ty), dự án cần cấu hình riêng. Máy chủ chỉ kéo code về chạy thì **không** làm theo file này mà theo [[Git common - Hệ điều hành#Máy chủ]].

## Quy ước

### Thứ tự ưu tiên

Git đọc cấu hình theo thứ tự dưới đây. **Tầng sau đè tầng trước; tầng sau không đặt khoá đó → dùng giá trị của tầng gần nhất phía trước.** Đây là cách git hiện thực [[Playbook common - Áp dụng vào dự án#Tầng ưu tiên]].

| Tầng (thấp → cao) | File | Dùng cho |
|---|---|---|
| system | Cấu hình của bản cài git | Không đụng tới |
| global | `~/.gitconfig` | Cấu hình chung của máy + danh tính cá nhân mặc định |
| include theo điều kiện | File nạp bằng `includeIf`, **chèn đúng tại vị trí dòng `includeIf`** | Danh tính, key của từng tài khoản |
| local | `.git/config` của repo | Đặc thù một dự án |
| worktree | `.git/config.worktree` (khi bật `extensions.worktreeConfig`) | Đặc thù một worktree |
| lệnh | `git -c <khoá>=<giá trị> …` | Một lần chạy |

- Trong cùng một file, dòng sau đè dòng trước → đặt các `includeIf` **ở cuối** `~/.gitconfig`.
- Xem một khoá đang lấy từ tầng nào: `git config --show-origin --show-scope <khoá>`.

### Danh tính và tài khoản

- **Global chứa cấu hình chung + danh tính cá nhân mặc định.** Mỗi tài khoản khác có file riêng, chỉ nạp cho repo của tài khoản đó.
- **Mỗi tài khoản một thư mục**: `~/work/<tài-khoản>/` (ví dụ `~/work/acme-dev/`, `~/work/acme-admin/`). Repo của tài khoản nào clone vào thư mục đó. Repo cá nhân để ngoài `~/work/`.
- Mỗi tài khoản **một email, một SSH key**. Không dùng chung key giữa các tài khoản.
- Email commit cá nhân dùng email noreply của GitHub (`<id>+<username>@users.noreply.github.com`) để không lộ email thật trong lịch sử.
- Mọi commit và tag được **ký bằng SSH key** → GitHub hiện nhãn "Verified".
- Một repo cần khác cả tài khoản của thư mục → đặt ở tầng local của repo đó ([[#Cấu hình riêng một dự án]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Tất cả nằm trên máy của tôi.

| # | Tuỳ chọn | Mặc định | Chọn khác khi |
|---|---|---|---|
| 1 | Bản git tối thiểu | ≥ 2.36 | — |
| 2 | Nhánh mặc định khi `git init` | `main` | Nhóm dùng tên khác |
| 3 | `pull.rebase` | `true` | Nhóm muốn giữ merge commit khi pull → `false` |
| 4 | `fetch.prune` | `true` | Muốn tự kiểm soát → không đặt, chạy tay `git fetch --prune` (xem ghi chú ở [[#1. Cấu hình chung]]) |
| 5 | `push.autoSetupRemote`, `rebase.autoStash`, `rerere.enabled` | Bật | — |
| 5b | `merge.conflictStyle` | `zdiff3` (git ≥ 2.35) | Quen kiểu cũ hai phía → `merge` | 
| 6 | `core.autocrlf` | `input` | — (xuống dòng do `.gitattributes` của repo quyết định) |
| 7 | gitignore global | Có | — |
| 8 | Danh sách tài khoản trên máy | Liệt kê lúc áp dụng | — |
| 9 | Cách tách tài khoản | Theo thư mục `~/work/<tài-khoản>/` | Repo không đặt theo thư mục được → theo remote (`hasconfig`) hoặc local của repo |
| 10 | Email từng tài khoản | Cá nhân: noreply; công ty: email công ty | — |
| 11 | Ký commit / tag | Bật, bằng SSH | Công ty bắt dùng GPG → `gpg.format openpgp` |
| 12 | Passphrase cho SSH key | Có (laptop) | Máy dùng một mình, ổ đĩa đã mã hoá → có thể không |
| 13 | Cài đặt bảo mật tài khoản GitHub (ẩn email, chặn push lộ email, Vigilant mode, 2FA) | Bật hết | Tài khoản công ty do công ty quản lý → theo công ty |
| 14 | Tài khoản mặc định của GitHub CLI | Tài khoản dùng nhiều nhất | — |

## Thiết lập

### 0. Cài git

Theo hệ điều hành: [[Git common - Hệ điều hành#Cài git]]. Cần git ≥ 2.36 (điều kiện `hasconfig` ở bước 3; ký bằng SSH cần ≥ 2.34).

### 1. Cấu hình chung

Chạy được trên cả macOS, Linux, Windows (Git Bash / PowerShell):

```bash
git config --global init.defaultBranch main
git config --global pull.rebase true           # pull không tạo merge commit thừa
git config --global rebase.autoStash true
git config --global fetch.prune true           # bỏ tham chiếu origin/<nhánh> đã bị xoá trên GitHub
git config --global push.autoSetupRemote true  # push nhánh mới không cần -u
git config --global rerere.enabled true        # nhớ cách đã giải xung đột
git config --global merge.conflictStyle zdiff3 # khi xung đột, hiện cả bản gốc chung của hai phía
git config --global core.autocrlf input        # commit luôn LF
git config --global core.excludesFile ~/.gitignore_global
```

- Windows thêm `core.longpaths`: [[Git common - Hệ điều hành#Đường dẫn dài (Windows)]].
- `~/.gitignore_global`: rác của **máy / editor / cá nhân** (`.DS_Store`, `Thumbs.db`, `.me/`). Rác của dự án để trong `.gitignore` của repo: [[Git - Khởi tạo repo#.gitignore]].
- Kiểu xuống dòng do `.gitattributes` của repo quyết định, thắng `core.autocrlf`: [[Git - Khởi tạo repo#.gitattributes]].

**Về `fetch.prune`, an toàn với nhánh đang sửa:** prune chỉ xoá *tham chiếu* `origin/<nhánh>` trong máy (nghĩa: [[Git common - Thuật ngữ]]), **không đụng nhánh local và commit chưa push**.

- Nhánh đang review, chưa merge → trên GitHub vẫn còn → prune không làm gì.
- Nhánh đã merge và bị GitHub tự xoá trong lúc bạn đang sửa thêm → nhánh local và commit mới vẫn còn; `git branch -vv` hiện `[gone]`; push lại sẽ tạo lại nhánh trên GitHub, PR cũ đã đóng nên phải mở PR mới.
- Rủi ro mất commit thật sự nằm ở lệnh **dọn nhánh local** dùng `git branch -D`: [[Git - Nhánh#Dọn nhánh]].

### 2. SSH key cho từng tài khoản

`ssh-keygen` có sẵn trên cả ba hệ điều hành. Mỗi tài khoản một key:

```bash
ssh-keygen -t ed25519 -C "personal"   -f ~/.ssh/id_ed25519_personal
ssh-keygen -t ed25519 -C "acme-dev"   -f ~/.ssh/id_ed25519_acme-dev
ssh-keygen -t ed25519 -C "acme-admin" -f ~/.ssh/id_ed25519_acme-admin
```

- Thêm file `.pub` vào GitHub của đúng tài khoản, **hai lần**: một lần loại *Authentication key*, một lần loại *Signing key* (Settings → SSH and GPG keys).
- Key có passphrase → cần ssh-agent, mỗi hệ điều hành một cách: [[Git common - Hệ điều hành#SSH agent]].

### 3. Tách danh tính theo tài khoản

`~/.gitconfig`: cấu hình chung ở trên, danh tính cá nhân, rồi **các `includeIf` ở cuối**:

```ini
[user]
    name = <Tên>
    email = <id>+<username>@users.noreply.github.com
    signingkey = ~/.ssh/id_ed25519_personal.pub
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_personal -o IdentitiesOnly=yes
[gpg]
    format = ssh
[commit]
    gpgsign = true
[tag]
    gpgsign = true

# Mỗi tài khoản một dòng, đặt cuối file
[includeIf "gitdir/i:~/work/acme-dev/"]
    path = ~/.gitconfig-acme-dev
[includeIf "gitdir/i:~/work/acme-admin/"]
    path = ~/.gitconfig-acme-admin
```

`~/.gitconfig-acme-dev` (mỗi tài khoản một file như vậy; chỉ ghi khoá khác với global):

```ini
[user]
    email = <email công ty của tài khoản này>
    signingkey = ~/.ssh/id_ed25519_acme-dev.pub
[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_acme-dev -o IdentitiesOnly=yes
```

- `gitdir/i:` không phân biệt hoa thường, dùng được trên cả ba hệ điều hành; **phải có `/` cuối**. Đường dẫn khác `~`: [[Git common - Hệ điều hành#Đường dẫn]].
- Windows dùng ssh-agent → `sshCommand` cần đường dẫn đầy đủ: [[Git common - Hệ điều hành#SSH agent]].
- Tách theo remote thay vì thư mục: `[includeIf "hasconfig:remote.*.url:git@github.com:<org>/**"]`. File được nạp kiểu này **không được** chứa remote URL. Một org dùng nhiều tài khoản → tách theo thư mục, không theo remote.
- Dùng `core.sshCommand` thay vì đặt alias host trong `~/.ssh/config` → URL clone giữ nguyên, không phải sửa remote.

### 4. GitHub CLI nhiều tài khoản

```bash
gh auth login                 # lặp lại cho từng tài khoản
gh auth status                # xem tài khoản nào đang dùng
gh auth switch --user <user>  # đổi trước khi chạy lệnh gh cho repo của tài khoản khác
```

`gh` không tự đổi tài khoản theo thư mục → trước khi chạy `gh` (mở PR, xem luật repo…) kiểm `gh auth status`.

### 5. Cài đặt trên GitHub (mỗi tài khoản)

- Settings → Emails: bật *Keep my email addresses private* và *Block command line pushes that expose my email*.
- Settings → SSH and GPG keys: bật *Vigilant mode* → commit không ký hiện "Unverified".
- Bật xác thực hai lớp (2FA).

### Cấu hình riêng một dự án

Dự án có đặc thù (dùng tài khoản khác thư mục chứa nó, nhóm không cho rebase khi pull, cần hook riêng…) → đặt ở tầng **local**, chỉ repo đó bị ảnh hưởng:

```bash
cd <repo>
git config user.email "<email khác>"
git config core.sshCommand "ssh -i ~/.ssh/<key khác> -o IdentitiesOnly=yes"
git config pull.rebase false
```

Ghi lại lý do vào bản ghi thiết lập của dự án: [[Playbook common - Áp dụng vào dự án#Bản ghi thiết lập]].

## Cách dùng

**Clone repo của tài khoản không phải mặc định**: `includeIf gitdir` chưa có tác dụng lúc clone (repo chưa tồn tại) → truyền key khi clone, giá trị này được ghi luôn vào `.git/config` của repo:

```bash
git clone -c core.sshCommand="ssh -i ~/.ssh/id_ed25519_acme-dev -o IdentitiesOnly=yes" <url> ~/work/acme-dev/<repo>
```

**Sau mỗi lần clone**, kiểm tra:

```bash
git config --show-origin user.email      # đúng email cho repo này?
git config --show-origin core.sshCommand # đúng key?
ssh -T -i ~/.ssh/id_ed25519_acme-dev git@github.com   # "Hi <user>!" đúng tài khoản
```

Commit đầu tiên → xem nhãn "Verified" trên GitHub. Toàn bộ cấu hình và nguồn: `git config --list --show-origin --show-scope`.

## Checklist

- [ ] `git --version` ≥ 2.36.
- [ ] Global có `init.defaultBranch`, `core.autocrlf input`, `core.excludesFile`, ký commit; `includeIf` nằm cuối file.
- [ ] Mỗi tài khoản: một thư mục, một SSH key (Authentication + Signing trên GitHub), một file cấu hình riêng.
- [ ] Trong một repo của từng tài khoản: `user.email` và `core.sshCommand` đúng; `ssh -T` trả về đúng tên.
- [ ] Commit mới hiện "Verified".
- [ ] `gh auth status` liệt kê đủ tài khoản.
- [ ] GitHub: ẩn email, chặn push lộ email, Vigilant mode, 2FA.

## Bẫy

- Commit repo công ty bằng email cá nhân, hoặc bằng nhầm tài khoản công ty → lộ danh tính / sai quyền trong lịch sử; đã push lên nhánh dùng chung thì không sửa được. **Luôn kiểm `user.email` sau khi clone.**
- `includeIf` thiếu `/` cuối, hoặc thiếu `/i` trên macOS / Windows → không khớp, git **im lặng** dùng cấu hình cá nhân.
- `includeIf` đặt **trước** `[user]` trong `~/.gitconfig` → danh tính cá nhân phía sau đè lên danh tính tài khoản.
- Dùng `gh` sau khi chuyển sang repo của tài khoản khác mà chưa `gh auth switch` → tạo PR / sửa cài đặt bằng nhầm tài khoản.
- Lỡ commit sai email trên nhánh chưa push → sửa theo [[Git - Sửa sai và khôi phục]].
- Lỗi chỉ xảy ra trên một hệ điều hành (xuống dòng, hoa thường, quyền thực thi): [[Git common - Hệ điều hành]].

## Nguồn

- [git-config — Configuration file, Includes, Conditional includes](https://git-scm.com/docs/git-config#_configuration_file)
- [git-fetch — Pruning](https://git-scm.com/docs/git-fetch#_pruning)
- [GitHub — Telling Git about your signing key](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key)
- [GitHub — Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)
- [GitHub CLI — gh auth switch](https://cli.github.com/manual/gh_auth_switch)
- [Thảo luận git: includeIf gitdir không áp dụng lúc clone](https://lore.kernel.org/git/X9pe119edtL5KQTU@coredump.intra.peff.net/)
