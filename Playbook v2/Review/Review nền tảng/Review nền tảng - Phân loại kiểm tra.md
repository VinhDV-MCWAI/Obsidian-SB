---
chu_de: review-nen-tang-phan-loai-kiem-tra
cap_nhat: 2026-12-03
---
# Review nền tảng - Phân loại kiểm tra

## Mô tả

**Tác dụng:** mọi kiểm tra trong sách được mô tả bằng cùng 6 thuộc tính. File này định nghĩa từng thuộc tính và các giá trị được dùng. Nhờ vậy có thể lọc: dự án này cần kiểm gì, kiểm bằng cách nào, kết quả tin được tới đâu, chạy ở bước nào.

**Dùng khi:** cần hiểu một dòng trong danh mục kiểm tra nghĩa là gì; thêm kiểm tra mới; chọn kiểm tra cho dự án. Thuật ngữ: [[Review common - Thuật ngữ]].

## Quy ước

### Sáu thuộc tính của một kiểm tra

| Thuộc tính | Trả lời câu hỏi | Giá trị |
|---|---|---|
| Nhóm vấn đề | Kiểm mặt chất lượng nào? | [[#Nhóm vấn đề]] |
| Hồ sơ dự án | Dùng cho loại dự án nào? | [[#Hồ sơ dự án]] |
| Cách kiểm | Ai hoặc cái gì kiểm, đọc code hay chạy thật? | [[#Cách kiểm]] |
| Mức tin cậy | Kết quả đạt thì bước sau còn phải xem lại không? | [[#Mức tin cậy]] |
| Bước chính | Kết quả được tính ở bước nào của vòng đời? | [[Review nền tảng - Vòng đời kiểm tra#Các bước]] |
| Khi thay đổi chạm | Thay đổi chạm vào gì thì mới cần kiểm? | Ghi theo từng kiểm tra, ví dụ "form, route", "migration" |

Một kiểm tra có thể làm được bằng nhiều cách. Danh mục ghi **cách mạnh nhất** (mức tin cậy cao nhất) và cách thay thế khi dự án chưa có công cụ.

### Nhóm vấn đề

Nhóm theo đặc tính chất lượng sản phẩm của ISO/IEC 25010, thêm các nhóm riêng của web. Mỗi nhóm là một phần của chương Danh mục; danh sách cuối cùng chốt khi viết chương đó.

| Nhóm | Soi gì | Đặc tính ISO/IEC 25010 gần nhất |
|---|---|---|
| Mã nguồn | Định dạng, chính tả, lint, kiểu, thiết kế, đặt tên, code thừa, trùng lặp, độ phức tạp, comment, commit | Khả năng bảo trì (maintainability) |
| Đúng chức năng | Đúng / đủ yêu cầu, luồng và nơi gọi, nhập liệu, trường hợp biên, bất đồng bộ, đồng thời | Phù hợp chức năng (functional suitability) |
| Dữ liệu | Migration, seeder, ràng buộc, giao dịch, xoá dữ liệu | Phù hợp chức năng, tin cậy |
| Bảo mật | Xác thực, phân quyền, đầu vào / đầu ra, file, bí mật, chống lạm dụng, cấu hình, thư viện | Bảo mật (security) |
| Hợp đồng và tương thích | API, sự kiện, cấu hình, env, nâng thư viện, client cũ | Tương thích (compatibility) |
| Hiệu năng | Truy vấn, xử lý, cache, tải trang, chịu tải | Hiệu năng (performance efficiency) |
| Tin cậy và vận hành | Xử lý lỗi, dịch vụ ngoài, việc nền, log và theo dõi | Tin cậy (reliability) |
| Trình duyệt và thiết bị | Reload, đóng tab, back / next, nhiều tab, mất mạng; nhiều trình duyệt, hệ điều hành, màn hình | Tương thích, linh hoạt (flexibility) |
| Giao diện | UI, UX, truy cập được (a11y), đa ngôn ngữ | Khả năng tương tác (interaction capability) |
| SEO | Trang công khai được tìm thấy và hiển thị đúng trên công cụ tìm kiếm | Ngoài ISO; theo Google Search Central |
| Extension trình duyệt | Manifest, quyền xin, chính sách của store, vòng đời service worker | Nhiều đặc tính, riêng cho nền tảng extension |
| Hạ tầng và triển khai | Container, workflow CI, IaC, script, môi trường, smoke sau deploy | Linh hoạt, bảo mật |
| Test | Test viết ra có thật sự kiểm đúng hành vi không | Theo ISTQB |
| Tài liệu | README, changelog, tài liệu API, tài liệu khớp code | Khả năng bảo trì, khả năng tương tác |

### Hồ sơ dự án

Nhãn để lọc kiểm tra theo loại dự án. Một dự án thường mang nhiều nhãn (ví dụ web + API + DB). Chương Áp dụng dùng các nhãn này để chọn kiểm tra cho từng dự án.

| Nhãn | Dự án có | Ví dụ |
|---|---|---|
| Mọi | Áp dụng cho mọi dự án có code | Format, bí mật, commit message |
| Web | Giao diện chạy trên trình duyệt | SPA, trang render ở server, landing page |
| Extension | Extension trình duyệt | Extension Chrome / Firefox |
| API | Nhận request từ client hoặc hệ thống khác | REST, GraphQL, webhook nhận vào |
| Service | Xử lý không qua request trực tiếp | Việc nền, hàng đợi, cron, worker |
| DB | Cơ sở dữ liệu do dự án quản lý | Migration, seeder |
| Bên thứ ba | Gọi dịch vụ ngoài | Mail, thanh toán, lưu trữ file, API đối tác |
| Thư viện | Code cho dự án khác dùng | Package xuất bản, CLI |
| Hạ tầng | Cấu hình chạy và triển khai | Dockerfile, workflow CI, Terraform, script máy chủ |

Đổi từ nhãn cũ: FE → Web; BE → API, Service, DB, Bên thứ ba (chọn đúng phần dự án có); DevOps → Hạ tầng. Mobile, desktop: thêm nhãn khi có dự án dùng.

### Cách kiểm

Theo ISTQB, kiểm tra chia làm hai loại:
- **Tĩnh** (static testing): xem xét code hoặc tài liệu mà không chạy, gồm phân tích tĩnh bằng công cụ và review.
- **Động** (dynamic testing): chạy phần mềm rồi xem kết quả.

| Cách kiểm | Tĩnh / động | Ai làm | Kết quả | Ví dụ |
|---|---|---|---|---|
| Tự động | Cả hai | Máy | Đạt / không đạt, không cần người đọc | Format, lint, type check, quét bí mật, test, build, migrate từ đầu |
| Công cụ hỗ trợ | Cả hai | Máy chạy, người / AI đọc | Cảnh báo hoặc số đo, phải phân loại đúng / sai / chấp nhận | SonarQube, Lighthouse, `npm audit`, `terraform plan`, `EXPLAIN` |
| AI review | Tĩnh | AI ở phiên mới | Nhận xét kèm căn cứ, có thể sai | Đọc diff theo checklist: logic, so với yêu cầu, quyền |
| Review thủ công | Tĩnh | Người | Nhận xét, quyết định | Đọc diff, đọc báo cáo AI |
| Kiểm thử thủ công | Động | Người | Quan sát khi chạy thật | Bấm thử giao diện, thử nhiều trình duyệt, thử bằng bàn phím |

Ánh xạ cách gọi quen thuộc: "tự động như extension IDE" → Tự động; "bán tự động như Sonar" → Công cụ hỗ trợ; "thủ công" → Review thủ công hoặc Kiểm thử thủ công.

### Mức tin cậy

Mức tin cậy cho biết **kết quả đạt có cần ai xem lại không**. Đây là cơ sở để mỗi bước của vòng đời gạch bớt việc cho bước sau ([[Review nền tảng - Vòng đời kiểm tra#Gạch bớt sau mỗi bước]]).

| Mức | Nghĩa | Đến từ | Khi đạt |
|---|---|---|---|
| Chắc chắn | Chạy lại vẫn ra cùng kết quả; không cần ai phán | Tự động | Gạch khỏi danh sách. Bước sau không xem, không báo lại |
| Cần xem cảnh báo | Máy có thể báo sai hoặc bỏ sót; người phải phân loại cảnh báo | Công cụ hỗ trợ | Không có cảnh báo mới → gạch. Có cảnh báo → chuyển AI / người phân loại |
| Có căn cứ | AI hoặc người đã kiểm và ghi đủ căn cứ (bảng dưới) | AI review, review / kiểm thử thủ công | Người sau chỉ cần kiểm lại căn cứ, không phải làm lại từ đầu |
| Cần người | Máy và AI không đáng tin cho việc này | — | Bắt buộc người kiểm ([[#Luôn cần người]]) |

Một dòng chỉ được đánh **Có căn cứ** khi ghi đủ các trường sau. Thiếu trường nào thì dòng đó là nghi vấn, không phải đạt.

| Trường | Ghi gì | Ví dụ |
|---|---|---|
| Căn cứ | Lệnh đã chạy, hoặc file:dòng đã đọc | `OrderPolicy.php:42` kiểm `user_id` |
| Phạm vi đã đọc | Những file / luồng đã đọc hết, không đọc lướt | Controller, policy, 3 nơi gọi `updateOrder` |
| Ca đã kiểm | Đầu vào / tình huống đã nghĩ tới hoặc đã chạy | Người khác sửa đơn; đơn đã huỷ; id không tồn tại |
| Tác động | Nơi khác bị ảnh hưởng và đã kiểm chưa | Trang quản trị dùng chung policy: đã kiểm |

Mức của một kiểm tra phụ thuộc vào cách dự án đang làm. Ví dụ "reload giữa form không mất dữ liệu" là Chắc chắn khi đã có test đầu-cuối; chưa có test thì là Cần người.

**Chắc chắn** chỉ có nghĩa điều công cụ kiểm đã đạt, không có nghĩa code đúng:
- Lint đạt nghĩa là đạt các luật đã bật.
- Test chạy qua nghĩa là các test đã có không fail. Test có kiểm đúng hành vi hay không vẫn phải review riêng (nhóm Test).
- Type check đạt nghĩa là đúng kiểu đã khai báo. Kiểu khai báo có khớp dữ liệu thật lúc chạy hay không vẫn phải review.

### Luôn cần người

Những việc AI hay làm sai. Người review tự kiểm, dù AI báo đạt:

- Nghiệp vụ cần hiểu ý người dùng mà tài liệu không ghi.
- Quyền, luồng dữ liệu đi qua nhiều file / dịch vụ.
- Đồng thời, thời gian, múi giờ.
- Giao diện, trải nghiệm: phải nhìn, bấm thật. AI chỉ liệt kê cho người: trang, khu vực, kích cỡ màn hình, ngôn ngữ cần xem.
- Ảnh hưởng ra ngoài repo: client khác, dữ liệu thật, hạ tầng.
- Dòng AI báo đạt mà không có căn cứ; hàm / API AI nhắc tới nhưng repo không có; phần AI chỉ đọc lướt.

## Nguồn

- [ISO/IEC 25010:2023 — Product quality model](https://www.iso.org/standard/78176.html)
- [ISTQB — Certified Tester Foundation Level v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0)
- [ISTQB Glossary](https://glossary.istqb.org/)
