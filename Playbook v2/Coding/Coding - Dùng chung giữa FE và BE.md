---
chu_de: coding-dung-chung-fe-be
cap_nhat: 2026-12-04
---
# Coding - Dùng chung giữa FE và BE

## Mô tả

**Tác dụng:** giá trị có nghĩa nghiệp vụ (enum, giới hạn, câu thông báo, kiểu dữ liệu API) có **một nơi định nghĩa**; phía còn lại sinh ra từ đó. Hết cảnh form cho 50 ký tự mà server chặn ở 30, hay server thêm trạng thái mới mà giao diện hiện trống.

**Dùng khi:** thêm hằng số, enum, thông báo; thêm / đổi API mà client dùng; dựng dự án có giao diện riêng gọi API. Review soi hai đầu có khớp không ở [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]].

## Quy ước

### Hằng số và enum

Không viết thẳng giá trị có nghĩa nghiệp vụ trong logic (`'max:30'`, `status == 2`, `'admin'`). Mỗi giá trị một nơi định nghĩa:

| Thứ | Đặt ở | Ví dụ |
|---|---|---|
| Tập giá trị cố định | Enum | Trạng thái đơn hàng, vai trò hệ thống |
| Giới hạn nghiệp vụ | Hằng số theo cụm tính năng, không gom hết vào một file chung | `USER_NAME_MAX = 50` trong hằng của cụm người dùng |
| Khác nhau theo môi trường | Cấu hình ([[Coding - Chia lớp và phần dùng chung#Cấu hình]]) | URL dịch vụ, bật / tắt kiểm MX |
| Câu hiển thị | Khoá thông báo + file ngôn ngữ | `validation.required`, `user.email_taken` |
| Bí mật | Kho bí mật ([[Deploy - Cấu hình và bí mật]]) | Không bao giờ trong code |

Enum:
- Lưu DB bằng giá trị ổn định (số hoặc chuỗi ngắn), không bằng nhãn hiển thị. Nhãn lấy qua khoá ngôn ngữ (`enum.order_status.paid`).
- Không xoá / đổi giá trị đã có dữ liệu.
- `switch` / `match` trên enum có nhánh mặc định báo lỗi, hoặc để type check bắt thiếu nhánh (TS `never`, PHP `match` không có `default` sẽ ném lỗi khi gặp giá trị lạ).

### Thông báo và đa ngôn ngữ

- Server trả **mã + tham số**, không chỉ câu chữ: `{ "code": "validation.max", "params": { "max": 50 } }`. Giao diện dịch theo ngôn ngữ người dùng.
- Một mã một câu. Không ghép chuỗi để tạo câu (khó dịch), dùng tham số.
- Câu có tên trường dùng tên hiển thị (`Email`), không tên cột (`email_address`).
- Câu nói **chuyện gì** + **làm gì tiếp**: "Email đã được dùng. Hãy đăng nhập hoặc dùng email khác." Không đổ lỗi người dùng, không thuật ngữ kỹ thuật.

### Sinh từ đặc tả API

**Một nguồn**, các bên còn lại **sinh** ra; file sinh ra không sửa tay.

| Cách | Nguồn | Hợp khi |
|---|---|---|
| Server làm nguồn (mặc định) | Code server → công cụ sinh đặc tả OpenAPI → client sinh kiểu | Một server, nhóm nhỏ. Luật chạy thật ở server nên đặc tả không lệch code |
| Đặc tả làm nguồn | File OpenAPI viết tay → sinh cho mọi bên | Nhiều nhóm / nhiều server, hoặc thiết kế API trước khi code |
| Gói JSON chung tự định nghĩa | `shared/*.json` → script sinh code cho từng bên | Chỉ cho thứ không đi qua API: chuỗi ngôn ngữ dùng chung, app di động |

Dùng chung tới đâu:

| Mức | Dùng chung | Khi |
|---|---|---|
| 1 | Kiểu request / response | Mọi dự án có client riêng |
| 2 | + Enum, giới hạn đơn giản | Nhiều form, enum hay đổi (> ~10 enum) |
| 3 | + Schema validate cho form sinh từ đặc tả, mở rộng thêm luật riêng của form | > ~10 form |
| 4 | Ngôn ngữ luật validate tự chế cho mọi bên | **Không làm**: tốn công dựng và bảo trì hơn lợi |

- Chỉ sinh **dữ liệu thuần** (kiểu, enum, giới hạn). Luật cần DB / mạng / so nhiều trường viết tay ở bên cần nó; server luôn kiểm lại toàn bộ ([[Coding - Validate]]).
- File sinh ra có dòng đầu "Sinh tự động từ … — không sửa tay", nằm trong thư mục `generated/`, được commit.
- CI sinh lại và báo lỗi nếu khác bản đã commit.
- Giá trị buộc phải chép tay (không sinh được): ghi nguồn ngay cạnh và có test so hai bên.
- FE và BE cùng ngôn ngữ (Node + TS): đặt hằng, enum, schema, khoá thông báo trong một gói dùng chung, import thẳng, không cần sinh.

### Ngày giờ và tiền

- Server lưu UTC, trả ISO 8601 có múi giờ; giao diện hiển thị theo múi giờ / vùng của người dùng.
- Tiền: số nguyên theo đơn vị nhỏ nhất hoặc decimal cố định, không số thực; kèm mã tiền tệ khi có nhiều loại.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Nguồn của hợp đồng API | Server làm nguồn | Nhiều nhóm / server, hoặc thiết kế API trước → đặc tả làm nguồn | Repo |
| Mức dùng chung | 1; lên 2, 3 theo bảng mức | Dự án không có client riêng (server render) → không cần | Repo |
| Commit file sinh ra | Có (dễ đọc, dễ review) | Nhóm muốn repo gọn → không commit, sinh lúc build | Repo, `.gitignore` |
| Server trả mã thông báo + tham số | Có | Dự án một ngôn ngữ, server render → trả câu đã dịch | Khung phản hồi lỗi |
| Thư viện đa ngôn ngữ | Của framework (Laravel `lang/`, vue-i18n, i18next, gettext) | — | Repo |

## Thiết lập

Sinh đặc tả từ server:

| Server | Công cụ | Lệnh xuất file |
|---|---|---|
| Laravel | Scramble | `php artisan scramble:export` |
| Django REST framework | drf-spectacular | `python manage.py spectacular --file openapi.yaml` |
| FastAPI | Có sẵn | Ghi `app.openapi()` ra file bằng script |

Sinh cho client TS:

- Chỉ kiểu (mức 1): `npx openapi-typescript openapi.json -o src/shared/generated/api.d.ts`.
- Client + schema zod (mức 3): orval hoặc `@hey-api/openapi-ts` (plugin zod).

Script và bước CI, trích:

```json
"scripts": { "gen:api": "openapi-typescript openapi.json -o src/shared/generated/api.d.ts" }
```

```yaml
- run: npm run gen:api && git diff --exit-code -- src/shared/generated
```

Mở rộng schema sinh ra cho form (mức 3):

```ts
import { z } from 'zod';
import { StoreUserRequestSchema } from '@/shared/generated/schemas';

export const createUserForm = StoreUserRequestSchema
  .extend({ password_confirmation: z.string() })
  .refine(v => v.password === v.password_confirmation, {
    path: ['password_confirmation'], message: 'validation.confirmed',
  });
```

Lệnh Scramble và tên plugin zod của `@hey-api/openapi-ts` **chưa chạy thử**; đối chiếu tài liệu bản đang dùng.

## Bẫy

- Hai hằng số cùng ý nghĩa khác giá trị (giới hạn email 254 ở một nơi, 30 ở nơi khác) → form cho qua, server từ chối.
- Luật validate viết thẳng `max:30` trong khi đã có hằng số cùng nghĩa.
- Đặc tả sinh từ code thiếu phản hồi lỗi (403, 404, 429) và luật viết bằng đối tượng luật riêng → khai báo bổ sung bằng annotation / attribute của công cụ sinh.
- Kiểu lỗi khai báo tay ở client khác hẳn khung lỗi thật → người sau hiểu sai.
- Đổi khung lỗi (thêm mã thông báo) là đổi hợp đồng API → mọi màn hình đọc lỗi phải sửa theo; làm từ đầu dự án rẻ hơn.

## Nguồn

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Scramble](https://scramble.dedoc.co/)
- [drf-spectacular](https://drf-spectacular.readthedocs.io/)
- [openapi-typescript](https://openapi-ts.dev/)
- [Hey API — openapi-ts](https://heyapi.dev/)
- [orval](https://orval.dev/)
