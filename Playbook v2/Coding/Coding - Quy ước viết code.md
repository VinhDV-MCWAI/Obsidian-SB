---
chu_de: coding-quy-uoc-viet-code
cap_nhat: 2026-12-04
---
# Coding - Quy ước viết code

## Mô tả

**Tác dụng:** code mới đọc như cùng một người viết: tên, thứ tự, kiểu, comment theo một chuẩn. Phần lớn được máy kiểm (formatter, lint, type check); file này ghi chuẩn và giá trị mặc định để cấu hình máy.

**Dùng khi:** viết / sửa code; thiết lập lint, type check cho dự án; dự án chưa có quy ước. Dự án đã có quy ước thì theo dự án. Review soi các chuẩn này ở [[Review mã nguồn - Thiết kế, đặt tên và comment]], [[Review mã nguồn - Lint và kiểu]]; định dạng, encoding, xuống dòng ở [[Review mã nguồn - Định dạng và chính tả#EditorConfig]].

## Quy ước

### Ngôn ngữ

- Trong code dùng **tiếng Anh**: tên file / biến / hàm / lớp / route / cột / key, comment, log, thông báo lỗi cho dev, tên test, commit message.
- Chữ **người dùng thấy** đi qua đa ngôn ngữ (khoá thông báo + file ngôn ngữ), không viết thẳng trong code, kể cả khi dự án chỉ có một ngôn ngữ ([[Coding - Dùng chung giữa FE và BE#Thông báo và đa ngôn ngữ]]).
- Tài liệu viết theo ngôn ngữ của nhóm.

### Đặt tên

- Tên nói **là gì / làm gì**. Hàm là động từ (`calculateTotal`); boolean là câu hỏi với tiền tố `is`, `has`, `can`, `should`.
- Không viết tắt khó hiểu. Một khái niệm dùng một từ trong cả dự án (không lẫn `customer` / `client` / `user` cho cùng một thứ); thuật ngữ nghiệp vụ ghi vào `AGENTS.md` ([[Công cụ AI - Thiết lập dự án cho AI]]).
- Route REST: danh từ số nhiều (`GET /users`, `PATCH /users/{id}`); thao tác đặc biệt `POST /users/{id}/activate`.
- Kiểu viết hoa theo chuẩn của ngôn ngữ: PEP 8 (Python), PSR-1 + PER Coding Style (PHP), Google TypeScript Style Guide (TS). Riêng: interface TS không thêm tiền tố `I`; file component `PascalCase.vue` / `.tsx`, file khác theo framework.

### Thứ tự trong file

- Import chia nhóm: thư viện ngoài → alias nội bộ → đường dẫn tương đối; để máy sắp (`import/order`, Ruff `I`, formatter PHP).
- Hằng, kiểu, hàm phụ đặt ở phạm vi nhỏ nhất, gần nơi dùng. Trong lớp: hằng → thuộc tính → constructor → public → protected → private. Framework có thứ tự riêng (Vue SFC, Laravel model) thì theo framework.

### Hàm, phạm vi truy cập, kiểu

- Hàm một việc; trả về sớm thay vì `if` lồng nhau.
- Kiểm đầu vào ở biên (request, việc nền, dữ liệu từ dịch vụ ngoài); bên trong tin dữ liệu đã kiểm.
- Phạm vi hẹp nhất đủ dùng: không export / không `public` khi chỉ dùng trong file / lớp.
- Kiểu an toàn: không `any` (dùng `unknown` rồi thu hẹp), không ép kiểu (`as`, cast) để che dữ liệu có thể sai; hàm export / public khai báo kiểu tham số và kiểu trả về. PHP: `declare(strict_types=1);` đầu mọi file.
- Không viết thẳng giá trị có nghĩa nghiệp vụ: [[Coding - Dùng chung giữa FE và BE#Hằng số và enum]]. Hằng số chỉ cho giá trị có nghĩa nghiệp vụ, dùng lặp lại hoặc cần đổi ở một nơi; không đặt hằng cho phép tính hiển nhiên dùng một lần.

### Comment

- Viết **vì sao** (lý do, ràng buộc, bẫy), không viết lại điều code đã nói.
- Phải có comment: cách làm lạ có lý do; sửa tạm (kèm điều kiện gỡ); ràng buộc từ bên ngoài (giới hạn API đối tác, luật); công thức nghiệp vụ.
- Mô tả hàm public (TSDoc, PHPDoc, docstring) khi kiểu chưa nói đủ: lỗi ném ra, đơn vị, mảng có cấu trúc (`array{id: int, name: string}` trong PHPDoc).
- `TODO` kèm mã việc: `// TODO(SHOP-123): bỏ khi API v1 tắt`.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Ngôn ngữ trong code / comment / commit | Tiếng Anh | Nhóm quy định khác | `AGENTS.md`, `CONTRIBUTING.md` |
| Kiểu đặt tên | Theo [[#Đặt tên]] | Framework / nhóm có quy ước khác | Cấu hình lint |
| Độ dài hàm | ≤ 50 dòng (bỏ dòng trống, comment) | Code sinh tự động, file test → nới / tắt | Cấu hình lint |
| Độ dài file | ≤ 300 dòng | Như trên | Cấu hình lint |
| Độ lồng khối | ≤ 4 | — | Cấu hình lint |
| Số tham số | ≤ 4; nhiều hơn → gom thành đối tượng | — | Cấu hình lint |
| Độ phức tạp | Cognitive complexity ≤ 15 (Sonar), cyclomatic ≤ 10 | Repo cũ: bật mức cảnh báo, chỉ chặn code mới ([[Review mã nguồn - Lint và kiểu#Bẫy]]) | Cấu hình lint, Sonar |
| Mức kiểm kiểu | TS `strict` + `noUncheckedIndexedAccess`; PHPStan level 6; mypy `strict` | Repo cũ → bắt đầu thấp, nâng dần, dùng baseline | `tsconfig.json`, `phpstan.neon`, `pyproject.toml` |
| Formatter PHP | Laravel Pint (preset `laravel`; dự án không phải Laravel: preset `per`) | Nhóm dùng PHP_CodeSniffer / PHP-CS-Fixer | `pint.json` |

Ngưỡng là tín hiệu để xem lại, không phải luật tuyệt đối.

## Thiết lập

Ngưỡng và đặt tên, trích `eslint.config.js` (cấu hình flat, typescript-eslint). Luật kiểu (`no-explicit-any`…) ở [[Review mã nguồn - Lint và kiểu#Thiết lập]].

```js
rules: {
  'max-lines-per-function': ['warn', { max: 50, skipBlankLines: true, skipComments: true }],
  'max-lines': ['warn', { max: 300, skipBlankLines: true, skipComments: true }],
  'max-depth': ['error', 4],
  'max-params': ['warn', 4],
  complexity: ['warn', 10],
  '@typescript-eslint/naming-convention': ['error',
    { selector: 'variableLike', format: ['camelCase'] },
    { selector: 'variable', modifiers: ['const', 'global'], format: ['camelCase', 'UPPER_CASE'] },
    { selector: 'function', format: ['camelCase', 'PascalCase'] }, // component React
    { selector: 'typeLike', format: ['PascalCase'] },
    { selector: 'variable', types: ['boolean'], format: ['PascalCase'], prefix: ['is', 'has', 'can', 'should'] },
  ],
},
```

`tsconfig.json`:

```json
{ "compilerOptions": { "strict": true, "noUncheckedIndexedAccess": true } }
```

Python, trích `pyproject.toml`:

```toml
[tool.ruff.lint]
extend-select = ["N", "C901", "PLR0913", "I"]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.lint.pylint]
max-args = 4

[tool.mypy]
strict = true
```

PHP: `phpstan.neon` đặt `level: 6`; Laravel dùng Larastan.

Cấu hình trên **chưa chạy thử** trên dự án thật; đối chiếu tên luật với bản công cụ đang dùng trước khi áp dụng.

## Bẫy

- Viết cả trăm quy tắc ngày đầu → không ai đọc, không máy nào kiểm. Bắt đầu với ít luật ảnh hưởng tới đúng, bảo mật, bảo trì; thêm khi thực tế cần.
- Laravel: gọi `env()` ngoài file `config/` → sau `php artisan config:cache` trả `null`. Chỉ đọc cấu hình qua `config()` ([[Coding - Chia lớp và phần dùng chung#Cấu hình]]).
- `naming-convention` với `selector: 'default'` chặn cả tên thuộc tính lấy từ API (`created_at`) → chỉ áp cho biến / hàm / kiểu của mình như cấu hình ở trên.

## Nguồn

- [PHP-FIG — PER Coding Style](https://www.php-fig.org/per/coding-style/), [PSR-1](https://www.php-fig.org/psr/psr-1/)
- [PEP 8](https://peps.python.org/pep-0008/)
- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- [typescript-eslint — naming-convention](https://typescript-eslint.io/rules/naming-convention/)
- [ESLint — Rules](https://eslint.org/docs/latest/rules/)
- [Ruff — Settings](https://docs.astral.sh/ruff/settings/)
- [Laravel Pint](https://laravel.com/docs/pint)
