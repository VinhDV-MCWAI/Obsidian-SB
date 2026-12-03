---
chu_de: git-bao-mat
cap_nhat: 2026-12-02
---
# Git - Bảo mật và lộ bí mật

## Mô tả

**Tác dụng:** bí mật (key, token, mật khẩu, chứng chỉ) không lọt vào repo; nếu đã lọt thì xử lý đúng thứ tự để thiệt hại nhỏ nhất. Gom các lớp bảo mật liên quan git về một chỗ.

**Dùng khi:** thiết lập repo mới; công cụ báo có bí mật; **phát hiện bí mật đã bị commit / push**; dương tính giả cần bỏ qua.

## Quy ước

### Các lớp chặn bí mật

| Lớp | Chặn bằng | Chi tiết |
|---|---|---|
| Không đưa vào stage | `.gitignore` bỏ qua `.env`, `*.tfvars`, key; chỉ commit bản `.example` | [[Git - Khởi tạo repo#.gitignore]], [[Git - Khởi tạo repo#.env.example và file cấu hình có bí mật]] |
| Trước khi commit | gitleaks quét phần đã stage | [[Git - Hook local]] |
| Khi push lên GitHub | Push protection của GitHub chặn push có bí mật đã biết dạng | [[#Thiết lập]] |
| Trong PR | gitleaks quét các commit của PR | [[Git - CI]] |
| Sau khi đã vào repo | Secret scanning của GitHub cảnh báo | [[#Thiết lập]] |
| Review | Người review để ý giá trị lạ, URL có token, dữ liệu thật | [[Git - Review và duyệt]] |

### Bảo mật khác liên quan git

Mỗi thứ có nơi gốc riêng, ở đây chỉ để thấy đủ bức tranh:

- Tài khoản: 2FA, ẩn email, ký commit: [[Git - Cấu hình máy cá nhân#5. Cài đặt trên GitHub (mỗi tài khoản)]].
- Quyền tối thiểu, team, bypass: [[Git - Bảo vệ nhánh và quyền]].
- Máy chủ chỉ dùng deploy key: [[Git common - Hệ điều hành#Máy chủ]].
- Actions: token chỉ đọc, ghim SHA, OIDC, không `pull_request_target`: [[Git - CI#Bảo mật của Actions]].
- Lỗ hổng trong dependency: [[Git - Cập nhật dependency tự động]].
- Không dán bí mật vào issue, PR, bình luận, log CI, chat.

### Nguyên tắc khi lộ

- **Bí mật đã push lên GitHub (kể cả repo private) = đã lộ.** Nó có thể đã nằm trong bản clone, fork, log CI, cache, công cụ bên thứ ba.
- **Thu hồi / đổi bí mật trước, dọn lịch sử sau.** Xoá khỏi code hay viết lại lịch sử **không** làm bí mật hết hiệu lực.
- Commit chưa push → chỉ cần sửa ở máy ([[#Lộ khi chưa push]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Secret scanning của GitHub | Bật | Repo private không mua Secret Protection → không có; dựa vào gitleaks | GitHub |
| Push protection của repo | Bật | Như *Secret scanning của GitHub* | GitHub |
| Push protection cho tài khoản cá nhân | Bật | — | Tài khoản GitHub |
| gitleaks ở hook `pre-commit` | Bật | — ([[Git - Hook local#Tuỳ chọn áp dụng]]: *`pre-commit`: quét bí mật (gitleaks)*) | Repo |
| gitleaks ở CI | Bật | — ([[Git - CI#Tuỳ chọn áp dụng]]: *Quét bí mật trong CI*) | Repo |
| File cấu hình gitleaks dùng chung | `.gitleaks.toml` mở rộng bộ luật mặc định | Không có dương tính giả → chưa cần | Repo |
| Quét lỗ hổng code (CodeQL) | Bật (default setup) | Repo private không mua Code Security → bỏ, hoặc dùng công cụ khác | GitHub |
| Người xử lý khi lộ bí mật | Chủ dự án + người quản lý dịch vụ bị lộ | — | Quy ước nhóm |
| Nơi ghi lại sự cố | Bản ghi thiết lập / tài liệu sự cố của dự án | — | Repo / riêng |

Gói: secret scanning, push protection, CodeQL **miễn phí cho repo public**. Repo **private** cần mua *GitHub Secret Protection* (bí mật) và *GitHub Code Security* (CodeQL); gói Team mua được từ 04/2025, tính theo số người commit. Kiểm giá hiện hành trước khi đề xuất.

## Thiết lập

### 1. Trên GitHub

Settings → Advanced Security (tên cũ: Code security and analysis):

- [x] Secret Protection → Secret scanning (tuỳ chọn *Secret scanning của GitHub*)
  - [x] Push protection (tuỳ chọn *Push protection của repo*)
- [x] Code scanning → CodeQL analysis → **Default** (tuỳ chọn *Quét lỗ hổng code (CodeQL)*)
- Dependabot: [[Git - Cập nhật dependency tự động]].

Tài khoản cá nhân (tuỳ chọn *Push protection cho tài khoản cá nhân*): Settings → Code security → *Push protection for yourself* → bật.

### 2. gitleaks

Cài trên máy:

| Hệ điều hành | Lệnh |
|---|---|
| macOS / Linux có Homebrew | `brew install gitleaks` |
| Windows | `scoop install gitleaks` |
| Nơi khác | Tải bản build sẵn ở trang release của gitleaks, hoặc chạy image Docker `ghcr.io/gitleaks/gitleaks` |

Lệnh dùng ở hook: [[Git - Hook local#2. lefthook.yml]]; ở CI: [[Git - CI#2. .github/workflows/ci.yml]].

`.gitleaks.toml` (tuỳ chọn *File cấu hình gitleaks dùng chung*), giữ bộ luật mặc định, chỉ thêm phần riêng:

```toml
[extend]
useDefault = true

# gitleaks ≥ 8.25 dùng [[allowlists]]; bản cũ dùng [allowlist]
[[allowlists]]
description = "File mẫu và dữ liệu test giả"
paths = [
  '''\.env\.example$''',
  '''tests/fixtures/''',
]
```

### 3. Bỏ qua dương tính giả

Chỉ bỏ qua khi **chắc chắn** không phải bí mật thật (giá trị giả trong test, chuỗi mẫu trong tài liệu):

| Cách | Khi |
|---|---|
| Thêm chú thích `gitleaks:allow` cuối dòng | Một dòng cụ thể |
| Thêm fingerprint (gitleaks in ra khi báo) vào `.gitleaksignore` | Một phát hiện cụ thể trong lịch sử |
| `[[allowlists]]` theo đường dẫn / regex trong `.gitleaks.toml` | Cả một nhóm file |

Ghi lý do ngay cạnh (chú thích trong file / mô tả PR). Người review kiểm mọi thay đổi ở ba chỗ này.

## Cách dùng

### Lộ khi chưa push

```bash
git restore --staged <file>             # mới stage, chưa commit
git reset --soft HEAD~1                 # đã commit, là commit cuối
```

Nhiều commit trên nhánh việc chưa push → sửa lịch sử theo [[Git - Sửa sai và khôi phục#Commit chưa push]]. Sau đó đưa file vào `.gitignore`. Bí mật đã từng gửi đi đâu khác (chat, log) → xử lý như đã lộ.

### Lộ khi đã push

Làm **theo thứ tự**:

1. **Thu hồi / đổi bí mật ngay** ở dịch vụ cấp nó (tạo key mới, vô hiệu key cũ). Không chờ dọn lịch sử.
2. **Kiểm log truy cập** của dịch vụ đó từ thời điểm push: key đã bị dùng chưa, dùng làm gì. Có dấu hiệu bị dùng → xử lý như sự cố bảo mật, báo người phụ trách.
3. **Cập nhật bí mật mới** vào mọi nơi dùng: GitHub Secrets / Environments ([[Git - CI#Môi trường triển khai (Environments)]]), trình quản lý bí mật trên cloud, `.env` của từng môi trường.
4. **Xoá khỏi code** bằng một commit mới qua PR; đưa file vào `.gitignore`; thêm `.example` nếu thiếu.
5. **Quyết định có viết lại lịch sử không:**
   - Đã thu hồi và bí mật vô hiệu → **thường không cần**; đóng cảnh báo secret scanning với lý do *Revoked*.
   - Thứ **không thu hồi được** (dữ liệu cá nhân, dữ liệu khách hàng, file nội bộ) → viết lại lịch sử ([[#Viết lại lịch sử]]).
6. **Ghi lại sự cố** (tuỳ chọn *Nơi ghi lại sự cố*): lộ gì, lúc nào, đã làm gì; thêm luật / mẫu để lần sau chặn được sớm hơn.

### Viết lại lịch sử

Ảnh hưởng cả nhóm, chỉ làm khi bước 5 ở trên bắt buộc, có chủ dự án đồng ý, và **báo trước** mọi người.

1. Báo cả nhóm: push hết việc đang làm, merge / đóng PR đang mở (diff của PR cũ sẽ không xem được nữa), ngừng push đến khi xong.
2. Clone mới, sao lưu bản clone đó.
3. Cài `git-filter-repo` (`brew install git-filter-repo`, `pipx install git-filter-repo`, hoặc `scoop install git-filter-repo`).
4. Xoá:

```bash
# Xoá hẳn một file khỏi mọi commit
git filter-repo --sensitive-data-removal --invert-paths --path .env

# Hoặc thay chuỗi bí mật: mỗi dòng trong replacements.txt dạng  <bí-mật>==>REMOVED
git filter-repo --sensitive-data-removal --replace-text ../replacements.txt
```

5. Tạm cho phép force push (admin tắt luật liên quan trong ruleset), push đè: `git push --force --mirror origin`. Các ref `refs/pull/*` báo lỗi là bình thường (GitHub chỉ cho đọc). Bật lại luật **ngay** sau đó.
6. Mọi người **xoá bản clone cũ, clone lại**. Không pull vào bản cũ (sẽ đưa bí mật trở lại).
7. Bản fork và bản clone của người khác không xoá được từ phía mình. Cần xoá các view đã cache / tham chiếu trong PR trên GitHub → liên hệ GitHub Support; Support chỉ hỗ trợ khi rủi ro không giải quyết được bằng thu hồi bí mật.

`--sensitive-data-removal` cần git-filter-repo bản mới; bản cũ không có tuỳ chọn này thì bỏ đi, các bước khác giữ nguyên. Đối chiếu hướng dẫn chính thức của GitHub trước khi làm.

## Checklist

- [ ] `.gitignore` bỏ qua `.env`, `*.tfvars`, key; có `.env.example`.
- [ ] Hook `pre-commit` và CI đều chạy gitleaks với cùng `.gitleaks.toml`.
- [ ] Secret scanning, push protection bật (hoặc đã ghi rõ không có vì gói).
- [ ] Push protection cho tài khoản cá nhân bật.
- [ ] Mỗi mục bỏ qua dương tính giả có lý do.
- [ ] Người trong nhóm biết thứ tự [[#Lộ khi đã push]]: thu hồi trước.

## Bẫy

- Xoá bí mật ở commit sau rồi yên tâm → bí mật vẫn nằm trong lịch sử, ai clone cũng thấy.
- Viết lại lịch sử **trước** khi thu hồi → trong lúc chờ, bí mật vẫn dùng được; và bản clone / fork vẫn giữ nó.
- Repo private nên chủ quan → thành viên rời đi, máy bị mất, công cụ bên thứ ba có quyền đọc đều là đường lộ.
- Thêm `gitleaks:allow` hoặc allowlist rộng để "cho qua" → mất luôn khả năng bắt bí mật thật ở đó.
- Bí mật in ra log CI (debug, lỗi kết nối in chuỗi kết nối) → log public với repo public.
- Sau khi viết lại lịch sử, một người pull vào bản clone cũ rồi push → bí mật quay lại.

## Công cụ

- **gitleaks** (máy, hook, CI).
- **GitHub Secret Protection**: secret scanning, push protection.
- **GitHub Code Security**: CodeQL.
- **git-filter-repo** (viết lại lịch sử); BFG Repo-Cleaner là lựa chọn cũ hơn.

## Nguồn

- [GitHub — Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
- [GitHub — Introducing GitHub Secret Protection and GitHub Code Security (03/2025)](https://github.blog/changelog/2025-03-04-introducing-github-secret-protection-and-github-code-security/)
- [GitHub — Advanced Security cho tổ chức gói Team (04/2025)](https://github.blog/changelog/2025-04-01-github-advanced-security-is-here-for-github-team-organizations)
- [GitHub — Protect your secrets](https://docs.github.com/en/code-security/how-tos/secure-at-scale/configure-organization-security/configure-specific-tools/protect-your-secrets)
- [GitHub — About GitHub Advanced Security](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
- [gitleaks](https://github.com/gitleaks/gitleaks)
- [git-filter-repo](https://github.com/newren/git-filter-repo)
