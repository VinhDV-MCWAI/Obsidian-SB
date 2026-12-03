---
chu_de: review-ma-nguon-thiet-ke-dat-ten-comment
cap_nhat: 2026-12-03
---
# Review mã nguồn - Thiết kế, đặt tên và comment

## Mô tả

**Tác dụng:** code đặt đúng chỗ, dùng lại thứ đã có, không trùng logic, không quá phức tạp, tên rõ nghĩa, comment có ích. Máy đo được ngưỡng (độ dài, độ phức tạp, khối code trùng, kiểu đặt tên). Phần còn lại là phán đoán của AI và người.

**Dùng khi:** thêm / sửa code, script, cấu hình. Quy ước viết code chi tiết (cách đặt tên, thứ tự import, ngưỡng): [[Coding - Quy ước viết code]]; chia lớp, phần dùng chung: [[Coding - Chia lớp và phần dùng chung]]; dự án có quy ước riêng thì theo dự án.

## Quy ước

- Báo lỗi theo [[Review quy trình - Checklist và báo cáo#Quy tắc ghi]]: không báo theo sở thích.
- Code mới giống code xung quanh: cách đặt tên, cấu trúc, cách xử lý.

## Checklist

### Thiết kế

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Code nằm đúng lớp: validate ở biên, nghiệp vụ ở lớp nghiệp vụ, truy vấn ở lớp dữ liệu, lớp nhận request mỏng | Mọi | AI review | Có căn cứ | Review AI | Thêm / sửa code |
| Dùng lại phần chung đã có (validate, xử lý lỗi, thông báo, hằng số, helper), không viết lại | Mọi | AI review: tìm trong repo thứ cùng việc | Có căn cứ | Review AI | Thêm hàm / class mới |
| Không có cách đơn giản hơn mà vẫn đủ yêu cầu | Mọi | AI review đề xuất, người quyết | Có căn cứ | Review PR | Thêm / sửa code |
| Không có số / chuỗi "ma thuật": dùng hằng số, enum, key thông báo | Mọi | Công cụ hỗ trợ: `@typescript-eslint/no-magic-numbers`, SonarQube; AI cho chuỗi | Cần xem cảnh báo | Review AI | Thêm / sửa code |
| Phạm vi truy cập hẹp nhất đủ dùng (private / protected / không export) | Mọi | AI review; knip báo export không ai dùng | Có căn cứ | Review AI | Thêm hàm / class / export |

### Trùng lặp và độ phức tạp

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có khối code chép lặp | Mọi | Công cụ hỗ trợ: SonarQube (duplications), jscpd | Cần xem cảnh báo | CI; sớm: lúc gõ (SonarQube for IDE) | Thêm / sửa code |
| Không có logic trùng khác chữ: cùng một quy tắc nghiệp vụ viết ở hai nơi | Mọi | AI review: tìm hàm cùng việc, cùng điều kiện | Có căn cứ | Review AI | Thêm quy tắc, điều kiện nghiệp vụ |
| Gộp code trùng chỉ khi **cùng ý nghĩa**; không tạo lớp chung khi mới có một chỗ dùng | Mọi | AI review | Có căn cứ | Review AI | Tạo helper / lớp chung |
| Hàm / file không vượt ngưỡng độ dài, độ lồng, độ phức tạp của dự án | Mọi | Tự động: ESLint `complexity`, `max-depth`, `max-lines-per-function`; Ruff `C901`; SonarQube (cognitive complexity) | Chắc chắn | CI | Thêm / sửa code |
| Hàm / class / file làm một việc | Mọi | AI review | Có căn cứ | Review AI | Thêm / sửa code |

### Đặt tên

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Đúng kiểu viết tên của dự án (camelCase, PascalCase, snake_case…) | Mọi | Tự động: `@typescript-eslint/naming-convention`, Ruff `N` | Chắc chắn | CI | Tên mới |
| Tên nói đúng làm gì / là gì; một khái niệm dùng một tên trong cả dự án | Mọi | AI review | Có căn cứ | Review AI | Tên mới, đổi tên |

### Comment

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Comment nói **vì sao**; không lặp lại điều code đã rõ, không mô tả hành vi cũ | Mọi | AI review | Có căn cứ | Review AI | Comment mới / code có comment bị sửa |
| Hàm public có mô tả tham số, giá trị trả về, lỗi ném ra, khi công nghệ hoặc dự án yêu cầu (JSDoc, docstring, PHPDoc) | Thư viện, API; dự án có quy ước | Tự động: eslint-plugin-jsdoc, Ruff `D` | Chắc chắn khi đã bật luật | CI | Thêm / sửa hàm public |
| TODO có lý do và mã việc | Mọi | Tự động: Ruff `TD`; ESLint `no-warning-comments` (báo mọi TODO) | Cần xem cảnh báo | CI | Có TODO mới |

## Bẫy

- Tách hàm chỉ để qua ngưỡng độ dài → nhiều hàm nhỏ khó theo dõi hơn. Ngưỡng là tín hiệu để xem lại, không phải luật tuyệt đối.
- Gộp hai đoạn giống nhau về chữ nhưng khác ý nghĩa → sau này sửa cho một chỗ làm hỏng chỗ kia.

## Công cụ

- SonarQube for IDE / SonarQube Cloud, jscpd (`npx jscpd src`).
- ESLint (`complexity`, `max-depth`, `max-lines-per-function`, `no-warning-comments`), typescript-eslint (`naming-convention`, `no-magic-numbers`), eslint-plugin-jsdoc.
- Ruff (`C901`, `N`, `D`, `TD`).

## Nguồn

- [Google Engineering Practices — What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- [SonarSource — Cognitive Complexity](https://www.sonarsource.com/resources/cognitive-complexity/)
- [jscpd](https://github.com/kucherenko/jscpd)
