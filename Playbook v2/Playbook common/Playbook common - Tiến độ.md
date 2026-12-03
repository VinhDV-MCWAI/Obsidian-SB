---
loai: tien-do
cap_nhat: 2026-12-04
---
# Playbook common - Tiến độ

## Mô tả

Playbook mới, viết lại dần từ `Playbook/` cũ và ghi chú cá nhân. Bản cũ giữ nguyên để đối chiếu, dọn sau. Cách viết: [[Playbook common - Quy ước viết]]. Nhật ký từng bước của các phần đã xong nằm trong lịch sử git, không ghi ở đây.

Ký hiệu: ✅ xong · 🔄 đang làm · ⏸ tạm dừng · ⬜ chưa làm.

## Trạng thái các phần

| Phần | Trạng thái | Ghi chú |
|---|---|---|
| [[Git]] | ✅ 2026-12-02 | |
| [[Review]] | ✅ 2026-12-03 | Viết lại thành sách: nền tảng, áp dụng, danh mục (14 nhóm), quy trình, thuật ngữ |
| [[Deploy]] | ✅ 2026-12-03 | |
| [[Test]] | ✅ 2026-12-04 | Chiến lược và mức, ca kiểm, dữ liệu test, giả lập dịch vụ ngoài, đầu-cuối, chạy ở máy và CI; thuật ngữ kiểm thử ở [[Playbook common - Thuật ngữ kiểm thử]] |
| [[Công cụ AI]] | ✅ 2026-12-04, đang thử thật | Rút gọn còn 2 file; [[#Thử thật]] |
| Coding | 🔄 lên kế hoạch 2026-12-04, để gộp Playbook cũ | [[#Phần coding]]; ý ở [[#Coding]] |
| Vận hành | ⏸ chờ thử thật | Theo dõi lâu dài, cảnh báo, xử lý và báo cáo sự cố. Ý ở [[#Vận hành]] |
| Gộp Playbook cũ | 🔄 lập checklist 2026-12-04 | [[Playbook common - Gộp Playbook cũ]] |

## Phần công cụ AI

✅ Rút gọn 2026-12-04, còn 2 file: [[Công cụ AI - Quy tắc cho AI]], [[Công cụ AI - Thiết lập dự án cho AI]].

Đã bỏ, vì AI vốn làm được hoặc chưa có bằng chứng cần:
- *Quy trình làm một việc*: phần cần giữ (plan, câu giao việc, báo cáo) đã gộp vào Quy tắc cho AI.
- *Bảo mật và dữ liệu* thành file riêng: phần làm được bằng cấu hình (chặn đọc bí mật) đã ở Thiết lập dự án cho AI.
- *Lệnh, skill và hook*: chỉ viết khi thử thật cho thấy cần.

Chỉ thêm lại khi bảng [[#Thử thật]] cho thấy một lỗi lặp lại mà hai file hiện tại không chặn được.

## Thử thật

Dùng Công cụ AI trên một dự án thật trong 1–2 tuần, từ 2026-12-05. Chưa viết phần mới (Coding, Vận hành) cho đến khi xem lại bảng này.

Mỗi lần AI bịa, làm thiếu, báo sai → thêm một dòng. Cuối đợt: lỗi nào đã có quy tắc mà vẫn lặp → thêm cơ chế (test, hook, cấu hình chặn); quy tắc nào không lần nào cần đến → cân nhắc bỏ.

| Ngày | Việc | Lỗi (bịa / thiếu phạm vi / báo sai / khác) | Đã có quy tắc chặn? | Xử lý (giữ / bỏ / thêm cơ chế) |
|---|---|---|---|---|


## Phần coding

Kế hoạch 2026-12-04, chờ duyệt. Viết để gộp `Playbook/` cũ ([[Playbook common - Gộp Playbook cũ]]) và các ý ở [[#Coding]].

**Phạm vi:** chuẩn và cách làm khi viết code. Phần Review chỉ *soi* những chuẩn này: dòng kiểm đã có ở Review thì Coding link tới, không chép lại. Đích ban đầu ≤ 40% số từ file cũ (~8 nghìn); sau bước 6 chấp nhận cách viết có tuỳ chọn, cấu hình mẫu, bảng thư viện → ước ~18 nghìn từ, vẫn bỏ phần trùng Review.

**Cách viết:**
- Theo [[Playbook common - Quy ước viết]]: bộ tiêu đề chuẩn; có mục *Tuỳ chọn áp dụng* khi có lựa chọn.
- Bảng công cụ / ví dụ theo JS / TS, PHP, Python như phần Test. Ví dụ code chỉ khi chữ không đủ rõ.
- Cú pháp lệnh / cấu hình đối chiếu tài liệu chính thức; không research rộng.

| File | Làm gì | Nhận từ Playbook cũ | Ý ở [[#Coding]] | Không lặp với |
|---|---|---|---|---|
| `Coding.md` | Bản đồ | — | — | — |
| `Coding - Quy ước viết code` | Đặt tên, thứ tự trong file, hàm, comment, kiểu, độ dài, format, phạm vi truy cập | `04/Quy ước viết code` | Quy ước viết code | [[Review mã nguồn - Thiết kế, đặt tên và comment]], [[Review mã nguồn - Định dạng và chính tả]] |
| `Coding - Chia lớp và phần dùng chung` | Lớp server / giao diện, phạm vi thư mục, danh mục thành phần dùng chung BE / FE, lớp cấu hình, dùng thư viện có sẵn | `04/Thiết kế code và chia lớp`, `00/Bản nháp 1` mục 7–8 | Phần dùng chung, kiểm cấu hình khi khởi động, dùng thư viện có sẵn | [[Deploy - Cấu hình và bí mật]] |
| `Coding - Dùng chung giữa FE và BE` | Hằng, enum, thông báo, đa ngôn ngữ; kiểu sinh từ đặc tả; mức dùng chung validate (1–4) | `04/Hằng số, enum, thông báo`, `04/Hợp đồng API giữa các phần` (bảng mức), `00/Bản nháp 1` mục 3–4 | FE và BE cùng công nghệ | [[Review danh mục - Hợp đồng và tương thích]] |
| `Coding - Lỗi, log và phản hồi API` | Khung phản hồi, mã HTTP, phân loại lỗi, giao dịch DB, xử lý phía client; mức log, trường log, đặt tên sự kiện | `04/Giao dịch, lỗi và phản hồi API`, `04/Log và theo dõi`, `00/Bản nháp 1` mục 5–6 | Xử lý lỗi | [[Review danh mục - Tin cậy và vận hành]] |
| `Coding - DB` | Đặt tên bảng / cột / index, ràng buộc, migration, truy vấn | `04/Dữ liệu và DB` (phần còn lại) | Xoá mềm + partial index | [[Review dữ liệu]] |
| `Coding - Validate` | Nguyên tắc, chia việc FE / BE, chuẩn hoá; bảng luật theo loại trường (chữ, email, mật khẩu, số và tiền, ngày giờ, điện thoại / URL / mã, lựa chọn / ID, tham số danh sách, file) | 10 file `05 Validate/` | Kiểm địa chỉ ngoài; chuẩn hoá NFKC | [[Review đúng chức năng - Nhập liệu và trường hợp biên]] |
| `Coding - Giao diện` | Bốn trạng thái vùng dữ liệu, form, bảng, thông báo và hiển thị lỗi, dialog và xác nhận, bố cục / token màu, thao tác lâu | 4 file `06 Giao diện/` | Dialog dùng chung, thao tác lâu ở FE | [[Review giao diện]] |
| `Coding - Thiết kế trước khi làm` | Việc nào cần use case, luồng, ERD, giao diện, API; mỗi loại ghi gì | `02/Thiết kế trước khi làm` | — | [[Công cụ AI - Quy tắc cho AI]] (plan) |
| `Coding giải pháp/Coding giải pháp.md` | Bản đồ | — | — | — |
| `Coding giải pháp - Đăng nhập, phiên và phân quyền` | | `07/Đăng nhập và phiên`, `07/Phân quyền theo vai trò` | Dùng thư viện có sẵn cho auth | [[Review bảo mật - Xác thực và phiên]], [[Review bảo mật - Phân quyền]] |
| `Coding giải pháp - Upload và kho file` | | `07/Upload file và kho file` | Upload: trạng thái chờ, quét virus | [[Review bảo mật - File và upload]] |
| `Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi` | | `07/Thùng rác và xoá`, `07/Nhật ký thay đổi` | Xoá mềm | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu]] |
| `Coding giải pháp - Tìm kiếm` | | `07/Tìm kiếm` | Tìm kiếm, văn bản tiếng Nhật | — |
| `Coding giải pháp - Việc nền và dữ liệu dở dang` | Hàng đợi, thông báo tức thì, dọn dữ liệu khi đứt giữa chừng | `07/Việc nền và thông báo tức thì` | Dọn dữ liệu dở dang | [[Review danh mục - Tin cậy và vận hành#Việc nền và lịch chạy]] |
| `Coding giải pháp - Cache, hiệu năng và dịch vụ ngoài` | | `07/Hiệu năng, cache và dịch vụ ngoài` | — | [[Review hiệu năng]], [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]] |
| `Coding giải pháp - URL và SEO` | Slug, đổi URL, tốc độ tải trang | — | Slug URL; SEO, tốc độ trang | [[Review danh mục - SEO]], [[Review hiệu năng - Tải trang và hiển thị]] |

**Các bước** (mỗi bước chờ duyệt; ghi chi tiết ở [[Playbook common - Gộp Playbook cũ]]):
1. `Coding.md`, Quy ước viết code, Chia lớp và phần dùng chung, Dùng chung giữa FE và BE.
2. Lỗi, log và phản hồi API; DB; Validate.
3. Giao diện; Thiết kế trước khi làm.
4. Bản đồ giải pháp; Đăng nhập, phiên và phân quyền; Upload và kho file; Xoá, thùng rác và nhật ký thay đổi; Tìm kiếm.
5. Việc nền và dữ liệu dở dang; Cache, hiệu năng và dịch vụ ngoài; URL và SEO; rà soát cả phần (link gãy, trùng với Review, số từ).

## Phần tiếp theo

Ý chờ lên kế hoạch, chép từ ghi chú `Untitled.md` ngày 2026-12-03 và từ các phần đã viết.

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

### Vận hành

Chép từ `Playbook/02 Quy trình một việc/Vận hành và sự cố.md` và `04 Chuẩn chung/Log và theo dõi.md` ngày 2026-12-04. Đã có trong v2: health check kiểm phụ thuộc, bẫy health check gọi route cũ ([[Review danh mục - Tin cậy và vận hành]]); sao lưu chưa thử khôi phục ([[Review dữ liệu - Toàn vẹn, xoá và sao lưu]]).

- **Health check**: chuỗi "chỉ bật khi X khoẻ" → một dịch vụ phụ không khoẻ chặn cả hệ thống; cân nhắc dịch vụ nào thật sự phải chờ.
- **Cảnh báo**: báo một lần khi vấn đề mới xuất hiện, một lần khi hết; không báo lặp mỗi phút. Tối thiểu: dịch vụ dừng / không khoẻ; việc nền chờ quá lâu, việc nền lỗi mới (worker dừng là lỗi im lặng); tỉ lệ 5xx, p95 vượt ngưỡng; không có log trong X phút; bộ canh cảnh báo tự nó không chạy. Tắt dịch vụ có chủ đích → tạm tắt cảnh báo trước.
- **Sao lưu**: DB và kho file, gồm cả phiên bản cũ nếu thùng rác dựa vào lưu phiên bản của kho file.
- **Diễn tập** (mỗi quý / trước phát hành lớn):
  - Khôi phục vào DB / kho tạm bằng tài khoản riêng, không đụng dữ liệu đang dùng. So số dòng và mã băm nội dung từng bảng, file so từng byte, chạy ứng dụng thử trên bản khôi phục; ghi thời gian sao lưu / khôi phục thực tế, phần không có trong sao lưu.
  - Hàng đợi dừng: người dùng thấy gì, có cảnh báo không, dừng bao lâu thì hỏng dữ liệu.
  - Cache / kho phiên dừng: phần nào còn chạy, lỗi có lộ chi tiết bên trong không.
- **Khi có sự cố**: giữ bằng chứng (trạng thái, log, cấu hình) rồi mới bật lại → khắc phục tạm, quay lui nếu do phát hành → tìm nguyên nhân gốc bằng giả thuyết + dữ liệu ("7/7 dịch vụ hỏng có điểm chung X, 3/3 còn chạy thì không") → sửa dứt điểm + thêm kiểm tra tự phát hiện → báo cáo (dòng thời gian, hỏi "tại sao" 5 lần, tốt / chưa tốt / may mắn, việc theo dõi), cập nhật runbook. Sửa tay "bật lại là chạy" nhiều lần mà không tìm nguyên nhân → lần sau lại gặp.
- **Tra log**: phải làm được: mọi dòng của một mã request theo thời gian; đếm lỗi theo mã sự kiện trong một khoảng thời gian; mọi hành động của một người dùng / trên một bản ghi. Ghi truy vấn mẫu bằng cú pháp công cụ log thật vào runbook.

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
| Luật `deny` chặn đọc `.env` có chặn được `cat .env` và công cụ Read trên Windows | [[Công cụ AI - Thiết lập dự án cho AI#Chặn đọc bí mật]] |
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
| Cấu hình ngưỡng ESLint + `@typescript-eslint/naming-convention`, Ruff (`max-args`, `max-complexity`), PHPStan level 6 chạy được, không báo nhầm trên code hiện có | [[Coding - Quy ước viết code#Thiết lập]] |
| Chỗ gắn bộ xử lý lỗi, chạy sau commit, log JSON, `trace_id` theo từng framework (`withExceptions`, `Context::add`, `EXCEPTION_HANDLER`, `pino-http`) | [[Coding - Lỗi, log và phản hồi API#Thiết lập]] |
| Unique bỏ qua xoá mềm trên MySQL bằng cột sinh ra; `Model::preventLazyLoading` | [[Coding - DB#Thiết lập]] |
| Tên API thư viện validate (`email:rfc,dns`, `check_deliverability`, `z.email()`, `Password::uncompromised`) | [[Coding - Validate#Thiết lập]] |
| Tên gói thư viện giao diện còn đúng (Reka UI, vue-sonner, TanStack Query / Table bản Vue); `<dialog>` + `showModal()` đủ khoá phần ngoài trên các trình duyệt dự án hỗ trợ | [[Coding - Giao diện#Thiết lập]] |
| Tên API auth / quyền theo framework (Fortify `limiters.login`, django-axes, CASL `accessibleBy`, `logoutOtherDevices`) | [[Coding giải pháp - Đăng nhập, phiên và phân quyền#Thiết lập]] |
| Link ký POST `content-length-range`, luật `AbortIncompleteMultipartUpload` trên MinIO / R2 | [[Coding giải pháp - Upload và kho file#Thiết lập]] |
| `pg_bigm`, parser `ngram` của MySQL với tiếng Nhật; `unaccent` trong index | [[Coding giải pháp - Tìm kiếm#Thiết lập]] |
| Tên API việc nền theo framework (`withoutOverlapping()->onOneServer()`, `UnrecoverableError` của BullMQ, `autoretry_for`); `Cache::flexible`, `Http::retry` | [[Coding giải pháp - Việc nền và dữ liệu dở dang#Thiết lập]], [[Coding giải pháp - Cache, hiệu năng và dịch vụ ngoài#Thiết lập]] |
| `php artisan scramble:export`; tên plugin zod của `@hey-api/openapi-ts`; bước CI `git diff --exit-code` sau khi sinh | [[Coding - Dùng chung giữa FE và BE#Thiết lập]] |

## Đối chiếu Playbook cũ

Checklist từng file cũ và các bước gộp, xoá `Playbook/`: [[Playbook common - Gộp Playbook cũ]].
