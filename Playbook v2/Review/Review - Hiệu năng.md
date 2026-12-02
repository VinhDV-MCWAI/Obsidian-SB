---
chu_de: review-hieu-nang
cap_nhat: 2026-12-02
---
# Review - Hiệu năng

## Mô tả

**Tác dụng:** khi đọc diff, tìm chỗ sẽ chậm hoặc tốn tài nguyên khi dữ liệu và số người dùng thật lớn hơn dữ liệu thử; tìm chỗ cache trả dữ liệu cũ.

**Dùng khi:** thay đổi chạm tới truy vấn, vòng lặp, danh sách, cache, gọi mạng, việc nền xử lý nhiều bản ghi, tài nguyên tải về trình duyệt (script, ảnh, font) ([[Review - Quy trình#Các mặt cần soi]]).

## Quy ước

- Nghĩ theo **dữ liệu thật**: số dòng, số người dùng, kích thước file khi sản phẩm đã chạy lâu, không theo dữ liệu thử.
- Có số đo thì báo bằng số (số truy vấn, thời gian, kích thước bundle); không đoán "chắc chậm".
- Không tối ưu sớm: chỉ báo khi có rủi ro thật với dữ liệu thật, hoặc khi vi phạm quy ước có ghi của dự án.

## Checklist

### Truy vấn và xử lý dữ liệu

- [ ] BE · Không truy vấn lặp trong vòng lặp (N+1); nạp sẵn quan hệ khi cần.
- [ ] BE · Cột dùng để lọc / sắp xếp / nối bảng có index; truy vấn mới đã xem kế hoạch chạy (`EXPLAIN`) khi bảng lớn.
- [ ] BE · Danh sách có phân trang / giới hạn; không tải cả bảng vào bộ nhớ.
- [ ] BE · Chỉ lấy cột cần; không `SELECT *` cho bảng có cột lớn.
- [ ] BE · Việc xử lý nhiều bản ghi chạy theo lô (chunk), chạy ở việc nền nếu lâu.
- [ ] Không gọi mạng / API trong vòng lặp khi có cách gọi gộp.

### Cache

- [ ] Khoá cache có phiên bản dữ liệu (ví dụ id + `updated_at`) hoặc bị xoá khi dữ liệu nguồn đổi.
- [ ] Dữ liệu liên quan đổi cũng làm mới cache: bảng con / bảng trung gian đổi thì cập nhật `updated_at` của bản ghi cha, hoặc xoá cache của cha.
- [ ] Có thời hạn (TTL) phù hợp; cache rỗng / hết hạn không làm dồn hàng loạt request vào DB cùng lúc.
- [ ] Cache theo người dùng không bị dùng chung: khoá có định danh người dùng / quyền.
- [ ] FE · File tĩnh có tên kèm mã băm nội dung để trình duyệt tải bản mới khi đổi.

### Trình duyệt

- [ ] FE · Thư viện mới không làm bundle tăng quá mức; trang / component nặng tải khi cần (lazy load).
- [ ] FE · Ảnh có kích thước phù hợp, nén, định dạng hiện đại, tải khi cần; khai báo kích thước để trang không bị nhảy bố cục.
- [ ] FE · Không render lại liên tục (vòng lặp cập nhật state, tính toán nặng mỗi lần render).
- [ ] FE · Ô tìm kiếm / sự kiện cuộn có debounce / throttle; danh sách rất dài có ảo hoá (virtualization).
- [ ] FE · Trang chính không xấu đi về Core Web Vitals (LCP, INP, CLS) so với trước.

## Công cụ

- BE: `EXPLAIN` / `EXPLAIN ANALYZE` của DB; log truy vấn hoặc thanh debug của framework để đếm số truy vấn.
- FE: công cụ phân tích bundle của bundler; Lighthouse / tab Performance của trình duyệt.

## Nguồn

- [web.dev — Core Web Vitals](https://web.dev/articles/vitals)
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
