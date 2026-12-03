---
chu_de: git-khoi-tao-repo
cap_nhat: 2026-12-02
---
# Git - Khởi tạo repo

## Mô tả

**Tác dụng:** repo có đủ file nền và cài đặt chung để người mới clone về làm được ngay, không commit rác hay bí mật, xuống dòng thống nhất.

**Dùng khi:** tạo repo mới; repo cũ thiếu file nền. Luật bảo vệ nhánh làm tiếp ở [[Git - Bảo vệ nhánh và quyền]].

## Quy ước

- Nhánh mặc định là `main`: ổn định, đại diện production, công cụ và tài liệu đều mặc định `main` → ít nhầm lẫn. Các nhánh dài hạn khác: [[Git - Nhánh#Nhánh dài hạn]].
- Repo tạo mới mặc định **private**.
- Có repo mẫu (template repository) chứa sẵn file nền → repo mới tạo từ mẫu, không làm tay lại.

### File nền

| File | Để làm gì | Nội dung chi tiết |
|---|---|---|
| `README.md` | Người mới cài và chạy được từ đầu | [[#README]] |
| `AGENTS.md`, `CLAUDE.md` | Lệnh, bản đồ, quy ước riêng cho công cụ AI | [[Công cụ AI - Thiết lập dự án cho AI]] |
| `docs/` | Tài liệu chi tiết, mỗi file trả lời một câu hỏi: `architecture/` (tổng quan, luồng chính), `adr/` (quyết định kiến trúc, không sửa, chỉ thay bằng bản mới), `features/` (một tính năng một file), `api/` (đặc tả, sinh từ code nếu được), `runbooks/` (vận hành, sự cố) | Cập nhật khi code đổi: [[Review danh mục - Tài liệu]] |
| `.gitignore` | Không commit rác, file sinh ra, bí mật | [[#.gitignore]] |
| `.gitattributes` | Thống nhất xuống dòng, đánh dấu file nhị phân / file sinh ra | [[#.gitattributes]] |
| `.env.example` | Danh sách biến môi trường cần có, không chứa giá trị thật | [[#.env.example và file cấu hình có bí mật]] |
| `.github/CODEOWNERS` | Tự gán người duyệt theo thư mục | [[#CODEOWNERS]] |
| `.github/pull_request_template.md` | Mẫu mô tả PR | Nội dung mẫu: [[Git - Pull request]] |
| `.github/ISSUE_TEMPLATE/` | Mẫu báo lỗi, yêu cầu tính năng | Nội dung mẫu: [[Git - Pull request]] |
| `lefthook.yml` | Hook local | [[Git - Hook local]] |
| `.github/workflows/` | CI | [[Git - CI]] |
| `.github/dependabot.yml` | Cập nhật dependency tự động | [[Git - Cập nhật dependency tự động]] |
| `.vscode/extensions.json`, `.vscode/settings.json` | Đồng bộ extension và cấu hình editor cho cả nhóm (khi nhóm thống nhất) | [[#.gitignore]] |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Cột "Ở đâu": Repo = commit vào repo; GitHub = cài đặt cần quyền admin.

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Tạo từ repo mẫu | Có, nếu đã có repo mẫu | Chưa có mẫu → tạo trống, sau đó cân nhắc biến repo này thành mẫu | GitHub |
| Chế độ hiển thị | Private | Mã nguồn mở → Public | GitHub |
| Nhánh mặc định | `main` | Nhóm đã dùng tên khác | GitHub |
| Kiểu merge được bật | Theo [[Git - Merge và xung đột]] | — | GitHub |
| Allow auto-merge | Bật | Không dùng bot / auto-merge | GitHub |
| Tự xoá nhánh sau merge | Bật | — | GitHub |
| Gợi ý cập nhật nhánh PR | Bật | — | GitHub |
| Wiki / Projects / Discussions | Tắt | Nhóm dùng thật | GitHub |
| `README.md` theo [[#README]] | Có | — | Repo |
| `.gitignore` theo [[#.gitignore]] | Có | — | Repo |
| Commit cấu hình editor dùng chung (`.vscode/`) | Chỉ `extensions.json`, `settings.json` | Nhóm không thống nhất editor → không commit | Repo |
| `.gitattributes` theo [[#.gitattributes]] | Có | — | Repo |
| Git LFS | Không | Repo bắt buộc chứa file lớn / nhị phân hay đổi | Repo |
| `.env.example` (và `.example` cho mọi file cấu hình có bí mật) | Có | Dự án không có biến môi trường | Repo |
| `CODEOWNERS` | Có | Repo một người → không cần | Repo |
| Mẫu PR, mẫu issue | Có | — | Repo ([[Git - Pull request]]) |

Các file nền còn lại (hook, CI, Dependabot) có bảng tuỳ chọn riêng trong file của chúng, xem cột "Nội dung chi tiết" ở [[#File nền]].

## Thiết lập

### Tạo repo

```bash
gh repo create <org>/<repo> --private --template <org>/<repo-mau> --clone
# hoặc repo trống:
gh repo create <org>/<repo> --private --clone
```

Clone repo công ty → dùng đúng key: [[Git - Cấu hình máy cá nhân#Cách dùng]].

### Cài đặt chung của repo

Settings → General (hoặc dòng lệnh bên dưới):

| Cài đặt | Giá trị | Lý do |
|---|---|---|
| Default branch | `main` | [[#Quy ước]] |
| Allow merge commits / squash / rebase | Chỉ bật kiểu nhóm dùng | Chọn kiểu: [[Git - Merge và xung đột]] |
| Always suggest updating pull request branches | Bật | Nhắc cập nhật nhánh trước khi merge |
| Allow auto-merge | Bật | PR tự merge khi đủ duyệt + CI xanh (cần cho PR của bot: [[Git - Cập nhật dependency tự động]]) |
| Automatically delete head branches | Bật | Nhánh việc tự xoá **sau khi merge** (nhánh chưa merge không bị xoá); máy cá nhân xem [[Git - Cấu hình máy cá nhân#1. Cấu hình chung]] |
| Wiki, Projects, Discussions | Tắt nếu không dùng | Bớt chỗ để tài liệu bị phân tán |

```bash
gh repo edit <org>/<repo> \
  --default-branch main \
  --enable-squash-merge --enable-merge-commit=false --enable-rebase-merge=false \
  --enable-auto-merge --delete-branch-on-merge --allow-update-branch
```

Cài đặt bảo mật của repo (secret scanning, push protection, Dependabot alerts): [[Git - Bảo mật và lộ bí mật]].

### README

Đủ để **người mới, máy mới** làm theo không lỗi:

- [ ] Dự án làm gì (1–3 câu).
- [ ] Yêu cầu môi trường: phiên bản runtime, công cụ, hệ điều hành đã thử.
- [ ] Cài từ đầu theo thứ tự: clone → tạo `.env` từ `.env.example` → cài dependency → cài hook (`lefthook install`) → migrate / seed → chạy.
- [ ] Lệnh thường dùng: chạy, test, lint, build.
- [ ] Link tới tài liệu chi tiết của dự án.

### .gitignore

- Bắt đầu từ mẫu theo ngôn ngữ / framework (xem [[#Công cụ]]), rồi thêm phần riêng.
- Luôn có:

```gitignore
# Bí mật: chỉ commit bản .example
.env
.env.*
!.env.example
*.tfvars
!*.tfvars.example

# Sinh ra / cài về
node_modules/
vendor/
dist/
build/
coverage/
*.log

# Editor: chỉ giữ file nhóm thống nhất dùng chung
.vscode/*
!.vscode/extensions.json
!.vscode/settings.json
.idea/
```

- Rác của riêng máy / cá nhân (`.DS_Store`, `Thumbs.db`) để trong gitignore global: [[Git - Cấu hình máy cá nhân#1. Cấu hình chung]].
- Kiểm vì sao một file bị bỏ qua: `git check-ignore -v <file>`.
- File **đã được commit** rồi mới thêm vào `.gitignore` → git vẫn theo dõi; bỏ theo dõi mà giữ file: `git rm --cached <file>`.
- Lỡ commit bí mật → `.gitignore` không cứu được: [[Git - Bảo mật và lộ bí mật]].
- Danh sách những thứ không được commit: [[Git - Commit]].

### .gitattributes

```gitattributes
# Mặc định: git tự nhận file văn bản, lưu và checkout bằng LF
* text=auto eol=lf

# Script Windows cần CRLF
*.bat  text eol=crlf
*.cmd  text eol=crlf
*.ps1  text eol=crlf

# Nhị phân: không so sánh, không đổi xuống dòng
*.png  binary
*.jpg  binary
*.pdf  binary
*.zip  binary

# File sinh ra: thu gọn trong diff của PR
package-lock.json  linguist-generated=true
yarn.lock          linguist-generated=true
composer.lock      linguist-generated=true
```

- Thêm `.gitattributes` vào repo **đã có code** → chuẩn hoá lại một lần, commit riêng:

```bash
git add --renormalize .
git commit -m "chore: normalize line endings"
```

- Khác biệt xuống dòng giữa các hệ điều hành: [[Git common - Hệ điều hành#Xuống dòng]].

**File lớn / nhị phân hay đổi** (thiết kế, video, dữ liệu mẫu lớn): ưu tiên để ngoài repo (kho file, cloud storage). Bắt buộc nằm trong repo → Git LFS, trước khi commit file đầu tiên:

```bash
git lfs install
git lfs track "*.psd"      # ghi vào .gitattributes
git add .gitattributes
```

GitHub chặn file > 100 MB và cảnh báo file > 50 MB.

### .env.example và file cấu hình có bí mật

- Commit `.env.example` đủ **mọi khoá**, giá trị rỗng hoặc giả, có chú thích ngắn. `.env` thật không commit; ai triển khai môi trường nào giữ / gửi `.env` của môi trường đó qua kênh an toàn.
- Cùng cách cho mọi công cụ có file cấu hình chứa bí mật: commit bản `.example`, bỏ qua bản thật. Ví dụ Terraform không đọc `.env` → commit `terraform.tfvars.example`, bỏ qua `*.tfvars`.
- Thêm / đổi / xoá khoá → sửa `.env.example` **trong cùng commit** và ghi vào mô tả PR mục việc cần làm khi triển khai: [[Git - Pull request]].

```dotenv
# .env.example
APP_ENV=local
# Chuỗi kết nối DB. Lấy từ người quản lý môi trường.
DATABASE_URL=
# Webhook Slack nhận cảnh báo (bỏ trống ở local)
SLACK_WEBHOOK_URL=
```

### CODEOWNERS

`.github/CODEOWNERS`: thư mục / file → người hoặc nhóm chịu trách nhiệm. Khi PR đụng tới, họ được tự gán làm người duyệt. Bắt buộc họ duyệt: bật trong ruleset, [[Git - Bảo vệ nhánh và quyền#R1 — Bảo vệ nhánh dài hạn]].

```
# Dòng khớp SAU CÙNG thắng → dòng chung đặt trên cùng
*                     @<org>/leads
/.github/             @<org>/devops
/infra/               @<org>/devops
/db/migrations/       @<org>/backend
*.sql                 @<org>/backend
```

- Dùng team thay vì từng người; người / team trong CODEOWNERS phải có quyền ghi vào repo.
- Kiểm tra cú pháp: mở file trên GitHub, lỗi hiện ngay trên giao diện.

## Checklist

- [ ] Nhánh mặc định `main`; repo private.
- [ ] Có `README.md` đủ các mục ở [[#README]].
- [ ] `.gitignore` bỏ qua `.env`, `*.tfvars`, file sinh ra; giữ `.env.example`.
- [ ] `.gitattributes` có `* text=auto eol=lf`; repo cũ đã renormalize.
- [ ] `.env.example` đủ mọi khoá đang dùng trong code.
- [ ] `CODEOWNERS` có dòng mặc định `*`.
- [ ] Mẫu PR, mẫu issue có trong `.github/`.
- [ ] Cài đặt chung đúng bảng [[#Cài đặt chung của repo]].

## Bẫy

- Thêm khoá mới vào `.env` của mình nhưng quên `.env.example` → người khác pull về không biết, triển khai thiếu cấu hình.
- Thêm `.gitignore` sau khi file đã commit → file vẫn bị theo dõi.
- Commit file lớn rồi mới chuyển sang LFS → file cũ vẫn nằm trong lịch sử, repo vẫn nặng.
- Thêm `.gitattributes` mà không renormalize → PR sau đổi xuống dòng cả file, diff rối.
- CODEOWNERS đặt dòng `*` ở cuối → đè hết các dòng cụ thể phía trên.

## Công cụ

- [github/gitignore](https://github.com/github/gitignore): mẫu `.gitignore` theo ngôn ngữ; [gitignore.io](https://www.toptal.com/developers/gitignore): ghép nhiều mẫu.
- GitHub CLI: `gh repo create`, `gh repo edit`.
- Git LFS: `git lfs`.

## Nguồn

- [GitHub — About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [GitHub — Creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)
- [GitHub — About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- [Git — gitattributes](https://git-scm.com/docs/gitattributes)
- [GitHub CLI — gh repo edit](https://cli.github.com/manual/gh_repo_edit)
