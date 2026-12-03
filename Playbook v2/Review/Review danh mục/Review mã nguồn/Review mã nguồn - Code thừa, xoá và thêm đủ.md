---
chu_de: review-ma-nguon-code-thua-xoa-them-du
cap_nhat: 2026-12-03
---
# Review mã nguồn - Code thừa, xoá và thêm đủ

## Mô tả

**Tác dụng:** không còn thứ khai báo mà không dùng (import, biến, export, file, thư viện, asset); thứ bị xoá hết dấu vết; thứ mới thêm có ở đủ nơi cần đăng ký; không còn rác (code bị comment bỏ, lệnh in debug, file tạm).

**Dùng khi:** mọi thay đổi; đặc biệt khi xoá, đổi tên, thêm route / quyền / việc nền / key.

## Quy ước

- Máy tìm được thứ thừa khi nó được tham chiếu bằng code (import, gọi hàm).
- Review soi tham chiếu **bằng chuỗi** mà máy không thấy: route, key đa ngôn ngữ, tên class CSS, tên quyền, tên cấu hình, tên sự kiện. Phải tìm trong cả repo, kể cả test, cấu hình và tài liệu.

## Checklist

### Code thừa

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có import, biến, tham số khai báo mà không dùng | Mọi | Tự động: ESLint `no-unused-vars` / `@typescript-eslint/no-unused-vars`, Ruff `F401` `F841`, PHPStan | Chắc chắn | CI; sớm: lúc gõ, `pre-commit` | Mọi code |
| Không có export, file, thư viện không ai dùng; không dùng thư viện chưa khai báo | Web, Extension, API, Thư viện (JS / TS) | Công cụ hỗ trợ: knip | Cần xem cảnh báo (file nạp động, entry khai báo ngoài code bị báo sai) | CI | Thêm / xoá file, export, dependency |
| Python, PHP: code / thư viện không dùng | API, Service, Thư viện | Công cụ hỗ trợ: vulture (Python), composer-unused (PHP) | Cần xem cảnh báo | CI | Như trên |
| Asset, style, key đa ngôn ngữ, folder không còn dùng | Web, Extension | AI review: tìm theo chuỗi | Có căn cứ | Review AI | Xoá / đổi giao diện |
| Không còn code bị comment bỏ, file tạm, dữ liệu thử | Mọi | Công cụ hỗ trợ: SonarQube (code bị comment), Ruff `ERA001`; AI đọc diff | Cần xem cảnh báo | Review AI | Mọi thay đổi |
| Không còn lệnh in debug (`console.log`, `print`, `var_dump`, `dd`) | Mọi | Tự động: ESLint `no-console`, Ruff `T20`, PHP_CodeSniffer `Generic.PHP.ForbiddenFunctions` | Chắc chắn khi đã bật luật | CI | Mọi code |

### Xoá đủ

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Thứ bị xoá / đổi tên không còn được nhắc tới trong code, test, cấu hình, tài liệu | Mọi | AI review: `git grep "<tên cũ>"` cả repo | Có căn cứ | Review AI | Xoá / đổi tên |
| Thứ chỉ phần bị xoá dùng (helper, style, key, ảnh, thư viện) đã xoá theo | Mọi | knip + AI review | Có căn cứ | Review AI | Xoá tính năng / component |

### Thêm đủ

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Thứ mới đã đăng ký ở mọi nơi cần: route, menu, quyền, migration, việc nền / lịch chạy, key đa ngôn ngữ | Mọi | AI review: so với một thứ cùng loại đã có, xem nó được đăng ký ở đâu | Có căn cứ | Review AI | Thêm route, quyền, job, trang |

## Bẫy

- Xoá export mà knip báo không dùng, nhưng nó được nạp bằng tên động hoặc dùng ở repo khác → hỏng lúc chạy. Kiểm trước khi xoá; khai báo entry cho knip.
- Đổi tên key / route bằng tìm-thay trong IDE → bỏ sót chỗ tham chiếu bằng chuỗi ghép (`'order.' + status`).

## Công cụ

- knip (`npx knip`), vulture, composer-unused.
- ESLint, Ruff, PHPStan, PHP_CodeSniffer, SonarQube.
- `git grep` để tìm theo chuỗi trong cả repo.

## Nguồn

- [Knip](https://knip.dev/)
- [vulture](https://github.com/jendrikseipp/vulture)
- [composer-unused](https://github.com/composer-unused/composer-unused)
