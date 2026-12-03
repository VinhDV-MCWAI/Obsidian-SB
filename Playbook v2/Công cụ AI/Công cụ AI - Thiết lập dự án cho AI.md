---
chu_de: cong-cu-ai-thiet-lap-du-an
cap_nhat: 2026-12-04
---
# Công cụ AI - Thiết lập dự án cho AI

## Mô tả

**Tác dụng:** AI biết lệnh, cấu trúc và quy ước riêng của dự án mà không phải đoán hay đọc cả repo; không đọc được file bí mật.

**Dùng khi:** đưa công cụ AI vào một dự án; AI chạy sai lệnh hoặc làm trái quy ước của dự án; đổi lệnh / cấu trúc thư mục.

## Quy ước

- **`AGENTS.md` ở gốc repo** là file hướng dẫn chung, nhiều công cụ AI cùng đọc. **`CLAUDE.md` chỉ có dòng `@AGENTS.md`**, vì Claude Code không đọc `AGENTS.md` khi đã có `CLAUDE.md`.
- `AGENTS.md` chỉ ghi điều AI sẽ làm sai nếu không biết:
  - Lệnh đúng tên: cài, chạy, test, lint, build, migrate.
  - Bản đồ thư mục chính, mỗi dòng "chứa gì".
  - Thành phần dùng chung đã có (xử lý lỗi, validate, dialog, gọi API…) nằm ở đâu, để AI dùng lại thay vì viết mới.
  - Quy ước khác mặc định, không suy ra được từ code; ngôn ngữ cho code / comment / commit và cho chữ người dùng thấy.
  - Vùng không được sửa.
  - Việc nào đọc tài liệu nào.
- Không ghi: điều README đã có (link tới), điều lint / type check đã bắt, hướng dẫn chung ("viết code sạch"), bí mật. Giữ dưới khoảng 200 dòng.
- Đổi lệnh, thư mục, quy ước → sửa `AGENTS.md` trong cùng PR. CI chạy [[#Script kiểm lệch]].
- AI bị sửa cùng một điều hai lần → thêm dòng vào `AGENTS.md`; điều máy kiểm được thì thêm luật lint / hook thay vì dòng chữ.
- **Chặn đọc bí mật** bằng cấu hình ([[#Chặn đọc bí mật]]). Luật chặn đọc không chặn được mọi lệnh shell, nên bí mật production không để trên máy chạy AI: dùng giá trị dev giả trong `.env`.

Tạo lần đầu cho dự án đang có: Claude Code `/init` sinh bản đầu (đọc được cả quy tắc Cursor / Copilot đang có) → cắt theo quy ước trên → có file hướng dẫn cũ thì đối chiếu, hỏi trước khi ghi đè. Tôi là thành viên, không phải chủ dự án → không commit, gửi đề xuất cho nhóm ([[Playbook common - Áp dụng vào dự án#Vai trò của tôi trong dự án]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| File hướng dẫn | `AGENTS.md` + `CLAUDE.md` chứa `@AGENTS.md` | Cả nhóm chỉ dùng Claude Code → chỉ `CLAUDE.md` | Repo |
| Script kiểm lệch trong CI | Có | Dự án không có Node → viết lại hai bước kiểm bằng ngôn ngữ của dự án | Repo, CI |
| Chặn đọc bí mật | Có, ở cả tầng dự án và cá nhân | — | Repo, máy |
| Điều chỉnh riêng của tôi cho dự án | `CLAUDE.local.md`, thêm vào `.git/info/exclude` | — | Máy |

## Thiết lập

### AGENTS.md

```markdown
# AGENTS.md

Hệ thống đặt lịch khám. Laravel 12 (PHP 8.4), Vue 3 + TypeScript, PostgreSQL 16.

## Bản đồ
- `app/Domain/` — nghiệp vụ
- `app/Http/` — controller mỏng, validate request
- `resources/js/` — giao diện
- `database/` — migration, factory, seeder
- `tests/` — Feature, Unit, `e2e/`

## Lệnh
- Cài: `composer install && npm ci`; copy `.env.example` thành `.env`
- Test: `php artisan test`; e2e: `npm run test:e2e`
- Lint, type: `composer lint`, `npm run lint`, `npm run typecheck`

## Dùng chung đã có
- Lỗi API: `app/Exceptions/Handler.php`; mã lỗi: `app/Enums/ErrorCode.php`
- Hộp xác nhận: `resources/js/components/ConfirmDialog.vue`

## Quy ước riêng
- Tiền lưu bằng số nguyên (đồng), không dùng float.
- Controller không gọi Eloquent trực tiếp; đi qua `app/Domain/*/Actions`.
- Code, comment, commit: tiếng Anh. Chữ người dùng thấy: `lang/vi`, `lang/en`, không viết thẳng trong code.

## Tài liệu theo việc
- Review: `docs/review.md`
- Commit, PR: `CONTRIBUTING.md`
- Deploy: README, mục Deploy

## AI trong dự án
- Mức quyền git: 1 (commit ở máy, không push).
- Hỏi trước khi sửa migration đã chạy.
- Không sửa `app/Legacy/` (sắp bỏ).
```

`CLAUDE.md`:

```markdown
@AGENTS.md
```

### Chặn đọc bí mật

Dự án, `.claude/settings.json` (commit). Liệt kê đúng tên file bí mật của dự án; không dùng `Read(./.env.*)` vì chặn luôn `.env.example`:

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.local)",
      "Read(./.env.production)",
      "Read(./secrets/**)"
    ]
  }
}
```

Cá nhân, `~/.claude/settings.json`:

```json
{
  "permissions": {
    "deny": ["Read(~/.ssh/**)", "Read(~/.aws/**)"]
  }
}
```

- Luật `deny` ở bất kỳ tầng nào cũng thắng luật cho phép.
- Luật chặn đọc áp cho công cụ đọc file và các lệnh như `cat`, `head`, `tail`, nhưng một script tự mở file vẫn đọc được. Chặn chắc hơn: bật sandbox (`/sandbox`) — chỉ có trên macOS, Linux, WSL2; Windows gốc không có.

### Script kiểm lệch

`scripts/check-ai-docs.mjs`: lệnh `npm run …` có trong `package.json`, đường dẫn trong `` ` `` còn tồn tại.

```js
// Cách dùng: node scripts/check-ai-docs.mjs [AGENTS.md]
import { readFileSync, existsSync } from 'node:fs';

const file = process.argv[2] ?? 'AGENTS.md';
const text = readFileSync(file, 'utf8');
const scripts = existsSync('package.json')
  ? Object.keys(JSON.parse(readFileSync('package.json', 'utf8')).scripts ?? {})
  : [];
const errors = [];

for (const [, name] of text.matchAll(/npm run ([\w:.-]+)/g)) {
  if (!scripts.includes(name)) errors.push(`Không có script "${name}" trong package.json`);
}
for (const [, code] of text.matchAll(/`([^`\s]+)`/g)) {
  const isPath = /^[\w.@-]+(\/[\w.@-]*)+$|^[\w-]+\.(md|json|ya?ml|ts|js|mjs|php|py|toml)$/.test(code);
  if (isPath && !code.startsWith('http') && !existsSync(code.replace(/\/$/, ''))) {
    errors.push(`Không có đường dẫn ${code}`);
  }
}
if (errors.length) {
  console.error(`✖ ${file} lệch với repo:\n- ` + errors.join('\n- '));
  process.exit(1);
}
console.log(`✔ ${file} khớp repo`);
```

- Đã chạy thử trên Windows: khớp → thoát 0; script hoặc đường dẫn không tồn tại → báo từng dòng, thoát 1; không có `package.json` → chỉ kiểm đường dẫn.
- Thêm vào job `check` của CI ([[Git - CI#2. .github/workflows/ci.yml]]): `- run: node scripts/check-ai-docs.mjs`.

## Bẫy

- `CLAUDE.md` và `AGENTS.md` cùng có nội dung → sửa một bên, hai công cụ làm theo hai quy ước.
- `/init` sinh bản dài, chép lại README → AI bỏ sót phần quan trọng.

## Nguồn

- [AGENTS.md](https://agents.md/)
- [Claude Code — Memory (CLAUDE.md, AGENTS.md)](https://code.claude.com/docs/en/memory)
- [Claude Code — Permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code — Sandboxing](https://code.claude.com/docs/en/sandboxing)
