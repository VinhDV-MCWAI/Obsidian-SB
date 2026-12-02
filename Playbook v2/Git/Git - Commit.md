---
chu_de: git-commit
cap_nhat: 2026-12-02
---
# Git - Commit

## Mô tả

**Tác dụng:** commit message thống nhất để đọc lịch sử, sinh changelog và tính phiên bản tự động; mỗi commit gọn một mục đích; không bao giờ commit thứ không được commit.

**Dùng khi:** viết commit; viết title PR (squash merge lấy title PR làm commit); cài kiểm tra commit message.

## Quy ước

### Định dạng

Theo **Conventional Commits 1.0.0**:

```
<loại>(<phạm vi>)!: <tóm tắt>

<thân: VÌ SAO thay đổi, không kể lại diff>

<chân: Refs / Closes / BREAKING CHANGE / Co-authored-by>
```

- **Tóm tắt**: tiếng Anh (tuỳ chọn #1), thể mệnh lệnh (`add`, không `added`), chữ đầu viết thường, không dấu chấm cuối; cả dòng đầu ≤ 72 ký tự.
- **Phạm vi**: tên module / thư mục bị ảnh hưởng (`api`, `web`, `db`, `auth`…). Danh sách phạm vi của dự án: tuỳ chọn #3.
- **Thân**: cách dòng đầu một dòng trống; nói lý do, bối cảnh, hệ quả.
- **Chân**:
  - `Refs: SHOP-123`: liên kết ticket.
  - `Closes #12`: đóng issue khi merge vào nhánh mặc định.
  - `BREAKING CHANGE: <mô tả + cách nâng cấp>`: thay đổi phá tương thích.
  - `Co-authored-by: Tên <email>`: làm chung (gồm AI, theo tuỳ chọn #6).

### Loại commit

Danh sách này cũng là tiền tố tên nhánh việc ([[Git - Nhánh#Tên nhánh việc]]) và nhóm mục trong changelog ([[Git - Tag, phiên bản và release]]).

| Loại | Khi | Ảnh hưởng phiên bản (SemVer) |
|---|---|---|
| `feat` | Thêm hành vi mới người dùng / hệ thống thấy | MINOR |
| `fix` | Sửa lỗi | PATCH |
| `perf` | Nhanh hơn, không đổi hành vi | PATCH |
| `refactor` | Đổi cấu trúc code, không đổi hành vi | — |
| `test` | Chỉ test | — |
| `docs` | Chỉ tài liệu | — |
| `style` | Chỉ định dạng (khoảng trắng, dấu chấm phẩy) | — |
| `build` | Build, dependency | — |
| `ci` | Cấu hình CI | — |
| `chore` | Việc lặt vặt khác, không đụng code chạy | — |
| `revert` | Hoàn tác một commit trước | Theo commit bị hoàn tác |

Thêm `!` sau loại / phạm vi (`feat(api)!:`) **và** chân `BREAKING CHANGE:` → MAJOR.

Ví dụ:

```
feat(checkout): apply coupon before tax

Coupons were applied after tax, so customers paid tax on the
discounted amount. Finance confirmed tax must use the final price.

Refs: SHOP-123
```

### Mỗi commit

- **Một mục đích.** Lỗi thấy trong lúc refactor → commit riêng. Đổi định dạng hàng loạt → commit riêng.
- **Build và test được** ở mọi commit (để `git bisect` tìm lỗi được).
- Đọc lại trước khi commit: `git diff --staged`. Stage từng phần khi file có nhiều thay đổi khác mục đích: `git add -p`.
- Ký commit: [[Git - Cấu hình máy cá nhân#3. Tách danh tính theo tài khoản]].

### Không được commit

| Thứ | Chặn bằng |
|---|---|
| Bí mật: `.env`, key, token, mật khẩu, chứng chỉ (`*.pem`, `*.key`), `*.tfvars` | `.gitignore` ([[Git - Khởi tạo repo#.gitignore]]) + quét bí mật ([[Git - Bảo mật và lộ bí mật]]) |
| Dữ liệu thật của người dùng / khách hàng, dump DB | `.gitignore` + review |
| File sinh ra / cài về: build, `node_modules`, `vendor`, coverage, log | `.gitignore` |
| File cá nhân, ghi chú riêng | gitignore global ([[Git - Cấu hình máy cá nhân#1. Cấu hình chung]]) hoặc `.git/info/exclude` |
| File lớn không qua LFS | [[Git - Khởi tạo repo#.gitattributes]] |
| Lệnh debug (`console.log`, `dd()`, `print` thử), code bị comment bỏ | Lint ([[Git - Hook local]]) + review |

Lỡ commit bí mật → xoá ở commit sau **không đủ**, nó vẫn nằm trong lịch sử: [[Git - Bảo mật và lộ bí mật]].

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Ngôn ngữ commit message | Tiếng Anh (cả tóm tắt và thân) | Nhóm cho phép thân tiếng Việt → tóm tắt vẫn tiếng Anh | Quy ước nhóm |
| 2 | Danh sách loại | Bảng [[#Loại commit]] | Nhóm có loại riêng → thêm vào commitlint và regex tên nhánh | Repo |
| 3 | Danh sách phạm vi | Không giới hạn | Dự án lớn, nhiều module → bắt buộc trong danh sách (`scope-enum`) | Repo |
| 4 | Độ dài dòng đầu | ≤ 72 | — | Repo |
| 5 | Bắt buộc mã ticket ở chân | Không | Nhóm bắt mọi commit gắn ticket | Repo |
| 6 | Dòng `Co-authored-by` cho AI | Theo nhóm; không quy định → không thêm | Nhóm muốn ghi nhận AI | Quy ước nhóm ([[Git - AI và git]]) |
| 7 | Công cụ kiểm commit message | commitlint | Dự án không có Node → cocogitto hoặc commitizen | Repo |
| 8 | Kiểm ở đâu | Hook `commit-msg` + CI kiểm title PR | — ([[Playbook common - Các lớp kiểm tra]]) | Repo |
| 9 | Mẫu commit message trong editor | Không | Muốn có gợi ý khi `git commit` → `commit.template` | Máy |

## Thiết lập

### commitlint (dự án có Node)

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

`commitlint.config.mjs`:

```js
export default {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'header-max-length': [2, 'always', 72],
    // Tuỳ chọn #3: bắt phạm vi nằm trong danh sách
    // 'scope-enum': [2, 'always', ['api', 'web', 'db', 'auth']],
  },
};
```

Thử: `echo "feat: add x" | npx commitlint`. Gắn vào hook `commit-msg`: [[Git - Hook local]]. Kiểm title PR ở CI: [[Git - CI]].

### Dự án không có Node

| Công cụ | Cài | Kiểm một message |
|---|---|---|
| cocogitto (Rust, một file chạy) | `cargo install cocogitto`, hoặc tải bản build sẵn | `cog verify "<message>"` |
| commitizen (Python) | `pipx install commitizen` | `cz check --message "<message>"` |

### Mẫu commit message (tuỳ chọn #9)

```bash
git config commit.template .gitmessage   # file .gitmessage commit trong repo
```

## Checklist

- [ ] Dòng đầu đúng `<loại>(<phạm vi>): <tóm tắt>`, ≤ 72 ký tự.
- [ ] Thân nói vì sao (khi thay đổi không hiển nhiên).
- [ ] Thay đổi phá tương thích có `!` và `BREAKING CHANGE:`.
- [ ] Một mục đích; build và test qua.
- [ ] `git diff --staged` không có thứ trong bảng [[#Không được commit]].
- [ ] commitlint (hoặc công cụ thay thế) chạy ở hook và CI.

## Bẫy

- Message kiểu `fix bug`, `update`, `wip` → lịch sử vô dụng, changelog rỗng.
- Gắn `feat` cho refactor nội bộ → phiên bản tăng MINOR sai.
- Một commit trộn refactor + tính năng → review khó, revert không được từng phần.
- Squash merge mà title PR sai định dạng → commit trên nhánh dài hạn sai định dạng dù từng commit trong nhánh đúng. Title PR phải theo [[#Định dạng]]: [[Git - Pull request]].
- Thêm `.env` vào `.gitignore` sau khi đã commit → vẫn bị theo dõi và đã nằm trong lịch sử.

## Công cụ

- **commitlint** + `@commitlint/config-conventional`.
- **cocogitto**, **commitizen**: thay thế khi không có Node.
- `git add -p`, `git diff --staged`.

## Nguồn

- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
- [commitlint — Getting started](https://commitlint.js.org/guides/getting-started.html)
- [cocogitto](https://docs.cocogitto.io/)
- [commitizen](https://commitizen-tools.github.io/commitizen/)
- [GitHub — Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
