---
chu_de: git-hook-local
cap_nhat: 2026-12-04
---
# Git - Hook local

## Mô tả

**Tác dụng:** tự chạy kiểm tra nhanh trên máy ở các mốc commit, push, pull để bắt lỗi trước khi code rời máy, và nhắc việc dễ quên (thiếu biến môi trường, lockfile đổi). Hook là **lớp phụ**, tắt được; lớp bắt buộc là CI và luật repo: [[Review nền tảng - Lớp tích hợp#Các lớp]].

**Dùng khi:** repo mới; thêm / bỏ một kiểm tra; repo đã có hook của nhóm; máy mới clone repo về.

## Quy ước

### Công cụ

Dùng **lefthook**: một file chạy, không phụ thuộc ngôn ngữ dự án, chạy trên macOS / Linux / Windows, chạy song song, lọc theo file đã stage.

| File | Commit? | Dùng cho |
|---|---|---|
| `lefthook.yml` | Có | Hook chung của nhóm |
| `lefthook-local.yml` | **Không** (thêm vào `.gitignore`) | Ghi đè / bổ sung riêng trên máy mình: tắt bước chậm, thêm bước cá nhân |
| `scripts/git-hooks/*.sh` | Có | Script dùng trong hook (viết `sh` POSIX: [[Git common - Hệ điều hành#Shell cho hook và script]]) |

Thứ tự đọc cấu hình: `lefthook.yml` → `lefthook-local.yml` (sau đè trước), đúng nguyên tắc [[Playbook common - Áp dụng vào dự án#Tầng ưu tiên]].

### Hook nào chạy gì

| Hook | Chạy khi | Việc | Chặn? |
|---|---|---|---|
| `pre-commit` | `git commit` | Format + lint **đúng file đã stage**; quét bí mật trong phần đã stage | Có |
| `commit-msg` | `git commit` | Kiểm commit message ([[Git - Commit#Định dạng]]) | Có |
| `pre-push` | `git push` | Chặn push thẳng nhánh dài hạn; kiểm tên nhánh; type check; test phần bị ảnh hưởng | Có |
| `post-merge`, `post-rewrite` | Sau `git pull` (merge / rebase) | Cảnh báo `.env` thiếu khoá so với `.env.example`; nhắc cài lại dependency khi lockfile đổi | **Không**, chỉ in cảnh báo |

- Mọi lệnh kiểm tra gọi **script của dự án** (ví dụ `npm run lint`), cùng lệnh CI gọi: [[Review nền tảng - Vòng đời kiểm tra#Không chạy trùng]].
- `pre-commit` mục tiêu vài giây. Bước chậm (test, build) để `pre-push` hoặc chỉ ở CI.
- Hook lỗi do chính nó (công cụ chưa cài, cấu hình hỏng) → in hướng dẫn cài; hook `post-*` không bao giờ chặn.
- Có cách bỏ qua một lần cho lúc khẩn cấp ([[#Cách dùng]]); CI vẫn chặn những gì hook bỏ qua.
- SonarLint (SonarQube for IDE) là extension của editor, không chạy trong hook → để ở lớp editor và CI.

### Repo đã có hook

Kiểm trước khi cài, theo thứ tự:

1. `git config --show-origin core.hooksPath` có giá trị → repo đang dùng trình quản lý hook khác (thường là husky, giá trị dạng `.husky/_`). **Không cài lefthook đè lên.** Thêm bước vào hook của nhóm (cần nhóm đồng ý), hoặc dùng chế độ cá nhân bên dưới. Giá trị nằm ở cấu hình global → báo tôi, không tự sửa.
2. Có file cấu hình hook được commit (`.husky/`, `.pre-commit-config.yaml`, `lefthook.yml`) → dùng cái nhóm đang có.
3. Thư mục hook thật (`git rev-parse --git-path hooks`) có file không phải `*.sample` → đọc nội dung; lefthook khi cài sẽ đổi tên hook cũ thành `<tên>.old` → chuyển phần cần giữ vào `lefthook.yml`.
4. Không có gì → cài theo [[#Thiết lập]].

### Chế độ cá nhân (khi là thành viên, nhóm không dùng hook)

Cài lefthook trên máy, đặt `lefthook.yml` trong repo nhưng **không commit**: thêm `lefthook.yml` và `scripts/git-hooks/` vào `.git/info/exclude` (bỏ qua riêng trên máy, không sửa `.gitignore` chung). Ghi vào bản ghi thiết lập: [[Playbook common - Áp dụng vào dự án#Bản ghi thiết lập]].

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Trình quản lý hook | lefthook | Nhóm đã dùng husky / pre-commit → dùng của nhóm | Repo |
| Chế độ | Chung (commit `lefthook.yml`) | Là thành viên, nhóm không dùng hook → cá nhân | Repo / máy |
| Cách cài lefthook | Dự án Node → gói npm; còn lại → bản cài trên máy | — | Repo / máy |
| `pre-commit`: format | Bật, tự stage lại file đã sửa | Dự án không có formatter | Repo |
| `pre-commit`: lint file đã stage | Bật | — | Repo |
| `pre-commit`: quét bí mật (gitleaks) | Bật | — ([[Git - Bảo mật và lộ bí mật]]) | Repo |
| `commit-msg`: kiểm commit message | Bật | — ([[Git - Commit#Tuỳ chọn áp dụng]]: *Công cụ kiểm commit message*) | Repo |
| `pre-push`: chặn push nhánh dài hạn | Bật | — (vẫn bật dù có ruleset: báo sớm, đỡ một lượt chờ server) | Repo |
| `pre-push`: kiểm tên nhánh | Bật | Nhóm không quy định tên nhánh | Repo |
| `pre-push`: type check | Bật nếu ngôn ngữ có | — | Repo |
| `pre-push`: test | Bật, chỉ phần bị ảnh hưởng nếu công cụ test hỗ trợ | Test quá chậm → chỉ ở CI | Repo |
| `post-merge` / `post-rewrite`: so `.env` với `.env.example` | Bật | Dự án không có `.env` | Repo |
| `post-merge` / `post-rewrite`: nhắc cài dependency khi lockfile đổi | Bật | — | Repo |
| Ghi đè cá nhân bằng `lefthook-local.yml` | Cho phép, có trong `.gitignore` | — | Repo / máy |
| Tắt lefthook trên CI | `LEFTHOOK=0` trong môi trường CI | — ([[Git - CI]]) | CI |

## Thiết lập

### 1. Cài lefthook

| Cách | Lệnh |
|---|---|
| Dự án Node (cài theo dự án, mọi người cùng bản) | `npm install --save-dev lefthook` |
| macOS / Linux có Homebrew | `brew install lefthook` |
| Windows | `scoop install lefthook` |
| Python có sẵn | `pipx install lefthook` |

Sau đó, trong repo: `lefthook install` (bản npm thường tự chạy bước này sau `npm install`; chạy lại cũng không sao). Đang dùng bản 2.x → đối chiếu lại tài liệu chính thức khi nâng cấp.

### 2. lefthook.yml

```yaml
pre-commit:
  parallel: true
  commands:
    format:
      glob: "*.{js,ts,tsx,json,css,scss,md,yml}"
      run: npm run format -- {staged_files}
      stage_fixed: true
    lint:
      glob: "*.{js,ts,tsx}"
      run: npm run lint -- {staged_files}
    secrets:
      run: gitleaks git --staged --redact --no-banner

commit-msg:
  commands:
    commitlint:
      run: npx commitlint --edit {1}

pre-push:
  commands:
    branch:
      run: sh scripts/git-hooks/check-push.sh
      use_stdin: true
    typecheck:
      run: npm run typecheck
    test:
      run: npm run test:changed   # chỉ test bị ảnh hưởng

post-merge: &after-pull
  commands:
    env-keys:
      run: sh scripts/git-hooks/check-env.sh
    deps:
      run: sh scripts/git-hooks/check-lockfile.sh

post-rewrite: *after-pull
```

- Dự án không phải Node: thay `npm run …` bằng lệnh tương ứng của dự án (`composer`, `make`, `poetry run`…), giữ nguyên cấu trúc.
- Script `test:changed` (và lệnh tương ứng cho PHP, Python): [[Test - Chạy test ở máy và CI#Script]].
- Lệnh kiểm commit message thay thế khi không có Node: [[Git - Commit#Dự án không có Node]].
- Lệnh gitleaks và cấu hình bỏ qua dương tính giả: [[Git - Bảo mật và lộ bí mật]].

### 3. Script

`scripts/git-hooks/check-push.sh`: chặn push thẳng nhánh dài hạn và kiểm tên nhánh. Điền danh sách nhánh từ [[Git - Nhánh#Nhánh dài hạn]] và regex từ [[Git - Nhánh#Tên nhánh việc]]:

```sh
#!/bin/sh
PROTECTED="main dev stg trial"            # nhánh dài hạn của dự án
PATTERN='<regex ở Git - Nhánh, mục Tên nhánh việc>'
ZERO=0000000000000000000000000000000000000000

while read -r local_ref local_sha remote_ref remote_sha; do
  case "$remote_ref" in refs/heads/*) ;; *) continue ;; esac   # bỏ qua tag
  [ "$local_sha" = "$ZERO" ] && continue                        # đang xoá nhánh
  branch="${remote_ref#refs/heads/}"
  for p in $PROTECTED; do
    if [ "$branch" = "$p" ]; then
      echo "✖ Không push thẳng vào '$p'. Tạo nhánh việc và mở PR." >&2
      exit 1
    fi
  done
  if ! printf '%s\n' "$branch" | grep -Eq "$PATTERN"; then
    echo "✖ Tên nhánh '$branch' sai mẫu. Đổi tên: git branch -m <tên-đúng>" >&2
    exit 1
  fi
done
exit 0
```

`scripts/git-hooks/check-env.sh`: chỉ cảnh báo, không chặn:

```sh
#!/bin/sh
[ -f .env.example ] || exit 0
if [ ! -f .env ]; then
  echo "⚠ Chưa có .env. Tạo từ .env.example."; exit 0
fi
missing=""
for key in $(grep -E '^[A-Za-z_][A-Za-z0-9_]*=' .env.example | cut -d= -f1); do
  grep -q "^$key=" .env || missing="$missing $key"
done
[ -n "$missing" ] && echo "⚠ .env thiếu khoá có trong .env.example:$missing"
exit 0
```

`scripts/git-hooks/check-lockfile.sh`: chỉ cảnh báo, không chặn:

```sh
#!/bin/sh
changed=$(git diff --name-only ORIG_HEAD HEAD 2>/dev/null)
echo "$changed" | grep -Eq '(package-lock\.json|pnpm-lock\.yaml|yarn\.lock|composer\.lock|poetry\.lock)$' \
  && echo "⚠ Lockfile đã đổi. Cài lại dependency."
exit 0
```

Script gọi bằng `sh <file>` nên không cần bit thực thi trên Windows.

### 4. Bỏ qua file cá nhân

```gitignore
# .gitignore
lefthook-local.yml
```

Ví dụ `lefthook-local.yml` tắt test khi push trên máy chậm:

```yaml
pre-push:
  commands:
    test:
      skip: true
```

### 5. Hướng dẫn trong README

Thêm bước `lefthook install` vào phần cài từ đầu: [[Git - Khởi tạo repo#README]].

## Cách dùng

```bash
lefthook run pre-commit           # chạy thử hook bằng tay
lefthook dump                     # xem cấu hình sau khi gộp lefthook-local.yml

LEFTHOOK=0 git commit -m "..."            # bỏ qua toàn bộ hook một lần (khẩn cấp)
LEFTHOOK_EXCLUDE=test git push            # bỏ qua một bước theo tên
git commit --no-verify                    # cách của git, dùng được với mọi trình quản lý hook

lefthook uninstall                # gỡ hook khỏi repo
```

PowerShell không có cú pháp `BIẾN=giá_trị lệnh` → đặt trước: `$env:LEFTHOOK=0; git commit -m "..."`, xong thì `Remove-Item Env:LEFTHOOK`.

## Checklist

- [ ] Đã kiểm hook có sẵn theo [[#Repo đã có hook]] trước khi cài.
- [ ] `lefthook install` chạy xong; `lefthook run pre-commit` chạy được.
- [ ] Thử chặn: commit message sai → bị chặn; push thẳng `dev` → bị chặn; nhánh sai tên → bị chặn; stage một chuỗi giống token → gitleaks chặn.
- [ ] Thử qua: thay đổi sạch → commit, push bình thường.
- [ ] `pre-commit` chạy dưới ~10 giây với thay đổi thường.
- [ ] `lefthook-local.yml` nằm trong `.gitignore`.
- [ ] README có bước `lefthook install`.
- [ ] CI đặt `LEFTHOOK=0`.

## Bẫy

- `pull.rebase true` ([[Git - Cấu hình máy cá nhân#1. Cấu hình chung]]) → `git pull` **không** gọi `post-merge` mà gọi `post-rewrite`. Chỉ cài `post-merge` thì cảnh báo không bao giờ hiện.
- Lint toàn dự án trong `pre-commit` → chậm, mọi người quen dùng `--no-verify` → hook vô dụng.
- Formatter sửa file mà không `stage_fixed` → commit bản chưa format, file trong máy lại khác.
- Cài lefthook đè lên husky của nhóm → hook nhóm không chạy nữa.
- Script dùng lệnh chỉ có trên một hệ điều hành (`sed -i`, `readlink -f`…) → hỏng trên máy khác: [[Git common - Hệ điều hành#Shell cho hook và script]].
- Người mới clone mà chưa `lefthook install` → không có hook nào chạy; chỉ CI bắt được.

## Công cụ

- **lefthook**: trình quản lý hook.
- **gitleaks**: quét bí mật ([[Git - Bảo mật và lộ bí mật]]).
- **commitlint** / cocogitto / commitizen: [[Git - Commit#Thiết lập]].
- Thay thế khi nhóm đã dùng: **husky** + lint-staged (Node), **pre-commit** (Python).

## Nguồn

- [lefthook — tài liệu](https://lefthook.dev/toc.html)
- [lefthook — Configuration](https://github.com/evilmartians/lefthook/blob/master/docs/configuration.md)
- [lefthook — Usage (stdin, local config)](https://github.com/evilmartians/lefthook/blob/v1.5.6/docs/usage.md)
- [Git — githooks](https://git-scm.com/docs/githooks)
- [Gitleaks trong lefthook](https://gitlab.com/gitlab-org/release-tools/-/merge_requests/2905)
