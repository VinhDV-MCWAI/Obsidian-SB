---
chu_de: review-test
cap_nhat: 2026-12-02
---
# Review - Test

## Mô tả

**Tác dụng:** test chạy qua là việc của máy. Review kiểm **test viết có đúng không**: có kiểm đúng hành vi đã đổi, có bắt được lỗi khi code sai.

**Dùng khi:** thay đổi hành vi; thêm / sửa test ([[Review - Quy trình#Các mặt cần soi]]). Chiến lược và mức kiểm thử thuộc phần Test của Playbook v2 (viết sau).

## Quy ước

- Thay đổi hành vi phải có test **chứng minh hành vi mới** và **chặn lỗi quay lại**.
- Kịch bản cần có test lấy từ [[Review - Đúng nghiệp vụ và trường hợp biên]].

## Checklist

- [ ] Hành vi mới / đã đổi có test ở đúng mức (đơn vị / tích hợp / đầu-cuối).
- [ ] Bỏ thay đổi đi thì test fail (test thật sự kiểm thay đổi).
- [ ] Sửa lỗi có test tái hiện đúng lỗi đó.
- [ ] Có ca biên, ca lỗi, ca không có quyền, không chỉ ca vui.
- [ ] Assert kiểm kết quả có ý nghĩa, không chỉ "không lỗi" hay snapshot rất lớn.
- [ ] Mock chỉ phần ở ngoài (dịch vụ ngoài, thời gian, ngẫu nhiên), không mock chính thứ đang kiểm.
- [ ] Factory / fixture tạo dữ liệu hợp lệ theo nghiệp vụ.
- [ ] Test độc lập: không phụ thuộc thứ tự chạy, giờ hệ thống, mạng ngoài, dữ liệu dev.
- [ ] Tên test nói hành vi được kiểm.
- [ ] Không còn test bị bỏ qua / chạy riêng (`skip`, `only`) nếu lint chưa chặn.

