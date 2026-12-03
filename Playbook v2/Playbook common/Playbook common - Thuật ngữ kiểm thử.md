---
chu_de: playbook-common-thuat-ngu-kiem-thu
cap_nhat: 2026-12-04
---
# Playbook common - Thuật ngữ kiểm thử

## Mô tả

**Tác dụng:** bảng tra nghĩa thuật ngữ kiểm thử dùng ở cả [[Test]] và [[Review]]: mức test, loại test, kỹ thuật chọn ca, đo chất lượng test. Mỗi thuật ngữ một câu định nghĩa; nội dung chi tiết nằm ở cột *Chi tiết ở*.

**Dùng khi:** gặp từ chưa rõ khi đọc hoặc viết phần Test, Review.

## Quy ước

- Tên tiếng Anh giữ nguyên khi đó là cách gọi phổ biến; tên tiếng Việt dùng trong Playbook ghi ở cột đầu. Theo cách gọi của ISTQB Glossary.
- Thuật ngữ mới gặp → thêm vào đúng nhóm, giữ thứ tự chữ cái trong nhóm.
- Cột *Chi tiết ở* link tới mục giải thích kỹ nhất. Mục đó đổi tên / chuyển chỗ → sửa link ở đây.

### Mức test

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Mức test (test level) | Nhóm hoạt động test theo phạm vi của thứ được kiểm: từ một hàm tới cả hệ thống | [[Test - Chiến lược và mức kiểm thử#Các mức test]] |
| Smoke test | Vài kiểm tra nhanh xem phần chính có chạy không, thường làm ngay sau deploy | [[Deploy - Quy trình triển khai#3. Smoke test]] |
| Test đầu-cuối (E2E) | Test đi hết một luồng như người dùng thật, qua giao diện tới DB | [[Test - Chiến lược và mức kiểm thử#Các mức test]] |
| Test đơn vị (unit test) | Test một hàm / class / module tách riêng, không DB, không mạng | [[Test - Chiến lược và mức kiểm thử#Các mức test]] |
| Test hợp đồng (contract test) | Test kiểm hai bên vẫn khớp hợp đồng dữ liệu, thường do bên dùng định nghĩa (Pact) | [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]] |
| Test tích hợp (integration test) | Test code chạy cùng thứ thật nó dùng: DB, hàng đợi, framework, hai dịch vụ | [[Test - Chiến lược và mức kiểm thử#Các mức test]] |

### Loại và cách kiểm

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Kiểm thử hồi quy (regression testing) | Kiểm lại phần không đổi để chắc thay đổi mới không làm hỏng nó | [[Review đúng chức năng - Yêu cầu và luồng#Luồng và nơi gọi]] |
| Kiểm thử khám phá (exploratory testing) | Người vừa dùng thử vừa nghĩ ca mới dựa trên điều vừa thấy, không theo kịch bản viết sẵn | [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| Kiểm thử xác nhận (confirmation testing) | Chạy lại ca từng fail sau khi sửa lỗi, để xác nhận lỗi đã hết | [[Review quy trình - Các bước review#Bước 5. Sửa]] |
| Kiểm tra động (dynamic testing) | Kiểm bằng cách chạy phần mềm rồi xem kết quả | [[Review nền tảng - Phân loại kiểm tra#Cách kiểm]] |
| Kiểm tra tĩnh (static testing) | Kiểm code hoặc tài liệu mà không chạy: phân tích tĩnh và review | [[Review nền tảng - Phân loại kiểm tra#Cách kiểm]] |
| So ảnh chụp (visual regression test) | Test chụp màn hình rồi so với ảnh mẫu đã duyệt, báo khi giao diện đổi | [[Test - Test đầu-cuối và trình duyệt#So ảnh chụp]] |
| Snapshot test | Test so kết quả với bản đã lưu trước; dễ bị chấp nhận thay đổi mà không đọc | [[Review danh mục - Test#Test kiểm đúng]] |

### Ca kiểm

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Bảng quyết định (decision table) | Kỹ thuật chọn ca: bảng tổ hợp điều kiện × kết quả, mỗi cột là một ca | [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| Ca kiểm (test case) | Điều kiện trước, thao tác, kết quả mong đợi đo được của một lần kiểm | [[Test - Ca kiểm cho một việc#Một ca kiểm]] |
| Chuyển trạng thái (state transition) | Kỹ thuật chọn ca theo các trạng thái của đối tượng và chuyển đổi được / không được phép | [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| Đoán lỗi (error guessing) | Kỹ thuật chọn ca dựa trên lỗi hay gặp ở loại chức năng đó | [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| Giá trị biên (boundary value analysis) | Kỹ thuật chọn ca tại biên và ngay ngoài biên của một khoảng | [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| Phân vùng tương đương (equivalence partitioning) | Kỹ thuật chia đầu vào thành nhóm được xử lý giống nhau, mỗi nhóm thử một giá trị | [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| Tiêu chí chấp nhận (acceptance criteria) | Điều kiện của yêu cầu mà thay đổi phải thoả, ghi trong ticket / tài liệu tính năng | [[Test - Ca kiểm cho một việc#Nguồn của ca kiểm]] |

### Dữ liệu và giả lập

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Fake | Bản thay chạy được nhưng đơn giản, ví dụ mail lưu vào bộ nhớ thay vì gửi (`Mail::fake`) | [[Test - Giả lập dịch vụ ngoài#Chọn cách giả lập]] |
| Fixture, factory | Dữ liệu hoặc hàm tạo dữ liệu dựng sẵn cho test | [[Test - Dữ liệu test#Dữ liệu của mỗi test]] |
| Máy chủ giả (mock server) | Tiến trình riêng trả phản hồi định sẵn thay dịch vụ thật, ví dụ WireMock, Moto | [[Test - Giả lập dịch vụ ngoài#Chọn cách giả lập]] |
| Mock | Đối tượng giả thay phần ở ngoài, ghi lại lời gọi để test kiểm | [[Test - Giả lập dịch vụ ngoài#Chọn cách giả lập]] |
| Test double | Tên chung cho mọi thứ thay thứ thật trong test: fake, stub, mock, máy chủ giả | [[Test - Giả lập dịch vụ ngoài#Chọn cách giả lập]] |

### Chạy test

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Chia máy (sharding) | Chia bộ test cho nhiều máy chạy cùng lúc, mỗi máy một phần, gộp báo cáo sau | [[Test - Chạy test ở máy và CI#Chạy song song và chia máy]] |
| Thứ tự ngẫu nhiên (random order) | Chạy test theo thứ tự xáo trộn để lộ test phụ thuộc nhau; seed cho phép chạy lại đúng thứ tự đó | [[Test - Chạy test ở máy và CI#Thứ tự ngẫu nhiên]] |
| Trace | Bản ghi một lần chạy test đầu-cuối: từng bước, ảnh DOM, request mạng, log | [[Test - Test đầu-cuối và trình duyệt#Viết test]] |

### Đo chất lượng test

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Độ phủ (coverage) | Tỉ lệ dòng / nhánh code được test chạy tới; không cho biết test có kiểm đúng hay không | [[Test - Chiến lược và mức kiểm thử#Độ phủ và mutation testing]] |
| Độ phủ phần thay đổi (patch coverage) | Độ phủ chỉ tính trên các dòng PR thêm / sửa | [[Test - Chiến lược và mức kiểm thử#Độ phủ và mutation testing]] |
| Mutation testing | Công cụ cố ý sửa nhỏ code (đổi `<` thành `<=`, bỏ một dòng) rồi chạy test; test vẫn qua nghĩa là test chưa kiểm tới chỗ đó | [[Test - Chiến lược và mức kiểm thử#Độ phủ và mutation testing]] |
| Test chập chờn (flaky test) | Test lúc qua lúc fail với cùng code | [[Test - Chạy test ở máy và CI#Test chập chờn]] |

## Nguồn

- [ISTQB — Glossary](https://glossary.istqb.org/)
