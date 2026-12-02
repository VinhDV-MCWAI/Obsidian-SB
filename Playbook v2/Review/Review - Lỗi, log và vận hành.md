---
chu_de: review-loi-log-van-hanh
cap_nhat: 2026-12-02
---
# Review - Lỗi, log và vận hành

## Mô tả

**Tác dụng:** khi đọc diff, kiểm lỗi được xử lý thật và báo đúng nguồn, log đủ để điều tra sự cố, gọi dịch vụ ngoài / việc nền chịu được khi có sự cố, cấu hình đúng theo môi trường.

**Dùng khi:** thay đổi chạm tới xử lý lỗi, log, việc nền, gọi dịch vụ ngoài, cấu hình theo môi trường ([[Review - Quy trình#Các mặt cần soi]]). Lộ dữ liệu nhạy cảm qua log / lỗi: [[Review - Bảo mật]]. Hiển thị trạng thái lỗi trên giao diện: [[Review - Giao diện]].

## Quy ước

- Tách ba nguồn lỗi: **người dùng** (đầu vào sai, 4xx), **hệ thống mình** (5xx), **dịch vụ ngoài** (502 / 503 / 504, báo tạm thời không dùng được). Lỗi của dịch vụ ngoài không được hiện thành lỗi đầu vào của người dùng.

## Checklist

### Xử lý lỗi

- [ ] Lỗi được xử lý thật hoặc ném lên lớp xử lý chung: không có `catch` rỗng, không bắt rộng chỉ để "chạy được".
- [ ] Tầng dưới lỗi thì tầng trên không trả "thành công".
- [ ] Lỗi dùng cơ chế chung của dự án (loại ngoại lệ, mã lỗi, khung phản hồi); mã trả về đúng nguồn lỗi.
- [ ] Thông báo cho người dùng rõ, đi qua đa ngôn ngữ.

### Dịch vụ ngoài và việc nền

- [ ] Gọi dịch vụ ngoài có thời hạn chờ (timeout).
- [ ] Thử lại có giới hạn số lần, có giãn cách; chỉ thử lại lỗi tạm thời và thao tác lặp lại an toàn.
- [ ] Đã tính tới lúc dịch vụ ngoài lỗi, chậm, trả dữ liệu bất thường.
- [ ] BE · Việc nền chạy lại không làm hai lần một việc (idempotent); thất bại hết lượt thử thì vào hàng lỗi để xử lý sau.

### Log

- [ ] Mức log đúng (lỗi / cảnh báo / thông tin); có ngữ cảnh (mã request, mã bản ghi).
- [ ] Không còn lệnh in debug.

### Cấu hình và môi trường

- [ ] URL, cổng, khoá, đường dẫn đọc qua lớp cấu hình, không viết thẳng trong code.
- [ ] Mỗi môi trường dùng đúng tài nguyên của mình: DB, bucket, hàng đợi, mail của dev / test không trỏ vào production và ngược lại.

