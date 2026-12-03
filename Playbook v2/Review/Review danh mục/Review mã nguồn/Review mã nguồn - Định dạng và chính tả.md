---
chu_de: review-ma-nguon-dinh-dang-chinh-ta
cap_nhat: 2026-12-03
---
# Review mã nguồn - Định dạng và chính tả

## Mô tả

**Tác dụng:** code cùng một kiểu trình bày, đúng encoding và xuống dòng; chữ trong code và giao diện không sai chính tả. Gần như toàn bộ là việc của máy. Người review không báo lại những lỗi này.

**Dùng khi:** thiết lập formatter / EditorConfig / cspell cho dự án; cảnh báo chính tả cần phân loại; đổi chữ hiển thị. Cách đọc các cột: [[Review nền tảng - Phân loại kiểm tra#Sáu thuộc tính của một kiểm tra]].

## Quy ước

- Formatter quyết định trình bày; linter không có luật trình bày trùng với formatter.
- Từ riêng của dự án (tên sản phẩm, viết tắt) thêm vào từ điển của dự án, không tắt kiểm chính tả.

## Checklist

### Định dạng

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Code đúng formatter của dự án (khoảng trắng, xuống dòng, dấu nháy, thứ tự thuộc tính) | Mọi | Tự động: Prettier, Ruff format, gofmt, Laravel Pint | Chắc chắn | CI; sớm: lúc lưu, `pre-commit` (tự sửa) | Mọi file code |
| Encoding UTF-8, có dòng trống cuối file, không khoảng trắng cuối dòng, đúng kiểu thụt lề | Mọi | Tự động: EditorConfig (editor áp khi lưu), editorconfig-checker ở CI | Chắc chắn | CI; sớm: lúc lưu | Mọi file văn bản |
| Xuống dòng LF trong repo | Mọi | Tự động: `.gitattributes` ([[Git - Khởi tạo repo#.gitattributes]]) | Chắc chắn | Commit | Thêm loại file mới |

### Chính tả

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Chính tả tiếng Anh trong tên biến, comment, chuỗi, tài liệu | Mọi | Công cụ hỗ trợ: cspell | Cần xem cảnh báo (từ riêng bị báo sai) | Lúc gõ; CI nếu dự án thêm vào lint | Mọi file |
| Cảnh báo chính tả được xử lý đúng: sửa từ sai, hoặc thêm từ riêng vào `cspell.json`; không tắt kiểm cả file | Mọi | AI review | Có căn cứ | Review AI | `cspell.json` đổi, có comment tắt kiểm |
| Chữ hiển thị tiếng Việt / tiếng Nhật đúng chính tả, đúng thuật ngữ của sản phẩm | Web, Extension | Review thủ công trên file ngôn ngữ và trên giao diện | Cần người | Review PR | File ngôn ngữ, chữ hiển thị |

## Thiết lập

### EditorConfig

`.editorconfig` ở gốc repo:

```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.md]
trim_trailing_whitespace = false

[Makefile]
indent_style = tab
```

`indent_size` theo quy ước của ngôn ngữ (Python, PHP thường là 4). Markdown giữ khoảng trắng cuối dòng vì hai dấu cách là xuống dòng.

### cspell

`cspell.json` ở gốc repo:

```json
{
  "version": "0.2",
  "language": "en",
  "words": ["<tên sản phẩm>", "<viết tắt của dự án>"],
  "ignorePaths": ["node_modules/**", "vendor/**", "dist/**", "*.lock", "package-lock.json"]
}
```

Chạy: `npx cspell "**/*.{ts,tsx,vue,js,php,py,md}"`. Từ điển tiếng Việt cho cspell: cần kiểm tra trước khi dùng. Tiếng Nhật không kiểm được bằng cspell → để người kiểm.

## Bẫy

- ESLint còn luật trình bày trùng với Prettier → hai công cụ sửa qua sửa lại. Dùng `eslint-config-prettier` để tắt luật trình bày của ESLint.
- Bật formatter cho repo đã có code mà không format cả repo một lần → PR sau lẫn thay đổi định dạng của cả file. Format toàn bộ trong một commit riêng.

## Công cụ

- Prettier (`prettier --check .`), Ruff (`ruff format --check`), gofmt, Laravel Pint (`pint --test`).
- EditorConfig (extension editor), editorconfig-checker (CI).
- cspell + extension Code Spell Checker.

## Nguồn

- [EditorConfig](https://editorconfig.org/)
- [editorconfig-checker](https://github.com/editorconfig-checker/editorconfig-checker)
- [Prettier — Integrating with linters](https://prettier.io/docs/integrating-with-linters)
- [cspell — Configuration](https://cspell.org/docs/Configuration)
