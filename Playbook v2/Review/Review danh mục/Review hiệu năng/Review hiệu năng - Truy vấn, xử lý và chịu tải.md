---
chu_de: review-hieu-nang-truy-van-xu-ly-chiu-tai
cap_nhat: 2026-12-03
---
# Review hiệu năng - Truy vấn, xử lý và chịu tải

## Mô tả

**Tác dụng:** phía server không chậm, không tốn bộ nhớ / kết nối khi dữ liệu và số người dùng thật lớn hơn dữ liệu thử nhiều lần. Gồm truy vấn DB, vòng lặp và gọi mạng, xử lý nhiều bản ghi, và sức chịu tải khi nhiều người dùng cùng lúc.

**Dùng khi:** thay đổi chạm tới truy vấn, quan hệ giữa model, vòng lặp trên dữ liệu, gọi mạng / API, việc nền / script xử lý nhiều bản ghi, đọc / ghi file lớn, luồng có nhiều người dùng cùng lúc.

## Quy ước

- Nghĩ theo **dữ liệu thật**: số dòng, số người dùng, kích thước file khi sản phẩm đã chạy lâu, không theo dữ liệu thử.
- Có số đo thì báo bằng số (số truy vấn, thời gian, bộ nhớ); không đoán "chắc chậm".
- Không tối ưu sớm: chỉ báo khi có rủi ro thật với dữ liệu thật.

## Checklist

### Truy vấn

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không truy vấn lặp trong vòng lặp (N+1); nạp sẵn quan hệ khi cần | API, DB | Tự động khi bật chế độ chặn nạp lười trong test (`Model::preventLazyLoading()` của Laravel, `strict_loading` của Rails); không thì AI review + đếm truy vấn | Chắc chắn khi bật chặn; không thì Có căn cứ | CI; Review AI | Truy vấn có quan hệ, vòng lặp trên model |
| Cột dùng để lọc / sắp xếp / nối bảng có index; truy vấn mới trên bảng lớn đã xem `EXPLAIN` | DB | AI review; `EXPLAIN` trên bản sao dữ liệu | Có căn cứ | Review AI | Truy vấn mới, điều kiện lọc mới |
| Không thêm index thừa (trùng index đã có, cột hiếm khi lọc): mỗi index làm ghi chậm hơn | DB | AI review | Có căn cứ | Review AI | Thêm index |
| Danh sách có phân trang / giới hạn; không tải cả bảng vào bộ nhớ | API, DB | AI review; test với dữ liệu lớn | Có căn cứ | Review AI | API danh sách, truy vấn lấy nhiều dòng |
| Phân trang sâu trên bảng lớn dùng con trỏ (keyset: `WHERE id > ?`) thay `OFFSET` lớn | API, DB | AI review | Có căn cứ | Review AI | Phân trang, cuộn vô hạn, xuất dữ liệu |
| Chỉ lấy cột cần; không `SELECT *` cho bảng có cột lớn (text, JSON, file) | DB | AI review | Có căn cứ | Review AI | Truy vấn mới |
| Đếm / tổng trên bảng lớn không chạy mỗi request (cache, cột đếm sẵn, số gần đúng) | API, DB | AI review | Có căn cứ | Review AI | `COUNT`, tổng hợp |
| Tìm kiếm không dùng `LIKE '%từ%'` trên bảng lớn khi có cách khác (full-text index, công cụ tìm kiếm) | DB | AI review; `EXPLAIN` | Có căn cứ | Review AI | Tìm kiếm |

### Xử lý và gọi mạng

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không gọi mạng / API trong vòng lặp khi có cách gọi gộp; các lệnh gọi độc lập chạy song song có giới hạn số lượng | API, Service, Bên thứ ba | AI review | Có căn cứ | Review AI | Gọi API, vòng lặp |
| Việc nền / script xử lý nhiều bản ghi đọc theo lô (chunk, cursor), không nạp hết vào bộ nhớ; chạy lâu thì đưa ra việc nền | Service, DB | AI review | Có căn cứ | Review AI | Việc nền, script, lệnh dòng lệnh |
| File lớn đọc / ghi theo dòng chảy (stream), không đọc cả file vào bộ nhớ | API, Service | AI review | Có căn cứ | Review AI | Upload, xuất / nhập file |
| Vòng lặp lồng trên danh sách lớn (độ phức tạp n²) đổi sang tra theo khoá (`Map`, `Set`, dictionary) | Mọi | AI review | Có căn cứ | Review AI | Vòng lặp lồng |
| Request của người dùng không chờ việc lâu (gửi mail, tạo file, gọi nhiều API): đưa ra việc nền, trả kết quả sau | API | AI review | Có căn cứ | Review AI | Luồng request có việc lâu |

Thao tác hàng loạt và xuất file lớn của người dùng: [[Review đúng chức năng - Hàng loạt, nhập và xuất file]].

### Chịu tải

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Luồng nóng mới / đổi (trang chủ, đăng nhập, thanh toán, API được gọi nhiều) đã chạy test tải với số người dùng dự kiến | API, Web | Test tải (k6, Locust, JMeter) trên môi trường giống thật | Chắc chắn khi có test và ngưỡng | Định kỳ; Review PR khi đổi luồng nóng | Luồng có nhiều người dùng |
| Kết nối DB / HTTP dùng pool, có giới hạn; không mở kết nối mới mỗi lần gọi | API, Service | AI review | Có căn cứ | Review AI | Kết nối DB, client HTTP |
| Bộ nhớ không tăng mãi khi chạy lâu (cache trong bộ nhớ không giới hạn, mảng / map toàn cục cứ thêm) | API, Service | AI review; theo dõi bộ nhớ sau deploy | Có căn cứ | Review AI; Sau deploy | Biến toàn cục, cache trong bộ nhớ |

Gỡ listener, timer, kết nối khi không dùng: [[Review đúng chức năng - Bất đồng bộ và đồng thời#Bất đồng bộ]]. Giới hạn kích thước request, cỡ trang tối đa: [[Review bảo mật - Chống lạm dụng]].

## Bẫy

- Dữ liệu thử vài chục dòng thì N+1 hay `OFFSET` không thấy chậm; dữ liệu thật vài trăm nghìn dòng mới lộ.
- `EXPLAIN` trên DB trống cho kế hoạch chạy khác hẳn trên dữ liệu thật → xem trên bản sao dữ liệu.
- Chạy song song không giới hạn (`Promise.all` cho hàng nghìn lệnh gọi) → bị bên thứ ba chặn vì gọi quá nhiều, hoặc hết kết nối.

## Công cụ

- `EXPLAIN` / `EXPLAIN ANALYZE`; log truy vấn chậm của DB; `pg_stat_statements` (PostgreSQL).
- Thanh debug / log truy vấn của framework để đếm số truy vấn mỗi request (Laravel Debugbar, Django Debug Toolbar).
- k6, Locust, JMeter: test tải.

## Nguồn

- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Use The Index, Luke — Paging Through Results (keyset)](https://use-the-index-luke.com/no-offset)
- [Laravel — Preventing Lazy Loading](https://laravel.com/docs/eloquent-relationships#preventing-lazy-loading)
- [Grafana k6 — Load testing types](https://grafana.com/docs/k6/latest/testing-guides/test-types/)
