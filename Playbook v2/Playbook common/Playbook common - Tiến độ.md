---
loai: tien-do
cap_nhat: 2026-12-04
---
# Playbook common - Tiến độ

## Mô tả

Playbook mới, viết lại dần từ `Playbook/` cũ và ghi chú cá nhân. Bản cũ giữ nguyên để đối chiếu, dọn sau. Cách viết: [[Playbook common - Quy ước viết]]. Nhật ký từng bước của các phần đã xong nằm trong lịch sử git, không ghi ở đây.

Ký hiệu: ✅ xong · 🔄 đang làm · ⬜ chưa làm.

## Trạng thái các phần

| Phần | Trạng thái | Ghi chú |
|---|---|---|
| [[Git]] | ✅ 2026-12-02 | |
| [[Review]] | ✅ 2026-12-03 | Viết lại thành sách: nền tảng, áp dụng, danh mục (14 nhóm), quy trình, thuật ngữ |
| [[Deploy]] | ✅ 2026-12-03 | |
| [[Test]] | 🔄 bước 3 xong, chờ duyệt | [[#Phần test]] |
| Công cụ AI | ⬜ | Ý ở [[#Công cụ AI]] |
| Coding | ⬜ | Ý ở [[#Coding]] |
| Vận hành | ⬜ | Theo dõi lâu dài, cảnh báo, xử lý và báo cáo sự cố. Chưa có ý |

## Phần test

🔄 Kế hoạch đã duyệt 2026-12-04. Bước 1 ✅ (commit `fb600c4`). Bước 2 ✅ (commit `9402947`). Bước 3 xong, chờ duyệt.

Phạm vi: **viết và chạy test** — chọn mức test, lập ca kiểm cho một việc, dữ liệu test, giả lập dịch vụ ngoài, test đầu-cuối, chạy ở máy và CI.

Đã có ở nơi khác, ở đây chỉ link tới:
- Soi test viết đúng chưa: [[Review danh mục - Test]]. Bỏ câu "phần Test viết sau", link sang phần mới.
- Ca cần kiểm theo từng mặt (biên, đồng thời, trình duyệt, dịch vụ ngoài lỗi…): các nhóm của [[Review danh mục]]. Phần Test nói **cách viết** test cho các ca đó, không chép lại danh sách.
- Job `check` của CI, hook pre-push: [[Git - CI#Nội dung CI]], [[Git - Hook local]].
- Smoke test sau deploy: [[Deploy - Quy trình triển khai#3. Smoke test]]. Sandbox Moto / Mailpit: [[Deploy - Môi trường và sandbox#Sandbox]].

### Đã chốt

1. **Phần thường, không làm sách**: khoảng 6 file nối tiếp, như [[Deploy]].
2. **Thuật ngữ kiểm thử ở [[Playbook common - Thuật ngữ kiểm thử]]**, vì Test không được tham chiếu common của Review ([[Playbook common - Quy ước viết#Không trùng lặp và nội dung chung]]).
3. **Không ép một mô hình tỉ lệ test** (kim tự tháp / testing trophy). Chọn mức theo việc của code: logic thuần → đơn vị; qua DB / API → tích hợp; luồng người dùng → đầu-cuối. Tỉ lệ để ở *Tuỳ chọn áp dụng*.
4. **Test tích hợp dùng DB thật cùng loại với production** (service của CI / Testcontainers), không thay bằng SQLite trong bộ nhớ.
5. **Độ phủ phần thay đổi chỉ cảnh báo**, không chặn merge. Ngưỡng là tuỳ chọn.
6. Viết đủ cho JS / TS (Vitest, Playwright), PHP (PHPUnit / Pest), Python (pytest). Khác biệt hệ điều hành nếu có thì để trong file, chưa tạo `Test common/`.

### Các bước

Mỗi bước 2–3 file, chờ xác nhận rồi mới làm bước sau. Mỗi file research tài liệu chính thức trước khi ghi lệnh / cấu hình.

| Bước | File | Phạm vi | Trạng thái |
|---|---|---|---|
| 1 | [[Test]] (bản đồ) | Bảng link các file; thêm dòng vào [[Playbook v2]] | ✅ chờ duyệt |
| 1 | [[Playbook common - Thuật ngữ kiểm thử]] | Chuyển nhóm thuật ngữ từ Review common, thêm từ mới của phần Test; sửa link ở Review | ✅ chờ duyệt |
| 1 | [[Test - Chiến lược và mức kiểm thử]] | Mức test (đơn vị, tích hợp, đầu-cuối, hợp đồng, smoke) và việc của từng mức; chọn mức theo thay đổi và hồ sơ dự án; test trước khi sửa lỗi; không test gì; độ phủ, mutation testing; tuỳ chọn tỉ lệ, ngưỡng | ✅ chờ duyệt |
| 1 | [[Test - Ca kiểm cho một việc]] | Từ yêu cầu ra ca kiểm: phân vùng tương đương, giá trị biên, bảng quyết định, chuyển trạng thái; ca lỗi, không quyền; lấy ca từ [[Review danh mục]]; test tốn kém / có tác dụng phụ xin xác nhận; mẫu kế hoạch test | ✅ chờ duyệt |
| 2 | [[Test - Dữ liệu test]] | Factory, fixture, seed riêng cho test; DB test (service CI, Testcontainers, rollback giao dịch / làm sạch); test độc lập, chạy song song; cố định thời gian, ngẫu nhiên | ✅ chờ duyệt |
| 2 | [[Test - Giả lập dịch vụ ngoài]] | Mock / stub / fake / máy chủ giả: chọn khi nào; MSW, WireMock, Moto, Mailpit, Toxiproxy; giả lập lỗi, chậm, dữ liệu bất thường; webhook; không mock thứ đang kiểm | ✅ chờ duyệt |
| 3 | [[Test - Test đầu-cuối và trình duyệt]] | Playwright: cấu trúc, locator, đăng nhập dùng lại, trace khi fail; ca trình duyệt (tải lại, đóng tab, back / forward, URL sâu, mất mạng, nhiều tab); nhiều trình duyệt; so ảnh chụp | ✅ chờ duyệt |
| 3 | [[Test - Chạy test ở máy và CI]] | Script `test` / phần bị ảnh hưởng; chạy song song, chia shard, thứ tự ngẫu nhiên; báo cáo, độ phủ trên CI; test chập chờn (ghi nhận, cách ly, sửa) | ✅ chờ duyệt |
| 4 | Rà soát | Link gãy; trùng với Review / Git / Deploy; sửa [[Review danh mục - Test]]; thêm phần vào [[Playbook v2]] | ⬜ |

Ghi chú bước 1 (2026-12-04):
- Chuyển 18 thuật ngữ từ [[Review common - Thuật ngữ]] (nhóm cũ "Kiểm tra và kiểm thử" đổi tên thành *Kiểm tra*, còn lint, type, SAST…). Thêm: mức test, ca kiểm, 5 kỹ thuật chọn ca, độ phủ phần thay đổi.
- Bỏ trùng: định nghĩa phân vùng tương đương / giá trị biên ở [[Review đúng chức năng - Nhập liệu và trường hợp biên]] thay bằng link sang [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]].
- Việc để bước sau: thuật ngữ Mock, Fixture, Test chập chờn đang trỏ về Review → trỏ sang file Test ở bước 2, 3; [[Test - Chiến lược và mức kiểm thử#Độ phủ và mutation testing]] link sang file chạy test ở CI khi viết xong (bước 3, nơi đặt cấu hình độ phủ).

Ghi chú bước 2 (2026-12-04):
- Thuật ngữ: Mock, Fixture trỏ sang file Test; thêm Fake, Máy chủ giả, Test double.
- Không viết lại ở Test: điều code phải làm với dịch vụ ngoài (timeout, thử lại, webhook) giữ ở [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]]; compose Moto / Mailpit giữ ở [[Deploy - Môi trường và sandbox#compose.sandbox.yaml]]; kiểm seed giữ ở [[Review dữ liệu - Migration và seeder#Seeder]].
- Đã đối chiếu tài liệu: `Http::fake` / `preventStrayRequests` / `failedConnection` / `sequence`, Laravel `--parallel` (`_test_N`), Moto `mock_aws` + cổng 5000, Testcontainers Node, Vitest `setSystemTime`, MSW `setupServer` / `use` / `resetHandlers` / `HttpResponse.error`.

Ghi chú bước 3 (2026-12-04):
- Chuyển cấu hình projects của Playwright từ [[Review danh mục - Trình duyệt và thiết bị]] sang [[Test - Test đầu-cuối và trình duyệt#playwright.config.ts]]; Review chỉ còn browserslist + link.
- Sửa nơi khác: [[Git - Hook local#2. lefthook.yml]] pre-push gọi `test:changed`; [[Git - CI#Nội dung CI]] thêm job `e2e`; [[Test - Chiến lược và mức kiểm thử#Độ phủ và mutation testing]] link sang cấu hình CI.
- Thuật ngữ: thêm nhóm *Chạy test* (chia máy, thứ tự ngẫu nhiên, trace); So ảnh chụp, Test chập chờn trỏ sang file Test.
- Quyết định trong file (chờ duyệt): CI chạy lại test fail 1 lần để phát hiện test chập chờn; test chập chờn → issue + `test.fixme`, sửa trong một sprint; PR chạy Chromium, hằng đêm đủ trình duyệt; diff-cover ghi vào tóm tắt job thay vì dịch vụ ngoài.
- Đã đối chiếu tài liệu: cấu hình Playwright (`forbidOnly`, `retries`, `trace`, `webServer`, setup project + `storageState`, `--shard`, `merge-reports`, `toHaveScreenshot`, `--only-changed`), Vitest `--changed` / `related` / `--sequence.shuffle.files|tests` / `--sequence.seed` / coverage, pytest-randomly, pytest-testmon, diff-cover (đọc lcov), PHPUnit `--order-by=random`. Pest không có `--dirty` → không ghi.

Ý đã có từ ghi chú cũ: chiến lược, mức kiểm thử → bước 1; ca giao diện (reload, đóng tab / trình duyệt, mạng chậm / mất, back / next, vào thẳng URL) → bước 3; giả lập lỗi bên thứ ba (AWS, mail, API: lỗi, chậm, trả dữ liệu bất thường) → bước 2.

## Phần tiếp theo

Ý chờ lên kế hoạch, chép từ ghi chú `Untitled.md` ngày 2026-12-03 và từ các phần đã viết.

### Công cụ AI

Đã có: khảo sát dự án, đề xuất extension ([[Review áp dụng - Chọn kiểm tra cho dự án#Công nghệ, công cụ và extension]]); quy trình áp dụng có xác nhận ([[Playbook common - Áp dụng vào dự án]]); lệnh review ([[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]]). [[Git - AI và git]] link sang khi có.

- **Nguồn cũ cần đối chiếu**: `Công cụ và hook của dự án.md` (kiểm lệch tài liệu, lệnh / kỹ năng của dự án).
- **Lệnh review cho công cụ AI khác Claude Code**: định dạng tương ứng.
- **Tài liệu dự án cho AI**:
  - README + source tree làm bản đồ, link tới tài liệu theo từng việc (nạp ngữ cảnh, code, review, test, commit, cập nhật tài liệu, deploy).
  - AI theo link lấy vừa đủ, lập checklist, ghi kết quả, đánh dấu tiến độ, tổng hợp vấn đề.
- **Thu thập dự án**: gom logic, thông tin dự án thành tài liệu / rule / hook riêng. Xung đột với cái đang có → trình bày thay đổi để xác nhận; cho chọn bỏ, hoặc giữ bản tuỳ chỉnh riêng không commit.
- **Cách làm một việc**:
  1. Tạo plan bằng markdown.
  2. Đọc bản đồ, lấy đúng tài liệu và công cụ cần.
  3. Xác nhận rồi mới làm.
  4. Làm đến đâu đánh dấu tiến độ, ghi vấn đề và sửa đến đó.
  5. Xong thì tự review và dọn.
- Mỗi việc một phiên riêng, nạp đủ ngữ cảnh; chỉ làm trong phạm vi dự án đó.
- Thay đổi gì thì cập nhật thành phần liên quan: tài liệu, hook, test.
- Gặp điều hay → ghi lại để cập nhật Playbook.
- **Quy tắc cho AI**:
  - Kết luận có bằng chứng, không đoán; không hiểu thì hỏi.
  - Không đọc lướt, không bịa.
  - Nói đơn giản, trọng tâm, bằng tiếng Việt.
  - Không làm phức tạp, chọn giải pháp đơn giản nhất.
  - Báo cáo khách quan, đúng phạm vi, nêu nghi vấn và việc chưa làm.

### Coding

- **Quy ước viết code** (chuẩn ở phần này; [[Review mã nguồn - Thiết kế, đặt tên và comment]] chỉ soi):
  - Source tree: thứ tự import, khai báo, export; chia theo nhiệm vụ. Document tree.
  - Đặt tên file, folder, function, biến, hằng, class, interface, enum.
  - Comment ngắn; không mô tả điều code đã rõ hay điều framework / thư viện đã có; một số công nghệ cần comment input / output / return. TODO cho việc quan trọng.
  - Format, encoding, indent, dòng trống cuối file.
  - Phạm vi public / private / protected.
  - Kiểu an toàn, không `any` vô căn cứ.
  - Chia trách nhiệm và độ dài folder / file / class / hàm.
  - Không viết cứng chuỗi, số.
  - Mỗi công nghệ tìm chuẩn riêng, cài tool / extension để báo lỗi ngay khi gõ.
- **Phần dùng chung cần định nghĩa một lần**:
  - Gồm: validate, xử lý lỗi (trang lỗi, thông báo, nội dung, mã, status, log), exception, transaction, xác thực, phân quyền, message, hằng / enum, notification, log, bí mật, env, lưu trữ media, mail, API bên thứ ba, lịch sử thao tác, schema, response, slug.
  - FE và BE cùng công nghệ → dùng chung settings, validate, message, hằng, enum, ngôn ngữ.
- **Kiểm cấu hình khi khởi động**, lớp đọc cấu hình ([[Deploy - Cấu hình và bí mật]] chỉ nêu yêu cầu).
- **Dùng thư viện có sẵn** cho auth, S3, mail, lịch sử thao tác / rollback… thay vì tự viết; hỏi trước xem có được dùng không.
- **Upload file**:
  - Validate format, tên, loại, kích thước, metadata.
  - Lưu với trạng thái chờ; quét virus (dịch vụ / cloud) xong mới cho dùng, không đạt thì khoá.
- **Dọn dữ liệu dở dang** khi mất mạng, đóng tab / trình duyệt, tắt máy:
  - Đặt trạng thái cho file / dữ liệu; job định kỳ kiểm, thử lại hoặc quay lui, dọn rác.
  - Mail cần tìm hiểu riêng.
- **Thao tác lâu ở FE**: có thanh tiến trình / trạng thái đang xử lý; cảnh báo khi reload, đóng tab giữa chừng.
- **Dialog dùng chung**:
  - Header cố định: tiêu đề theo chức năng, nút đóng.
  - Body đổi theo chức năng, cuộn khi dài.
  - Footer cố định, nút theo chức năng.
  - Click ra ngoài thì đóng; có thay đổi chưa lưu thì hỏi xác nhận khi đóng / huỷ.
- **Kiểm địa chỉ ngoài**:
  - Mail: đúng định dạng, tồn tại, còn nhận được; kiểm cả mail gửi lẫn mail nhận.
  - Slack webhook: hợp lệ, tồn tại.
- **Tìm kiếm**:
  - Ưu tiên tìm theo keyword, kèm danh sách từ đồng nghĩa.
  - Ưu tiên trường: title → mô tả ngắn → mô tả → nội dung.
  - Sắp xếp, lọc, giới hạn, phân trang.
- **Xoá mềm / trạng thái không hợp lệ**: truy vấn luôn lọc ra. Cân nhắc partial index chỉ chứa bản ghi hợp lệ để tìm nhanh hơn.
- **Slug URL**: đổi slug làm link đã chia sẻ chết. Các cách xử lý:
  - Lưu lịch sử slug → link cũ redirect sang slug mới. Slug phải duy nhất trên cả bảng hiện tại lẫn bảng lịch sử. Lịch sử phình dần, cần dọn.
  - Link theo id: đơn giản, luôn dùng được, nhưng URL kém thân thiện.
  - Slug + id ở vị trí cố định: lấy id từ URL để truy cập.
  - Slug + id + chữ ký (băm slug + id + khoá bí mật): kiểm chữ ký rồi lấy id. Đổi slug tự do, không cần lưu lịch sử; mỗi request tốn thêm bước kiểm.
- **Văn bản tiếng Nhật**:
  - Loại chữ: hiragana, katakana, kanji, romaji; full-width / half-width.
  - Chuẩn hoá ký tự bằng Unicode NFKC (thống nhất full / half-width, ký hiệu); NFKC không đổi loại chữ.
  - Chuẩn hoá cách viết (hiragana ↔ katakana) làm đổi dữ liệu gốc → chỉ dùng ở cột tìm kiếm.
  - Chuẩn hoá cách đọc kanji cần công cụ phân tích ngữ nghĩa.
  - Lưu nguyên văn người dùng nhập, thêm cột đã chuẩn hoá (thường hoá, bỏ dấu câu, khoảng trắng, icon), cập nhật mỗi khi dữ liệu đổi. Tìm trên cột chuẩn hoá bằng index phù hợp (trigram, GIN).
  - Tìm theo từ cần tách từ (morphological analysis). Tìm theo cách đọc / từ đồng nghĩa tốn công triển khai.
- **SEO, tốc độ trang**:
  - Tự host font, icon thay vì tải từ bên thứ ba (tránh CSS chặn render, phụ thuộc mạng ngoài).
  - Bỏ font, ảnh, code, tính năng thư viện không dùng. Giảm dung lượng media.
  - UI: màu sắc, bố cục dễ nhận biết, quen thuộc.
  - Đổi URL → giữ redirect từ URL cũ, đo lượt truy cập một thời gian rồi mới cân nhắc bỏ.

## Chưa kiểm được, phải thử khi áp dụng lần đầu

Ghi lại để AI nhắc khi áp dụng vào dự án đầu tiên; thử xong thì cập nhật file gốc và xoá dòng ở đây.

| Điểm | File |
|---|---|
| R2 / R3: "Restrict updates" + bypass *For pull requests only* cho team có cho merge PR không | [[Git - Bảo vệ nhánh và quyền#R2 — Chỉ release merge vào main]] |
| Hai ruleset cùng đặt *Allowed merge methods* cho `dev` → kết quả có đúng chỉ còn squash | [[Git - Merge và xung đột#Thiết lập]] |
| Workflow CI mẫu chạy trên GitHub thật (YAML, service DB, `ci-ok`, `pr-title`) | [[Git - CI#Thiết lập]] |
| Cú pháp lefthook khi dùng bản 2.x | [[Git - Hook local#1. Cài lefthook]] |
| Cú pháp `[[allowlists]]` theo bản gitleaks đang dùng | [[Git - Bảo mật và lộ bí mật#2. gitleaks]] |
| `git filter-repo --sensitive-data-removal` có trong bản đang cài | [[Git - Bảo mật và lộ bí mật#Viết lại lịch sử]] |
| Cú pháp chặn lệnh trong cấu hình công cụ AI | [[Git - AI và git#Chặn lệnh bằng cấu hình công cụ AI]] |
| Giá Secret Protection / Code Security cho repo private | [[Git - Bảo mật và lộ bí mật#Tuỳ chọn áp dụng]] |
| Nút *Analyze Changed Files* của SonarQube for IDE (IDE Labs) đã ổn định chưa | [[Review nền tảng - Lớp tích hợp#Quét editor]] |
| Mở file bằng `code -r <file>` có làm SonarQube for IDE quét không; chờ bao lâu thì Claude Code đọc được chẩn đoán | [[Review nền tảng - Lớp tích hợp#Quét editor]] |
| Skill `project-review` chạy đúng các bước trên dự án thật (`$ARGUMENTS`, `argument-hint`) | [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]] |
| ID extension trong bảng khảo sát còn đúng (đặc biệt extension Docker / Container Tools) | [[Review áp dụng - Chọn kiểm tra cho dự án#Công nghệ, công cụ và extension]] |
| Tên 9 đặc tính ISO/IEC 25010:2023 (chưa đọc được bản gốc, đang ghi theo hiểu biết chung) | [[Review nền tảng - Phân loại kiểm tra#Nhóm vấn đề]] |
| Định nghĩa và tên kỹ thuật theo ISTQB CTFL v4.0 (chưa đọc được PDF; trang glossary trả về trống) | [[Playbook common - Thuật ngữ kiểm thử]], [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| MSW: tên tuỳ chọn chặn request không khai báo (2.x `onUnhandledRequest`; tài liệu bản mới ghi `onUnhandledFrame`) và đường import `delay` | [[Test - Giả lập dịch vụ ngoài#Node (MSW + Vitest)]] |
| Đường dẫn API Mailpit (tìm theo người nhận, xoá hộp thư); cổng SMTP 1025 | [[Test - Giả lập dịch vụ ngoài#Mail, file, hàng đợi, AWS]] |
| pytest-django + pytest-xdist tạo DB riêng mỗi worker (trang tài liệu bị chặn) | [[Test - Dữ liệu test#Chạy song song]] |
| Job CI mẫu `e2e` và bước diff-cover chạy trên GitHub thật (`pipx run diff-cover`, `fetch-depth: 0`, `$GITHUB_STEP_SUMMARY`) | [[Test - Chạy test ở máy và CI#Job CI]] |
| Playwright: hộp thoại `beforeunload` bắt được bằng `page.close({ runBeforeUnload: true })`; tên thiết bị `Desktop Safari` | [[Test - Test đầu-cuối và trình duyệt#Ca trình duyệt]] |
| `pytest --cov-branch` / `branch = true` trong `pyproject.toml` | [[Test - Chạy test ở máy và CI#Script]] |
| Bài Fowler (test pyramid), Kent C. Dodds (testing trophy) chưa đọc được (bị chặn); file chỉ dẫn làm nguồn cho ý "không ép tỉ lệ" | [[Test - Chiến lược và mức kiểm thử#Chọn mức theo việc của code]] |
| Từ điển tiếng Việt cho cspell | [[Review mã nguồn - Định dạng và chính tả]] |
| Tên luật lint theo bản công cụ đang dùng: ESLint, Ruff, hadolint, `@vitest/eslint-plugin`, luật cấm `v-html` / `dangerouslySetInnerHTML`, eslint-plugin-i18next / `@intlify/eslint-plugin-vue-i18n`, Stylelint | [[Review mã nguồn - Lint và kiểu]], [[Review danh mục - Tin cậy và vận hành]], [[Review danh mục - Hạ tầng và triển khai]], [[Review danh mục - Test]], [[Review bảo mật - Đầu vào và đầu ra]], [[Review giao diện - Đa ngôn ngữ và văn bản]] |
| Framework đang dùng có tự đổi mã phiên sau đăng nhập không | [[Review bảo mật - Xác thực và phiên]] |
| Lệnh kiểm thiếu migration và linter migration của framework đang dùng | [[Review dữ liệu - Migration và seeder]] |
| Tên RFC của header `Deprecation` (đang chỉ ghi RFC 8594 `Sunset`) | [[Review danh mục - Hợp đồng và tương thích]] |
| `composer install` chỉ cảnh báo khi lockfile lệch → có cần thêm `composer validate` | [[Review bảo mật - Bí mật, cấu hình và thư viện]] |
| Checkov hay Trivy là công cụ quét IaC chính (chọn một để không báo trùng) | [[Review danh mục - Hạ tầng và triển khai#IaC]] |
| Chính sách store extension đọc lại ở thời điểm phát hành (thay đổi thường xuyên) | [[Review danh mục - Extension trình duyệt]] |
| Workflow `deploy.yml` chạy trên GitHub thật: `toJSON(secrets)` + `jq`; lấy bản đang chạy từ Deployments API (lượt deploy lỗi cũng được tính) | [[Deploy - Quy trình triển khai#2. .github/workflows/deploy.yml]] |
| `manual.sh` với `flock` trên Ubuntu (máy viết tài liệu không có `flock`, `jq`) | [[Deploy - Quy trình triển khai#Deploy tay]] |
| `swaks --quit-after AUTH` đăng nhập SMTP mà không gửi mail | [[Deploy - Cấu hình và bí mật#Còn dùng được]] |
| Lệnh Lambda: `publish-version`, canary bằng `--routing-config`, xoá trọng số bằng `{}` | [[Deploy - Kiểu triển khai và quay lui#Lambda version và alias]] |
| `compose.sandbox.yaml` dựng được (Moto, Mailpit; ghim phiên bản image) | [[Deploy - Môi trường và sandbox#compose.sandbox.yaml]] |
| `tf-plan.sh` chạy với Terraform thật: lọc đúng hành động `delete` / tạo lại; `terraform_wrapper: false` | [[Deploy - Hạ tầng bằng Terraform#Script plan]] |

## Đối chiếu Playbook cũ

Nơi nhận ý của từng file cũ, để người dùng đối chiếu rồi dọn `Playbook/`. Ý chưa dùng của `Untitled.md` nằm ở [[#Phần tiếp theo]].

| File cũ | Đưa vào |
|---|---|
| `Mục lục cho AI.md` | [[Playbook v2]] |
| `Playbook.md` (Năm nguyên tắc, Ba lớp tài liệu), `Khởi tạo dự án.md` | [[Playbook common - Áp dụng vào dự án]] |
| `Duy trì Playbook.md` | [[Git]], [[Git - Commit]], [[Playbook common - Quy ước viết#Lịch sử và commit kho]] |
| `Git và quy trình.md`, `Mẫu - Mô tả pull request.md` | Các file của [[Git]] |
| `Công cụ và hook của dự án.md` | [[Git - Hook local]], [[Review nền tảng - Lớp tích hợp#Quét editor]]; phần còn lại chờ [[#Công cụ AI]] |
| `Lệnh kiểm tra và thời điểm chạy.md` | [[Review nền tảng]] |
| `Review code - quy trình.md`, `Review - Chọn kiểm tra theo rủi ro.md`, `Review - Báo cáo phát hiện.md`, các file `Review - <mặt>.md` | [[Review]] |
| `Phát hành và quay lui.md` | [[Git - Tag, phiên bản và release]], [[Deploy]] |
| `Môi trường phát triển và dọn dẹp.md` (Cấu hình) | [[Deploy - Cấu hình và bí mật]] |
