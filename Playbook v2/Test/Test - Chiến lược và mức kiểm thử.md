---
chu_de: test-chien-luoc
cap_nhat: 2026-12-04
---
# Test - Chiến lược và mức kiểm thử

## Mô tả

**Tác dụng:** mỗi phần code được test ở đúng mức, để bộ test chạy nhanh, ổn định và bắt được lỗi thật. Biết thứ gì không cần test và độ phủ dùng để làm gì.

**Dùng khi:** thiết lập test cho dự án; quyết định một thay đổi cần test ở mức nào; bàn về độ phủ, mutation testing. Thuật ngữ: [[Playbook common - Thuật ngữ kiểm thử]]. Soi test đã viết có đúng không: [[Review danh mục - Test]].

## Quy ước

### Các mức test

| Mức | Kiểm gì | Chạy với | Bắt được lỗi |
|---|---|---|---|
| Đơn vị | Một hàm / class / module chứa logic | Không DB, không mạng, không file; thời gian và số ngẫu nhiên được cố định | Tính sai, rẽ nhánh sai, ca biên |
| Tích hợp | Code của mình chạy cùng thứ thật nó dùng: DB, hàng đợi, cache, framework (route, middleware, validate, quyền) | DB thật cùng loại và phiên bản với production; dịch vụ ngoài được giả lập | Truy vấn sai, lệch migration, thiếu quyền, sai validate, sai khung phản hồi |
| Hợp đồng | Hai bên (giao diện ↔ API, dịch vụ ↔ dịch vụ) vẫn khớp định dạng dữ liệu | Hợp đồng / đặc tả, không cần chạy cả hai bên | Đổi tên / kiểu trường làm bên kia hỏng |
| Đầu-cuối | Một luồng người dùng, từ giao diện tới DB | App chạy đủ các phần, trình duyệt thật | Lỗi ghép nối giữa các phần, cấu hình, luồng chính hỏng |
| Smoke | Vài kiểm tra cho thấy phần chính còn chạy | Môi trường vừa deploy | Deploy hỏng, thiếu cấu hình |

Cách kiểm hợp đồng: [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]]. Smoke sau deploy: [[Deploy - Quy trình triển khai#3. Smoke test]].

### Chọn mức theo việc của code

Không ép một tỉ lệ cố định giữa các mức (kim tự tháp, testing trophy). Mỗi hành vi test ở **mức thấp nhất mà vẫn bắt được lỗi của nó**:

| Code / thay đổi | Mức chính |
|---|---|
| Logic thuần: tính tiền, quy tắc nghiệp vụ, chuyển đổi, parse | Đơn vị, nhiều ca biên |
| Endpoint, controller, handler | Tích hợp: gọi HTTP vào app, DB thật. Đổi khung phản hồi mà bên khác dùng → thêm hợp đồng |
| Truy vấn, repository, migration | Tích hợp với DB thật |
| Xác thực, phân quyền | Tích hợp: từng vai trò, có quyền / không quyền / chưa đăng nhập |
| Gọi dịch vụ ngoài (API, mail, S3) | Tích hợp với dịch vụ giả lập: thành công, lỗi, chậm |
| Việc nền, lịch chạy | Tích hợp: chạy job ngay trong test, không qua hàng đợi thật |
| Component giao diện có logic (form, trạng thái tải / rỗng / lỗi) | Component test (Vitest + Testing Library) |
| Luồng chính: đăng nhập, thanh toán, tạo – sửa – xoá đối tượng chính | Đầu-cuối: ca thành công và 1–2 ca lỗi quan trọng; ca biên để ở mức thấp hơn |
| Hành vi trình duyệt: tải lại, back / forward, nhiều tab, mất mạng | Đầu-cuối |
| Thư viện dùng chung | Đơn vị cho API public; ví dụ trong tài liệu chạy như test |
| Hạ tầng (IaC, workflow) | Không viết test ứng dụng; kiểm bằng validate / plan: [[Review danh mục - Hạ tầng và triển khai]] |

### Nguyên tắc

- **Test hành vi nhìn thấy từ ngoài**: đầu vào → đầu ra, dữ liệu đã lưu, sự kiện / mail phát ra. Không test chi tiết bên trong (hàm private, thứ tự gọi nội bộ). Refactor không đổi hành vi thì không phải sửa test.
- **Một hành vi test ở một mức.** Không lặp cùng ca ở đơn vị, tích hợp và đầu-cuối; mức cao chỉ kiểm phần ghép nối mà mức thấp không thấy.
- **Ca kiểm lấy từ yêu cầu**, không suy ra từ code vừa viết: [[Test - Ca kiểm cho một việc]].
- **Test đi cùng code trong cùng PR** ([[Git - Pull request#Quy ước]]). Sửa lỗi: viết test tái hiện lỗi, thấy fail, rồi mới sửa.
- Test đơn vị và tích hợp chạy được ở máy dev bằng một lệnh, không cần mạng ngoài, không cần tài khoản thật.
- **Không test**: hành vi của framework / thư viện (getter / setter thuần, khai báo route, ORM tự lưu), code sinh tự động, hằng số. Test phần code của mình dùng chúng.

### Độ phủ và mutation testing

- Độ phủ cho biết **dòng / nhánh nào chưa test chạy tới**, không cho biết test có kiểm đúng không. Dùng để tìm chỗ thiếu, không làm mục tiêu.
- Đo **độ phủ phần thay đổi** (patch coverage) trên PR, tính theo nhánh, **chỉ cảnh báo**, không chặn merge.
- Không đặt ngưỡng độ phủ của cả dự án làm điều kiện merge.
- Mutation testing cho biết test có bắt được lỗi không. Tốn thời gian, nên chạy định kỳ cho module quan trọng (tiền, quyền), không chạy mỗi PR.
- Cấu hình đo và báo trên CI: [[Test - Chạy test ở máy và CI#Báo cáo và độ phủ trên CI]].

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Mức test dự án dùng | Đơn vị + tích hợp; thêm đầu-cuối cho luồng chính khi có giao diện | Thư viện: chỉ đơn vị. API không có giao diện: không đầu-cuối trình duyệt | Bản ghi thiết lập |
| Tỉ lệ giữa các mức | Không ép; chọn theo [[#Chọn mức theo việc của code]] | Nhóm muốn quy định cứng, ví dụ mỗi endpoint ít nhất một test tích hợp | Quy ước nhóm |
| DB của test tích hợp | DB thật, cùng loại và phiên bản production | Không chạy được container → ghi rõ rủi ro. Không thay PostgreSQL / MySQL bằng SQLite | Repo |
| So ảnh chụp giao diện | Không | Giao diện là sản phẩm chính, có design system | Repo |
| Test hợp đồng | Không; đặc tả OpenAPI + sinh kiểu là đủ | Nhiều nhóm / dịch vụ phát hành độc lập → Pact | Repo |
| Độ phủ phần thay đổi | Đo theo nhánh, mục tiêu 80%, chỉ cảnh báo | Nhóm muốn chặn → chỉ chặn ở thư mục quan trọng (tiền, quyền) | Repo, CI |
| Ngưỡng độ phủ cả dự án | Không đặt | Hợp đồng với khách yêu cầu một con số | Repo, CI |
| Mutation testing | Định kỳ cho module tiền / quyền | Thư viện dùng rộng → chạy trên phần thay đổi mỗi PR. Dự án nhỏ → không chạy | CI |

## Bẫy

- Test "tích hợp" mà mock DB → truy vấn sai vẫn qua.
- SQLite thay PostgreSQL / MySQL: khác kiểu dữ liệu, so sánh chuỗi, khoá, JSON, cú pháp upsert → test qua, production lỗi.
- Đưa mọi ca biên lên đầu-cuối → bộ test chậm, chập chờn, dần bị tắt.
- Test bám chi tiết bên trong → refactor nào cũng phải sửa hàng loạt test, người sửa bắt đầu chỉnh test cho qua thay vì xem lỗi.
- Ngưỡng độ phủ làm điều kiện merge → test không có assert, viết chỉ để chạy qua dòng.
- Test đọc cấu hình kiểu dev (đọc `.env` trực tiếp) trong khi production nạp từ cache cấu hình / image build sẵn → lỗi cấu hình chỉ lộ khi deploy. Cấu hình quan trọng phải được kiểm đúng cách production nạp nó (ví dụ sau `php artisan config:cache`, trong image production).

## Công cụ

| Ngôn ngữ | Đơn vị / tích hợp | Độ phủ | Mutation testing |
|---|---|---|---|
| JS / TS | Vitest (Jest ở dự án cũ); Testing Library cho component | `@vitest/coverage-v8` | Stryker |
| PHP | PHPUnit / Pest | PCOV hoặc Xdebug | Infection |
| Python | pytest (pytest-django với Django) | pytest-cov | mutmut |

- Đầu-cuối: Playwright. Hợp đồng: Pact.
- Độ phủ phần thay đổi: diff-cover; Codecov patch status với `informational: true` (luôn đạt, chỉ báo số).

## Nguồn

- [ISTQB — Certified Tester Foundation Level v4.0](https://www.istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) (Test Levels & Test Types)
- [ISTQB — Glossary](https://glossary.istqb.org/)
- [Martin Fowler — The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Kent C. Dodds — The Testing Trophy and Testing Classifications](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications)
- [Codecov — Status Checks](https://docs.codecov.com/docs/commit-status)
