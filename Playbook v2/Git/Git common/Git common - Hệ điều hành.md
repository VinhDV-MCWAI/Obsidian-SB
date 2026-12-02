---
chu_de: git-common-he-dieu-hanh
cap_nhat: 2026-12-02
---
# Git common - Hệ điều hành

## Mô tả

**Tác dụng:** gom mọi khác biệt giữa macOS, Linux (Ubuntu) và Windows khi dùng git. File git khác link tới mục ở đây, không viết riêng cho từng hệ điều hành.

**Dùng khi:** cài máy mới, viết hook / script, lỗi chỉ xảy ra trên một hệ điều hành.

## Thiết lập

### Cài git

| Hệ điều hành | Cách cài | Ghi chú |
|---|---|---|
| macOS | `brew install git` | git đi kèm Xcode thường cũ. `which git` phải ra `/opt/homebrew/bin/git` (Apple Silicon) hoặc `/usr/local/bin/git` (Intel) |
| Ubuntu / Debian | `sudo apt update && sudo apt install git` | Bản của Ubuntu LTS có thể cũ. Cần bản mới: `sudo add-apt-repository ppa:git-core/ppa` rồi cài lại |
| Windows | `winget install --id Git.Git -e` (Git for Windows) | Kèm Git Bash và Git Credential Manager |

Kiểm tra: `git --version`.

### Đường dẫn

- `~` là thư mục home trên cả ba hệ điều hành (Windows: `C:/Users/<tên>`). Trong cấu hình git luôn dùng `/`, kể cả trên Windows.
- Điều kiện `includeIf "gitdir/i:~/work/<tài-khoản>/"` chạy được trên cả ba → dùng thống nhất. Windows để repo ở ổ khác thì ghi đủ: `gitdir/i:D:/work/<tài-khoản>/`.

### SSH agent

Chỉ cần khi SSH key có passphrase (nên đặt passphrase trên laptop). Key không passphrase thì `core.sshCommand` với `-i` là đủ.

**macOS**: lưu passphrase vào Keychain.

```
# ~/.ssh/config
Host github.com
  AddKeysToAgent yes
  UseKeychain yes
```

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_personal
```

**Linux (desktop)**: thường GNOME Keyring đã chạy agent; nếu không:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_personal
```

**Windows** (PowerShell quyền admin):

```powershell
Get-Service ssh-agent | Set-Service -StartupType Automatic
Start-Service ssh-agent
ssh-add $HOME\.ssh\id_ed25519_personal
```

Windows có **hai bản ssh**: của Git for Windows và OpenSSH của Windows. Key nạp vào agent của Windows thì ssh của Git không thấy → trong `core.sshCommand` ghi đường dẫn đầy đủ: `C:/Windows/System32/OpenSSH/ssh.exe -i ~/.ssh/<key> -o IdentitiesOnly=yes`.

### Lưu đăng nhập HTTPS

Ưu tiên SSH. Dùng HTTPS khi mạng chặn SSH (hoặc dùng SSH qua cổng 443, xem [[#Bẫy]]).

| Hệ điều hành | Credential helper |
|---|---|
| macOS | `git config --global credential.helper osxkeychain` (git của Homebrew thường đặt sẵn) |
| Linux desktop | Git Credential Manager (`git-credential-manager configure`) |
| Linux máy chủ | Không lưu đăng nhập cá nhân → [[#Máy chủ]] |
| Windows | Git Credential Manager (có sẵn trong Git for Windows) |

### Đường dẫn dài (Windows)

```bash
git config --global core.longpaths true
```

## Quy ước

### Xuống dòng

- Repo quyết định bằng `.gitattributes`: [[Git - Khởi tạo repo#.gitattributes]].
- Máy: `core.autocrlf input` trên cả ba hệ điều hành: [[Git - Cấu hình máy cá nhân#1. Cấu hình chung]].
- Windows: đặt editor mặc định LF (VS Code: `"files.eol": "\n"`).

### Hoa thường trong tên file

- macOS (mặc định) và Windows **không phân biệt** hoa thường; Linux (máy chủ, CI) **phân biệt**.
- Đổi tên chỉ khác hoa thường: dùng `git mv readme.md README.md`; báo lỗi thì đổi qua tên tạm: `git mv readme.md tmp.md && git mv tmp.md README.md`.
- Không tự đổi `core.ignorecase`.

### Quyền thực thi của script

- macOS / Linux dùng bit thực thi; Windows không có → script tạo trên Windows checkout ra Linux sẽ không chạy được.
- Đặt bit thực thi trong git rồi commit: `git update-index --chmod=+x scripts/<file>.sh`.

### Shell cho hook và script

- Hook / script git viết bằng `sh` (POSIX) → chạy trên macOS, Linux, và Windows qua `sh` đi kèm Git for Windows.
- Tránh lệnh khác nhau giữa GNU (Linux) và BSD (macOS). Ví dụ `sed -i` (GNU) và `sed -i ''` (macOS). Cần xử lý phức tạp → viết bằng ngôn ngữ của dự án (Node, Python…) thay vì shell.
- Cách viết hook: [[Git - Hook local]].

### Máy chủ

Áp dụng cho máy chủ Ubuntu (hoặc Linux khác) chỉ kéo code về để chạy.

- **Không** đặt SSH key hay danh tính cá nhân trên máy chủ. **Không** commit trên máy chủ.
- Kéo code bằng **deploy key**: SSH key chỉ đọc, gắn với **một** repo (repo → Settings → Deploy keys; một key không dùng lại cho repo khác). Hoặc token phạm vi hẹp (fine-grained token / GitHub App).
- Nhiều repo trên một máy chủ → mỗi repo một deploy key, đặt `core.sshCommand` trong `.git/config` của từng repo.
- Không sửa tay code trên máy chủ: `git status` bẩn → lần deploy sau lỗi hoặc ghi đè.
- Tránh `ssh -A` (agent forwarding): người có quyền root trên máy chủ dùng được key của bạn trong lúc bạn đang kết nối.

### CI runner

Runner `ubuntu-latest` của GitHub Actions là Linux: phân biệt hoa thường, cần bit thực thi, dùng LF. Lỗi "máy mình chạy được, CI lỗi" thường do ba mục ở trên. Chi tiết CI: [[Git - CI]].

## Bẫy

- Mạng công ty chặn cổng 22 → dùng SSH qua cổng 443: trong `~/.ssh/config` đặt `Host github.com` → `Hostname ssh.github.com`, `Port 443`.
- Script `.sh` báo `bad interpreter: /bin/bash^M` → file bị CRLF; sửa `.gitattributes`, chạy `git add --renormalize .`.
- macOS: `git` vẫn là bản cũ sau khi cài Homebrew → `PATH` chưa có thư mục của Homebrew.

## Nguồn

- [GitHub — Generating a new SSH key and adding it to the ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [GitHub — Using SSH over the HTTPS port](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port)
- [GitHub — Managing deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys)
- [Git — Download for Linux](https://git-scm.com/download/linux)
