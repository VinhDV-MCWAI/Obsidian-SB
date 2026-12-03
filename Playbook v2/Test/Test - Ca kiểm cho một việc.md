---
chu_de: test-ca-kiem
cap_nhat: 2026-12-04
---
# Test - Ca kiểm cho một việc

## Mô tả

**Tác dụng:** từ yêu cầu của một việc ra danh sách ca kiểm đủ và không thừa, trước khi viết test. Mỗi ca biết kiểm ở mức nào, tự động hay làm tay, có cần xác nhận trước khi chạy không.

**Dùng khi:** bắt đầu một việc có thay đổi hành vi; sửa lỗi; AI lập plan cho một việc. Chọn mức test cho từng ca: [[Test - Chiến lược và mức kiểm thử#Chọn mức theo việc của code]].

## Quy ước

### Nguồn của ca kiểm

1. **Tiêu chí chấp nhận** của việc: mỗi tiêu chí ít nhất một ca. Thiếu tiêu chí → hỏi người yêu cầu ([[Review đúng chức năng - Yêu cầu và luồng#Quy ước]]).
2. **Kỹ thuật chọn ca** ([[#Kỹ thuật chọn ca]]) cho từng đầu vào, quy tắc, trạng thái.
3. **Danh mục review**: chọn nhóm theo thay đổi ([[Review quy trình - Các bước review#Bước 3. Lập checklist]]); dòng nào ghi "Chắc chắn khi có test" là một ca cần test.
4. **Lỗi đã gặp** ở chỗ này (issue, sự cố) → ca hồi quy.

Mỗi hành vi có đủ bốn loại ca: thành công; đầu vào sai hoặc không tồn tại; chưa đăng nhập / không có quyền / bản ghi của người khác; phần phụ thuộc lỗi (DB, dịch vụ ngoài). Với API: 2xx; 422 cho từng nhóm luật validate, 404 cho id không có hoặc sai dạng; 401, 403; lỗi phụ thuộc trả đúng mã đã quy ước.

### Kỹ thuật chọn ca

| Kỹ thuật | Dùng khi | Cách chọn ca | Ví dụ |
|---|---|---|---|
| Phân vùng tương đương | Đầu vào chia được thành nhóm được xử lý giống nhau | Một giá trị đại diện cho mỗi vùng hợp lệ và mỗi vùng không hợp lệ | Tuổi hợp lệ 18–60: 30, 10, 70, chữ "abc" |
| Giá trị biên | Đầu vào có khoảng, độ dài, số lượng | Giá trị tại biên và ngay ngoài biên; rủi ro cao thì thêm giá trị ngay trong biên | 17, 18, 60, 61. Độ dài 0, 1, tối đa, tối đa + 1. Danh sách 0, 1, nhiều phần tử, trang cuối |
| Bảng quyết định | Kết quả phụ thuộc tổ hợp nhiều điều kiện | Bảng điều kiện × kết quả; mỗi cột (luật) là một ca; gộp các cột cho cùng kết quả | Giảm giá theo hạng thành viên × có mã giảm × đơn đủ mức tối thiểu |
| Chuyển trạng thái | Đối tượng có trạng thái, chỉ một số chuyển đổi được phép | Mỗi chuyển hợp lệ một ca; thêm ca cho chuyển không hợp lệ phải bị chặn | Đơn hàng nháp → đã đặt → đã giao; huỷ đơn đã giao phải bị chặn |
| Đoán lỗi | Sau các kỹ thuật trên | Liệt kê lỗi hay gặp ở loại chức năng này | Bấm hai lần, id của người khác, múi giờ, Unicode, giá trị null |
| Kiểm thử khám phá | Giao diện, luồng mới, sau khi test tự động đã qua | Người dùng thử theo một mục tiêu, có giới hạn thời gian, ghi lại điều thấy | 30 phút thử luồng thanh toán trên điện thoại |

Giá trị lạ cần thử cho từng loại đầu vào (số, chuỗi, ngày giờ, tiền, Unicode): [[Review đúng chức năng - Nhập liệu và trường hợp biên]].

### Một ca kiểm

- Ghi đủ: điều kiện trước (dữ liệu, vai trò), thao tác, kết quả mong đợi, mức test, tự động hay tay.
- Kết quả mong đợi phải đo được: giá trị, mã trạng thái, bản ghi trong DB, thông báo cụ thể. Không ghi "hiển thị đúng", "chạy bình thường".
- Ca làm tay chỉ khi không tự động được hoặc tự động tốn hơn lợi (giao diện nhìn có đẹp không, kiểm thử khám phá, thiết bị thật). Ca tay ghi kết quả và ảnh chụp vào mô tả PR.

### Ca cần xác nhận trước khi chạy

AI phải hỏi và chờ đồng ý trước khi chạy ca:

- Gửi mail / tin nhắn / webhook tới người thật; gọi API tính phí; thanh toán thật. Sandbox của nhà cung cấp thì không cần hỏi.
- Ghi vào môi trường dùng chung (`dev`, `stg`) làm đổi dữ liệu người khác đang dùng.
- Test tải, quét bảo mật chủ động vào môi trường không phải của mình.
- Xoá / làm lại DB không phải DB test.
- Chạy lâu hoặc tốn nhiều phút CI (bộ đầu-cuối đầy đủ trên nhiều trình duyệt, mutation testing cả dự án).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Nơi để kế hoạch test | Trong plan của việc; bảng ca kèm kết quả vào mục *Đã kiểm tra* của mô tả PR ([[Git - Pull request#Mẫu mô tả PR]]) | Nhóm QA quản lý ca kiểm bằng công cụ riêng → PR link tới ca | Quy ước nhóm |
| Việc lớn có kế hoạch test được duyệt trước khi viết code | Có, với việc nhiều tiêu chí hoặc chạm tiền / quyền / dữ liệu | Việc nhỏ một hành vi → ghi ca thẳng vào PR | Quy ước nhóm |
| Danh sách ca cần xác nhận trước khi chạy | Như [[#Ca cần xác nhận trước khi chạy]] | Dự án có thêm thao tác tốn kém / có tác dụng phụ → bổ sung | Quy tắc dự án cho AI |

## Cách dùng

### Lập kế hoạch test

1. Đọc tiêu chí chấp nhận; ghi hành vi đổi: trước làm gì → giờ làm gì → luồng nào có thể hỏng.
2. Với mỗi hành vi, lấy ca từ bốn nguồn ở [[#Nguồn của ca kiểm]]; dùng kỹ thuật phù hợp.
3. Gán mức test cho từng ca; gộp ca trùng.
4. Đánh dấu ca làm tay, ca cần xác nhận trước khi chạy.
5. Ghi theo [[#Mẫu kế hoạch test]]. AI trình bày kế hoạch để xác nhận rồi mới viết test.
6. Viết test trước hoặc cùng code. Sửa lỗi: test tái hiện lỗi phải fail trước khi sửa.
7. Chạy, điền cột *Kết quả*; đưa bảng vào mô tả PR.

### Mẫu kế hoạch test

```markdown
## Kế hoạch test — <tên việc>

Tiêu chí chấp nhận: <link ticket / tài liệu>
Hành vi đổi: <trước → giờ>. Luồng có thể hỏng: <…>

| Ca | Điều kiện trước | Thao tác | Mong đợi | Mức | Cách | Kết quả |
|---|---|---|---|---|---|---|
| C1 | | | | Đơn vị / Tích hợp / Đầu-cuối | Tự động / Tay | ✅ / ❌ / chưa chạy |

Cần xác nhận trước khi chạy: <ca, lý do>
Không test: <điều gì, vì sao>
```

## Bẫy

- Ca suy ra từ code vừa viết → test xác nhận đúng điều code đang làm, kể cả khi code hiểu sai yêu cầu.
- Chỉ có ca thành công; ca lỗi, ca không quyền bị bỏ vì "chưa nghĩ tới".
- Bảng quyết định không gộp cột → số ca bùng nổ, người viết bỏ dở giữa chừng.
- Chỉ kiểm "có kết quả" → sắp xếp sai, trả nhầm bản ghi vẫn qua. Ca tìm kiếm / sắp xếp cần ít nhất hai bản ghi cạnh tranh và kiểm đúng thứ tự, đúng id.
- Ngày thử đều ≤ 12 → nhầm ngày với tháng không lộ. Dùng ngày 13–31.

## Nguồn

- [ISTQB — Certified Tester Foundation Level v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) (Test Analysis & Design: Black-Box, White-Box, Experience Based Test Techniques, Collaboration Based Test Approaches)
- [ISTQB — Glossary](https://glossary.istqb.org/)
