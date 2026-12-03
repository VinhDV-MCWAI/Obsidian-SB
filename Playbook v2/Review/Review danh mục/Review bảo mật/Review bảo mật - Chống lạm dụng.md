---
chu_de: review-bao-mat-chong-lam-dung
cap_nhat: 2026-12-03
---
# Review bảo mật - Chống lạm dụng

## Mô tả

**Tác dụng:** hệ thống không bị dùng sai cách ở quy mô lớn: đoán mật khẩu, spam đăng ký / mail / SMS, gọi dồn API tốn tài nguyên, lặp luồng nghiệp vụ (mã giảm giá, bình chọn, đặt chỗ), gửi dữ liệu khổng lồ làm treo server. Tương ứng mục tiêu thụ tài nguyên không giới hạn và luồng nghiệp vụ nhạy cảm trong OWASP API Security Top 10.

**Dùng khi:** thay đổi chạm tới đăng nhập, đăng ký, quên mật khẩu, gửi mail / SMS, API tốn tài nguyên, tìm kiếm, luồng mua / đặt / khuyến mãi, tham số kích thước.

## Quy ước

- Nghĩ như người lạm dụng: gọi lặp nhiều lần bằng script, không qua giao diện.
- Rate limit đặt ở server hoặc gateway, theo người dùng **và** IP, đếm theo nguồn tin cậy (không tin header client tự đặt).

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Hành động dễ bị lạm dụng có rate limit theo người dùng và IP: đăng nhập, đăng ký, quên mật khẩu, gửi mail / SMS, API tốn tài nguyên | API | Test; AI review cấu hình | Chắc chắn khi có test | CI | Các hành động đó |
| Rate limit không chặn nhầm người dùng thật: giới hạn hợp lý, nhiều người dùng chung IP (văn phòng), trả `429` kèm `Retry-After`, thông báo rõ | API, Web | AI review; kiểm thử thủ công | Có căn cứ | Review AI | Cấu hình rate limit |
| Có giới hạn kích thước: body request, file, số phần tử, cỡ trang tối đa, độ sâu JSON / GraphQL | API | AI review cấu hình; test | Có căn cứ | Review AI | API mới, tham số danh sách |
| Luồng nghiệp vụ nhạy cảm (mua, đặt chỗ, mã giảm giá, bình chọn, mời bạn) chống chạy tự động / lặp: khoá idempotency, giới hạn số lần, captcha khi cần | API | AI review | Cần người | Review PR | Các luồng đó |
| Xử lý nặng theo tham số người dùng có giới hạn và thời hạn (khoảng ngày rất dài, regex do người dùng nhập, xuất dữ liệu lớn) | API, Service | AI review; Công cụ hỗ trợ: CodeQL (ReDoS) | Có căn cứ | Review AI | Tham số khoảng, regex, xuất |

API danh sách không giới hạn, tải cả bảng: [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]].

## Bẫy

- Rate limit theo `X-Forwarded-For` client gửi lên → đổi header là vượt.
- Rate limit chỉ ở một instance trong khi chạy nhiều instance → giới hạn thật nhân lên theo số instance. Dùng bộ đếm chung (Redis, gateway).

## Nguồn

- [OWASP API Security Top 10 — 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) (API4 Unrestricted Resource Consumption, API6 Unrestricted Access to Sensitive Business Flows)
- [OWASP — Denial of Service Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html)
- [MDN — 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429)
