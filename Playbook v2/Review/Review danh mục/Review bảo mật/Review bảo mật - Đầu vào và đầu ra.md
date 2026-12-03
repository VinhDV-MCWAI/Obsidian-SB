---
chu_de: review-bao-mat-dau-vao-dau-ra
cap_nhat: 2026-12-03
---
# Review bảo mật - Đầu vào và đầu ra

## Mô tả

**Tác dụng:** dữ liệu không tin cậy không bị hiểu thành lệnh: SQL, lệnh hệ thống, template, HTML / script, URL chuyển hướng, URL server gọi ra. Tương ứng chương mã hoá và làm sạch (Encoding and Sanitization) của OWASP ASVS.

**Dùng khi:** thay đổi chạm tới truy vấn, đầu ra HTML, template, lệnh hệ thống, deserialize, chuyển hướng, gọi URL do người dùng đưa, header phản hồi. Quy tắc nghiệp vụ của từng trường (độ dài, định dạng): [[Review đúng chức năng - Nhập liệu và trường hợp biên]].

## Quy ước

- Soi theo **đường đi của dữ liệu không tin cậy**:
  - **Vào từ:** request, header, cookie, file, webhook, hàng đợi, dịch vụ ngoài, dữ liệu đã lưu do người dùng nhập.
  - **Qua:** bước validate nào.
  - **Tới chỗ nguy hiểm nào:** DB, HTML, lệnh hệ thống, đường dẫn file, URL gọi ra, template, deserialize, log.
- Validate ở biên server (danh sách cho phép tốt hơn danh sách cấm). Mã hoá theo đúng ngữ cảnh đầu ra (HTML, thuộc tính, URL, JavaScript, SQL). Hai việc này không thay cho nhau.

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Đầu vào mới được validate ở biên server: kiểu, độ dài, định dạng, danh sách giá trị cho phép | API | AI review; test | Có căn cứ | Review AI | Tham số, trường mới |
| Truy vấn dùng tham số / binding, không ghép chuỗi. Tên cột, chiều sắp xếp lấy từ danh sách cho phép | API, DB | Công cụ hỗ trợ: CodeQL / Semgrep; AI review | Cần xem cảnh báo | CI; Review AI | Truy vấn mới, sắp xếp / lọc động |
| Đầu vào không đi vào lệnh hệ thống, `eval`, template dựng động, deserialize object | API, Service | Công cụ hỗ trợ: CodeQL / Semgrep; AI review | Cần xem cảnh báo | CI; Review AI | Gọi lệnh, template, deserialize |
| Đầu ra HTML được escape; HTML người dùng nhập được lọc theo danh sách cho phép (DOMPurify…) trước khi đưa vào `innerHTML` / `dangerouslySetInnerHTML` / `v-html` | Web, Extension | Tự động một phần: luật lint cấm `v-html` / `dangerouslySetInnerHTML`; CodeQL; AI review | Cần xem cảnh báo | CI; Review AI | Hiển thị dữ liệu người dùng |
| Chuyển hướng theo tham số chỉ tới đích trong danh sách cho phép (chống open redirect) | Web, API | AI review; test | Có căn cứ | Review AI | Tham số `redirect`, `next`, `return_url` |
| Gọi URL do người dùng đưa (webhook, tải ảnh từ link) chặn địa chỉ nội bộ và địa chỉ metadata của cloud (chống SSRF) | API, Service | AI review; test với `127.0.0.1`, `169.254.169.254` | Có căn cứ | Review AI | Gọi URL ngoài theo dữ liệu người dùng |
| Dữ liệu người dùng không làm vỡ header / log (ký tự xuống dòng bị loại) | API | AI review | Có căn cứ | Review AI | Đặt header, ghi log từ đầu vào |

Xuất CSV / Excel có dữ liệu người dùng (CSV injection): [[Review đúng chức năng - Hàng loạt, nhập và xuất file#Xuất file]].

## Bẫy

- Chỉ validate ở client → gọi thẳng API là qua.
- Lọc HTML bằng regex tự viết → bị vượt bằng cách viết khác của cùng thẻ / thuộc tính.
- ORM vẫn có hàm nhận SQL thô (`raw`, `whereRaw`, `query`) → ghép chuỗi ở đó vẫn bị injection.

## Nguồn

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (V1 Encoding and Sanitization, V2 Validation and Business Logic)
- [OWASP — Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
- [OWASP — Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP — Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP — Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
