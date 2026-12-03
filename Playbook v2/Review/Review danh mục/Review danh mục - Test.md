---
chu_de: review-danh-muc-test
cap_nhat: 2026-12-03
---
# Review danh mục - Test

## Mô tả

**Tác dụng:** test chạy qua là việc của máy. Nhóm này kiểm **test viết có đúng không**: có kiểm đúng hành vi đã đổi, có bắt được lỗi khi code sai, có chạy ổn định. Test tốt là thứ biến nhiều dòng "Cần người" ở các nhóm khác thành "Chắc chắn khi có test".

**Dùng khi:** thay đổi hành vi; thêm / sửa test, factory, fixture, cấu hình test. Chiến lược và mức kiểm thử thuộc phần Test của Playbook v2 (viết sau). Thuật ngữ mức test: [[Review common - Thuật ngữ#Kiểm tra và kiểm thử]].

## Quy ước

- Thay đổi hành vi phải có test **chứng minh hành vi mới** và **chặn lỗi quay lại**.
- Ca cần có test lấy từ các nhóm khác, nhất là [[Review đúng chức năng]]: dòng nào ghi "Chắc chắn khi có test" mà chưa có test thì liệt kê thành ca thiếu.
- Độ phủ (coverage) chỉ là cảnh báo dòng chưa chạy tới, không chứng minh test kiểm đúng.

## Checklist

### Test chạy và đủ

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Test đơn vị / tích hợp qua (Vitest / Jest, pytest, PHPUnit / Pest) | Mọi | Tự động: pre-push chạy phần bị ảnh hưởng, CI chạy toàn bộ | Chắc chắn | CI; sớm: push | Mọi thay đổi code |
| Test đầu-cuối luồng chính qua (Playwright); smoke sau deploy | Web, API | Tự động: CI; smoke ở [[Deploy - Quy trình triển khai#3. Smoke test]] | Chắc chắn | CI; Sau deploy | Luồng chính |
| Hành vi mới / đã đổi có test ở đúng mức: logic thuần → đơn vị; qua DB / API → tích hợp; luồng người dùng → đầu-cuối | Mọi | AI review: so diff với test thêm / sửa | Có căn cứ | Review AI | Thay đổi hành vi |
| Dòng code mới / đổi được test chạy tới | Mọi | Công cụ hỗ trợ: độ phủ trên phần thay đổi (diff-cover, Codecov patch coverage) | Cần xem cảnh báo | CI | Thay đổi code |
| Sửa lỗi có test tái hiện đúng lỗi đó (fail trước khi sửa) | Mọi | AI review; chạy test trên code cũ | Có căn cứ | Review AI | Sửa lỗi |
| Có ca biên, ca lỗi, ca không có quyền, không chỉ ca thành công | Mọi | AI review đối chiếu [[Review đúng chức năng]] | Có căn cứ | Review AI | Thay đổi hành vi |

### Test kiểm đúng

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Bỏ thay đổi đi thì test fail (test thật sự kiểm thay đổi) | Mọi | AI review; chạy test với code cũ; mutation testing (Stryker, Infection, mutmut) | Chắc chắn khi đã chạy thử / có mutation testing; không thì Có căn cứ | Review AI; Định kỳ | Test mới cho thay đổi |
| Assert kiểm kết quả có ý nghĩa, không chỉ "không lỗi" hay snapshot rất lớn | Mọi | AI review | Có căn cứ | Review AI | Test mới |
| Mock chỉ phần ở ngoài (dịch vụ ngoài, thời gian, ngẫu nhiên), không mock chính thứ đang kiểm | Mọi | AI review | Có căn cứ | Review AI | Test có mock |
| Factory / fixture tạo dữ liệu hợp lệ theo nghiệp vụ | Mọi | AI review | Có căn cứ | Review AI | Factory, fixture |
| Tên test nói hành vi được kiểm | Mọi | AI review | Có căn cứ | Review AI | Test mới |

### Test ổn định

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Test độc lập: không phụ thuộc thứ tự chạy, chạy song song không đụng dữ liệu của nhau | Mọi | Tự động một phần: chạy ngẫu nhiên thứ tự / song song trong CI; AI review | Cần xem cảnh báo | CI; Review AI | Test mới, dữ liệu dùng chung |
| Không phụ thuộc giờ hệ thống, múi giờ, mạng ngoài, dữ liệu máy dev: cố định thời gian (fake timers, `freezegun`, `Carbon::setTestNow`), giả lập mạng | Mọi | AI review | Có căn cứ | Review AI | Test có ngày giờ, gọi mạng |
| Test đầu-cuối chờ theo điều kiện (web-first assertion), không chờ cố định (`waitForTimeout`, `sleep`); tìm phần tử theo vai trò / nhãn / test id, không theo CSS dễ đổi | Web | Tự động một phần: eslint-plugin-playwright; AI review | Cần xem cảnh báo | CI; Review AI | Test đầu-cuối |
| Test chập chờn (lúc qua lúc fail) được ghi nhận và sửa, không che bằng tăng số lần chạy lại | Mọi | Báo cáo test chập chờn của công cụ (Playwright báo *flaky*) | Cần xem cảnh báo | CI; Định kỳ | Cấu hình chạy lại test |
| Không còn test bị bỏ qua / chạy riêng (`skip`, `only`) | Mọi | Tự động: eslint-plugin-jest / `@vitest/eslint-plugin` (`no-focused-tests`, `no-disabled-tests`), Playwright `--forbid-only` trong CI | Chắc chắn | CI; sớm: lúc gõ | File test |

Test hợp đồng giữa hai bên: [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]]. Test với dịch vụ ngoài lỗi / chậm: [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]]. Test nhiều trình duyệt: [[Review danh mục - Trình duyệt và thiết bị]].

## Bẫy

- Test viết cùng lúc với code bởi cùng một người / cùng một AI → test lặp lại cùng hiểu sai với code, vẫn qua.
- Mock luôn thứ đang kiểm → test qua dù code sai.
- Tăng `retries` để CI xanh → lỗi chập chờn thật (đồng thời, thứ tự) bị che.

## Công cụ

- Chạy test: Vitest / Jest, pytest, PHPUnit / Pest, Playwright.
- Độ phủ phần thay đổi: diff-cover, Codecov patch coverage.
- Mutation testing: Stryker (JS / TS), Infection (PHP), mutmut (Python).
- Lint test: eslint-plugin-jest, `@vitest/eslint-plugin`, eslint-plugin-playwright.

## Nguồn

- [ISTQB — Glossary](https://glossary.istqb.org/)
- [Google Testing Blog — Test Flakiness](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- [Playwright — Best Practices](https://playwright.dev/docs/best-practices)
- [Stryker Mutator](https://stryker-mutator.io/)
- [diff-cover](https://github.com/Bachmann1234/diff_cover)
