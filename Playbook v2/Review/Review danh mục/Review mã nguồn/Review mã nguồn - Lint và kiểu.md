---
chu_de: review-ma-nguon-lint-kieu
cap_nhat: 2026-12-03
---
# Review mã nguồn - Lint và kiểu

## Mô tả

**Tác dụng:** code không vi phạm luật lint đã bật; kiểu dữ liệu đúng ở chỗ khai báo (input, output, giá trị trả về) và khớp với dữ liệu thật lúc chạy. Máy kiểm phần khai báo. Review soi hai việc máy không thấy: chỗ tắt luật, và chỗ kiểu khai báo khác dữ liệu thật.

**Dùng khi:** thiết lập linter / type check; thêm hoặc sửa hàm export, kiểu dữ liệu, chỗ nhận dữ liệu từ ngoài; có comment tắt luật. Lint cho Dockerfile, workflow, Terraform, shell: nhóm Hạ tầng và triển khai.

## Quy ước

- Lint và type check đạt ở CI là Chắc chắn. Review không báo lại lỗi máy đã bắt.
- Tắt luật chỉ ở đúng dòng, đúng luật, kèm lý do. Không tắt cả file, không tắt mọi luật.

## Checklist

### Lint

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không vi phạm luật lint đã bật | Mọi | Tự động: ESLint, Ruff, golangci-lint, PHP_CodeSniffer | Chắc chắn | CI; sớm: lúc gõ, `pre-commit` | Mọi code |
| CSS / SCSS không vi phạm luật | Web, Extension | Tự động: Stylelint | Chắc chắn | CI; sớm: lúc gõ, `pre-commit` | File style |
| Thứ tự và nhóm import theo quy ước của dự án | Mọi | Tự động: `import/order` (eslint-plugin-import), Ruff `I` | Chắc chắn | CI; sớm: lúc lưu (tự sửa) | Thêm / sửa import |
| Không còn chỉ thị tắt luật thừa (tắt luật mà dòng đó không còn vi phạm) | Mọi | Tự động: ESLint `--report-unused-disable-directives`, Ruff `RUF100` | Chắc chắn | CI | Có comment tắt luật |
| Mỗi chỗ tắt luật (`eslint-disable`, `# noqa`, `@phpstan-ignore`) tắt đúng luật, có lý do ngay bên cạnh | Mọi | Tự động: luật `require-description` của plugin ESLint comments, Ruff `PGH004` (cấm `noqa` trống); AI đọc lý do | Cần xem cảnh báo | Review AI | Có comment tắt luật |

### Kiểu

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Type check đạt | Mọi code có kiểu | Tự động: `tsc --noEmit`, `vue-tsc`, mypy / pyright, PHPStan | Chắc chắn | CI; sớm: `pre-push` | Mọi code |
| Hàm export / public khai báo kiểu tham số và kiểu trả về | Mọi code có kiểu | Tự động: `@typescript-eslint/explicit-module-boundary-types`, Ruff `ANN`, PHPStan mức đủ cao | Chắc chắn khi đã bật luật | CI | Thêm / sửa hàm export |
| Không dùng `any`, không tắt kiểm kiểu (`@ts-ignore`) khi không có lý do ghi bên cạnh | Mọi code có kiểu | Tự động: `@typescript-eslint/no-explicit-any`, `@typescript-eslint/ban-ts-comment` | Chắc chắn | CI | Mọi code |
| Ép kiểu (`as`, cast) không che chỗ dữ liệu có thể sai kiểu | Mọi code có kiểu | AI review | Có căn cứ | Review AI | Có ép kiểu mới |
| Kiểu khai báo khớp dữ liệu thật: trường có thể `null` / thiếu thì kiểu có `null` / tuỳ chọn | Mọi code có kiểu | AI review: đối chiếu schema DB, đặc tả API, dữ liệu mẫu | Có căn cứ | Review AI | Kiểu mới, schema / API đổi |
| Dữ liệu từ ngoài (request, dịch vụ ngoài, JSON lưu trong DB, hàng đợi, `localStorage`) được kiểm cấu trúc lúc chạy trước khi dùng; không chỉ dựa vào HTTP status hay kiểm tay vài trường | API, Service, Web, Extension, Bên thứ ba | AI review: có bước kiểm bằng thư viện schema (Zod, Pydantic, validation của framework) | Có căn cứ | Review AI | Chỗ nhận dữ liệu mới |

## Thiết lập

Bật các luật kiểu trong ESLint (typescript-eslint, cấu hình flat), trích:

```js
// eslint.config.js
rules: {
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/explicit-module-boundary-types': 'error',
  '@typescript-eslint/ban-ts-comment': ['error', { 'ts-expect-error': 'allow-with-description' }],
},
linterOptions: { reportUnusedDisableDirectives: 'error' },
```

Ruff, trích `pyproject.toml`:

```toml
[tool.ruff.lint]
extend-select = ["ANN", "PGH004", "RUF100"]
```

Tên luật đối chiếu với bản công cụ đang dùng trước khi áp dụng.

## Bẫy

- Bật luật mới cho repo đã có code → hàng trăm lỗi cũ. Bật ở mức cảnh báo, sửa dần, hoặc chỉ chặn ở file mới / file đã đổi.
- Kiểu sinh từ đặc tả API mà quên sinh lại → type check vẫn đạt với kiểu cũ (nhóm Hợp đồng và tương thích).

## Công cụ

- ESLint + typescript-eslint, plugin ESLint comments (`@eslint-community/eslint-plugin-eslint-comments`), Stylelint.
- Ruff, mypy / pyright; PHP_CodeSniffer, PHPStan; golangci-lint.

## Nguồn

- [typescript-eslint — Rules](https://typescript-eslint.io/rules/)
- [ESLint — Configure rules, disable comments](https://eslint.org/docs/latest/use/configure/rules)
- [Ruff — Rules](https://docs.astral.sh/ruff/rules/)
- [PHPStan — Rule levels](https://phpstan.org/user-guide/rule-levels)
