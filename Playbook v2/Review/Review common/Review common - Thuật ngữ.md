---
chu_de: review-common-thuat-ngu
cap_nhat: 2026-12-03
---
# Review common - Thuật ngữ

## Mô tả

**Tác dụng:** bảng tra nghĩa các thuật ngữ dùng trong sách Review: kiểm tra, kiểm thử, bảo mật, dữ liệu, hiệu năng, giao diện, hạ tầng. Mỗi thuật ngữ một câu định nghĩa; nội dung chi tiết nằm ở chương tương ứng.

**Dùng khi:** gặp từ chưa rõ khi đọc hoặc viết sách Review. Thuật ngữ git: [[Git common - Thuật ngữ]].

## Quy ước

- Tên tiếng Anh giữ nguyên khi đó là cách gọi phổ biến; tên tiếng Việt dùng trong sách ghi ở cột đầu.
- Thuật ngữ mới gặp khi viết → thêm vào đúng nhóm bên dưới, giữ thứ tự chữ cái trong nhóm.
- Cột *Chi tiết ở* link tới mục dùng thuật ngữ nhiều nhất hoặc giải thích kỹ nhất. Mục đó đổi tên / chuyển chỗ → sửa link ở đây.

### Kiểm tra và kiểm thử

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Báo sai (false positive) | Công cụ báo lỗi ở chỗ không có lỗi | [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]] |
| Bỏ sót (false negative) | Có lỗi nhưng công cụ không báo | [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]] |
| Cổng chất lượng (quality gate) | Bộ điều kiện phải đạt thì mới cho qua, ví dụ không có cảnh báo mới mức cao | [[Review nền tảng - Lớp tích hợp#Các lớp]] |
| Độ phủ (coverage) | Tỉ lệ dòng / nhánh code được test chạy tới; không cho biết test có kiểm đúng hay không | [[Review danh mục - Test#Test chạy và đủ]] |
| Fixture, factory | Dữ liệu hoặc hàm tạo dữ liệu dựng sẵn cho test | [[Review danh mục - Test]] |
| Format | Sắp lại khoảng trắng, xuống dòng, dấu câu của code theo một chuẩn; không đổi hành vi | [[Review mã nguồn - Định dạng và chính tả#Định dạng]] |
| Kiểm sớm (shift left) | Đưa kiểm tra lên càng sớm càng tốt trong vòng đời, vì lỗi bắt sớm rẻ hơn | [[Review nền tảng - Vòng đời kiểm tra#Các bước]] |
| Kiểm thử hồi quy (regression testing) | Kiểm lại phần không đổi để chắc thay đổi mới không làm hỏng nó | [[Review đúng chức năng - Yêu cầu và luồng#Luồng và nơi gọi]] |
| Kiểm thử khám phá (exploratory testing) | Người vừa dùng thử vừa nghĩ ca mới dựa trên điều vừa thấy, không theo kịch bản viết sẵn | [[Review giao diện - Hiển thị và thao tác#Thao tác]] |
| Kiểm thử xác nhận (confirmation testing) | Chạy lại ca từng fail sau khi sửa lỗi, để xác nhận lỗi đã hết | [[Review quy trình - Các bước review#Bước 5. Sửa]] |
| Kiểm tra động (dynamic testing) | Kiểm bằng cách chạy phần mềm rồi xem kết quả | [[Review nền tảng - Phân loại kiểm tra#Cách kiểm]] |
| Kiểm tra tĩnh (static testing) | Kiểm code hoặc tài liệu mà không chạy: phân tích tĩnh và review | [[Review nền tảng - Phân loại kiểm tra#Cách kiểm]] |
| Lint | Phân tích tĩnh theo bộ luật: lỗi hay gặp, cách viết nguy hiểm, quy ước | [[Review mã nguồn - Lint và kiểu#Lint]] |
| Mock | Đối tượng giả thay phần ở ngoài (dịch vụ ngoài, thời gian) trong test | [[Review danh mục - Test#Test kiểm đúng]] |
| Mutation testing | Công cụ cố ý sửa nhỏ code (đổi `<` thành `<=`, bỏ một dòng) rồi chạy test; test vẫn qua nghĩa là test chưa kiểm tới chỗ đó | [[Review danh mục - Test#Test kiểm đúng]] |
| Phân tích tĩnh (static analysis) | Công cụ đọc code mà không chạy để tìm lỗi, vi phạm luật, lỗ hổng | [[Review nền tảng - Phân loại kiểm tra#Cách kiểm]] |
| SAST | Phân tích tĩnh tìm lỗ hổng bảo mật trong code, ví dụ CodeQL | [[Review bảo mật - Bí mật, cấu hình và thư viện]] |
| SCA | Phân tích thành phần phần mềm: tìm thư viện có lỗ hổng hoặc giấy phép không hợp, ví dụ Dependabot | [[Review bảo mật - Bí mật, cấu hình và thư viện#Thư viện]] |
| Smoke test | Vài kiểm tra nhanh xem phần chính có chạy không, thường làm ngay sau deploy | [[Review danh mục - Hạ tầng và triển khai#Build và sau deploy]] |
| So ảnh chụp (visual regression test) | Test chụp màn hình rồi so với ảnh mẫu đã duyệt, báo khi giao diện đổi | [[Review giao diện - Hiển thị và thao tác#Hiển thị]] |
| Snapshot test | Test so kết quả với bản đã lưu trước; dễ bị chấp nhận thay đổi mà không đọc | [[Review danh mục - Test#Test kiểm đúng]] |
| Test chập chờn (flaky test) | Test lúc qua lúc fail với cùng code | [[Review danh mục - Test#Test ổn định]] |
| Test đầu-cuối (E2E) | Test đi hết một luồng như người dùng thật, qua giao diện tới DB | [[Review danh mục - Test#Test chạy và đủ]] |
| Test đơn vị (unit test) | Test một hàm / class tách riêng | [[Review danh mục - Test#Test chạy và đủ]] |
| Test tích hợp (integration test) | Test nhiều phần chạy cùng nhau: code với DB, hai dịch vụ | [[Review danh mục - Test#Test chạy và đủ]] |
| Type check | Kiểm kiểu dữ liệu khai báo có khớp cách dùng không, không chạy code | [[Review mã nguồn - Lint và kiểu#Kiểu]] |

### Quy trình review

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Căn cứ | Lệnh đã chạy hoặc file:dòng đã đọc, chứng minh cho một kết luận | [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]] |
| Có sẵn từ trước | Lỗi có trước thay đổi đang review; ghi lại, không tính cho thay đổi này | [[Review quy trình - Các bước review#Bước 2. Tầng máy]] |
| Diff | Phần khác nhau giữa hai bản code | [[Review quy trình - Các bước review#Bước 1. Phạm vi]] |
| Fail closed | Khi kiểm tra bị lỗi thì từ chối, không cho qua | [[Review bảo mật - Phân quyền]] |
| Gạch bớt | Bỏ khỏi checklist dòng bước trước đã chắc chắn đạt, để bước sau không kiểm lại | [[Review nền tảng - Vòng đời kiểm tra#Gạch bớt sau mỗi bước]] |
| Mức tin cậy | Kết quả đạt có cần ai xem lại không | [[Review nền tảng - Phân loại kiểm tra#Mức tin cậy]] |
| Nghi vấn | Điều có thể sai nhưng chưa đủ bằng chứng | [[Review quy trình - Checklist và báo cáo#Checklist của một lần review]] |
| Nhãn góp ý | Tiền tố đầu góp ý trên PR cho biết mức độ: `blocking:`, `question:`, `suggestion:`, `nit:` | [[Git - Review và duyệt#Cách góp ý]] |
| Phát hiện | Lỗi đã xác minh, có bằng chứng và kịch bản tái hiện | [[Review quy trình - Checklist và báo cáo#Một phát hiện]] |
| Phạm vi review | Các file thay đổi và nơi bị ảnh hưởng (nơi gọi, nơi dùng) | [[Review quy trình - Các bước review#Bước 1. Phạm vi]] |
| Phiên mới (AI) | Phiên làm việc của công cụ AI không mang ngữ cảnh lúc viết code, để AI review không lặp lại cách hiểu của lúc viết | [[Review quy trình - Các bước review#Bước 4. Tầng AI]] |
| Required check | Kiểm tra CI bắt buộc đạt thì mới merge được | [[Review nền tảng - Lớp tích hợp#Các lớp]] |
| Tiêu chí chấp nhận | Điều kiện của yêu cầu mà thay đổi phải thoả, ghi trong ticket / tài liệu tính năng | [[Review đúng chức năng - Yêu cầu và luồng#So với yêu cầu và tài liệu]] |

### Bảo mật

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| CORS | Luật trình duyệt cho phép trang ở domain khác gọi API của mình | [[Review bảo mật - Bí mật, cấu hình và thư viện#Cấu hình]] |
| CSP | Header giới hạn nguồn script, style, ảnh trang được tải; giảm hại khi bị XSS | [[Review bảo mật - Bí mật, cấu hình và thư viện#Cấu hình]] |
| CSRF | Trang khác lừa trình duyệt người dùng gửi request kèm cookie đăng nhập của họ | [[Review bảo mật - Xác thực và phiên]] |
| Gán hàng loạt (mass assignment) | Gán thẳng mọi trường từ request vào bản ghi, để người dùng sửa được trường không được phép (`role`) | [[Review bảo mật - Phân quyền]] |
| Gói giả tên (typosquatting) | Gói thư viện độc đặt tên gần giống gói thật | [[Review bảo mật - Bí mật, cấu hình và thư viện#Thư viện]] |
| HSTS | Header buộc trình duyệt chỉ dùng HTTPS với domain | [[Review bảo mật - Bí mật, cấu hình và thư viện#Cấu hình]] |
| IDOR | Đổi id trên request là đọc / sửa được bản ghi của người khác, do thiếu kiểm quyền trên bản ghi | [[Review bảo mật - Phân quyền]] |
| Injection | Dữ liệu người dùng bị hiểu thành lệnh: SQL, lệnh hệ thống, template | [[Review bảo mật - Đầu vào và đầu ra]] |
| Open redirect | Trang chuyển hướng tới URL lấy từ tham số, bị dùng để dẫn tới trang lừa đảo | [[Review bảo mật - Đầu vào và đầu ra]] |
| Phân quyền (authorization) | Kiểm người đã đăng nhập có được làm việc này trên dữ liệu này không | [[Review bảo mật - Phân quyền]] |
| Quét bí mật (secret scanning) | Tìm khoá, mật khẩu, token lỡ đưa vào code | [[Review bảo mật - Bí mật, cấu hình và thư viện#Bí mật và dữ liệu nhạy cảm]] |
| Rate limit | Giới hạn số lần gọi trong một khoảng thời gian | [[Review bảo mật - Chống lạm dụng]] |
| SSRF | Server bị lừa gọi tới địa chỉ do người dùng đưa, kể cả địa chỉ nội bộ | [[Review bảo mật - Đầu vào và đầu ra]] |
| Xác thực (authentication) | Kiểm người gọi là ai | [[Review bảo mật - Xác thực và phiên]] |
| XSS | Script do người dùng đưa vào chạy trên trang của người khác | [[Review bảo mật - Đầu vào và đầu ra]] |

### Dữ liệu

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Expand / contract | Đổi cấu trúc theo hai lần triển khai: thêm cái mới trước, bỏ cái cũ sau | [[Review dữ liệu - Migration và seeder#An toàn với dữ liệu thật]] |
| Giao dịch (transaction) | Nhóm thao tác ghi cùng thành công hoặc cùng huỷ | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Ràng buộc và giao dịch]] |
| Index có điều kiện (partial index) | Index chỉ gồm các dòng thoả điều kiện, ví dụ chỉ dòng chưa xoá mềm | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Xoá dữ liệu]] |
| Khoá lạc quan (optimistic lock) | Ghi kèm số phiên bản đã đọc; bản ghi đã bị người khác đổi thì từ chối thay vì ghi đè | [[Review đúng chức năng - Bất đồng bộ và đồng thời#Đồng thời]] |
| Migration | File mô tả một lần đổi cấu trúc DB, chạy theo thứ tự | [[Review dữ liệu - Migration và seeder]] |
| Outbox (transactional outbox) | Ghi việc cần gửi ra ngoài vào bảng trong cùng giao dịch, việc khác đọc bảng rồi gửi sau khi giao dịch đã lưu | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Ràng buộc và giao dịch]] |
| Quay lui (rollback) | Đưa về trạng thái trước thay đổi | [[Review dữ liệu - Migration và seeder#Migration chạy được]] |
| Ràng buộc (constraint) | Luật DB tự giữ: khoá ngoại, duy nhất, không rỗng | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Ràng buộc và giao dịch]] |
| RPO, RTO | Lượng dữ liệu tối đa chấp nhận mất (tính bằng thời gian) / thời gian tối đa để khôi phục xong | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Sao lưu và phục hồi]] |
| Seed / seeder | Dữ liệu mẫu, dữ liệu ban đầu nạp vào DB | [[Review dữ liệu - Migration và seeder#Seeder]] |
| Xoá mềm (soft delete) | Đánh dấu đã xoá thay vì xoá bản ghi thật | [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Xoá dữ liệu]] |

### Hợp đồng và tương thích

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Đặc tả API (OpenAPI, GraphQL schema, protobuf) | File mô tả route, tham số, dạng dữ liệu của API; dùng làm gốc để sinh kiểu, client, tài liệu | [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]] |
| Hợp đồng (contract) | Thứ hai bên cùng dựa vào: dạng API, sự kiện, tên trường, biến môi trường | [[Review danh mục - Hợp đồng và tương thích]] |
| Lockfile | File ghi chính xác phiên bản mọi thư viện đã cài (`package-lock.json`, `composer.lock`…) | [[Review bảo mật - Bí mật, cấu hình và thư viện#Thư viện]] |
| Peer dependency | Thư viện mà một thư viện khác cần dự án tự cài, với khoảng phiên bản nó hỗ trợ | [[Review danh mục - Hợp đồng và tương thích#Nâng thư viện]] |
| Phá tương thích (breaking change) | Thay đổi làm bên đang dùng bản cũ bị lỗi hoặc đổi hành vi | [[Review danh mục - Hợp đồng và tương thích#Bên đang dùng bản cũ]] |
| Semantic Versioning (semver) | Số phiên bản `MAJOR.MINOR.PATCH`: tăng MAJOR khi phá tương thích, MINOR khi thêm tính năng, PATCH khi sửa lỗi | [[Review danh mục - Hợp đồng và tương thích#Nâng thư viện]] |
| Test hợp đồng (contract test) | Test kiểm hai bên vẫn khớp hợp đồng, thường do bên dùng định nghĩa (Pact) | [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]] |
| Tolerant reader | Bên nhận chỉ đọc trường mình cần và bỏ qua trường lạ, để bên gửi thêm trường không làm hỏng | [[Review danh mục - Hợp đồng và tương thích#Bên đang dùng bản cũ]] |

### Hiệu năng

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Bundle | File JS / CSS gộp lại để trình duyệt tải | [[Review hiệu năng - Tải trang và hiển thị#Bundle và tài nguyên]] |
| Cache | Lưu tạm kết quả để lần sau không phải tính / tải lại | [[Review hiệu năng - Cache]] |
| Cache busting | Đổi tên file tĩnh theo nội dung (mã băm) để trình duyệt tải bản mới | [[Review hiệu năng - Cache#Cache trình duyệt, CDN, service worker]] |
| Cache stampede | Cache hết hạn cùng lúc, mọi request dồn vào DB | [[Review hiệu năng - Cache#Cache ứng dụng]] |
| CDN | Mạng máy chủ đặt gần người dùng, giữ bản sao file / trang để trả nhanh | [[Review hiệu năng - Cache#Cache trình duyệt, CDN, service worker]] |
| Chunk | Xử lý dữ liệu lớn theo từng lô nhỏ | [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Xử lý và gọi mạng]] |
| Core Web Vitals | Ba chỉ số trải nghiệm trang của Google: LCP (tải phần chính), INP (phản hồi thao tác), CLS (bố cục nhảy) | [[Review hiệu năng - Tải trang và hiển thị]] |
| Debounce, throttle | Gộp nhiều sự kiện liên tiếp thành một lần xử lý / giới hạn số lần xử lý trong một khoảng | [[Review hiệu năng - Tải trang và hiển thị#Hiển thị và phản hồi thao tác]] |
| `EXPLAIN` | Lệnh DB cho xem kế hoạch chạy của truy vấn | [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]] |
| Index | Cấu trúc giúp DB tìm nhanh theo cột | [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]] |
| Keyset pagination | Phân trang theo giá trị của dòng cuối trang trước (`WHERE id > ?`) thay vì bỏ qua N dòng (`OFFSET`) | [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]] |
| Lazy load | Chỉ tải khi cần dùng | [[Review hiệu năng - Tải trang và hiển thị#Bundle và tài nguyên]] |
| Long task | Việc chiếm luồng chính của trình duyệt quá 50 mili giây, làm trang chậm phản hồi | [[Review hiệu năng - Tải trang và hiển thị#Hiển thị và phản hồi thao tác]] |
| N+1 | Một truy vấn lấy danh sách, rồi thêm một truy vấn cho mỗi phần tử | [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]] |
| Ngân sách hiệu năng (performance budget) | Giới hạn đặt trước cho kích thước bundle, điểm / chỉ số trang; vượt thì CI báo | [[Review hiệu năng - Tải trang và hiển thị#Bundle và tài nguyên]] |
| Service worker | Script chạy nền của trang web, chặn request và giữ cache được cả khi mất mạng | [[Review hiệu năng - Cache#Cache trình duyệt, CDN, service worker]] |
| Test tải (load test) | Chạy giả lập nhiều người dùng cùng lúc để đo thời gian phản hồi và giới hạn chịu tải | [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Chịu tải]] |
| TTL | Thời hạn sống của dữ liệu trong cache | [[Review hiệu năng - Cache#Cache ứng dụng]] |
| Virtualization | Chỉ render phần danh sách đang nhìn thấy | [[Review hiệu năng - Tải trang và hiển thị#Hiển thị và phản hồi thao tác]] |

### Tin cậy và vận hành

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Hàng lỗi (dead-letter queue) | Nơi chứa việc nền đã thử hết số lần mà vẫn lỗi, để xử lý sau | [[Review danh mục - Tin cậy và vận hành#Việc nền và lịch chạy]] |
| Health check | Địa chỉ / lệnh trả về ứng dụng còn chạy tốt không | [[Review danh mục - Hạ tầng và triển khai#Script, máy chủ và môi trường]] |
| Idempotency | Gọi lại cùng thao tác nhiều lần cho cùng kết quả như gọi một lần | [[Review đúng chức năng - Bất đồng bộ và đồng thời#Thao tác lặp]] |
| Mã liên kết (correlation id) | Mã gắn vào mọi log của một request khi đi qua nhiều dịch vụ, để lần theo | [[Review danh mục - Tin cậy và vận hành#Log và theo dõi]] |
| Ngắt mạch (circuit breaker) | Tạm ngừng gọi dịch vụ đang lỗi liên tục, trả lỗi ngay, sau một lúc mới thử gọi lại | [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]] |
| Nhật ký kiểm toán (audit log) | Ghi ai làm gì, lúc nào, trên dữ liệu nào cho các thao tác quan trọng | [[Review danh mục - Tin cậy và vận hành#Log và theo dõi]] |
| Problem Details | Dạng phản hồi lỗi chuẩn cho HTTP API (RFC 9457): `type`, `title`, `status`, `detail` | [[Review danh mục - Tin cậy và vận hành#Xử lý lỗi]] |
| Thời gian ẩn việc (visibility timeout) | Thời gian hàng đợi giấu một việc đã giao cho worker; quá hạn mà chưa xong thì giao lại cho worker khác | [[Review danh mục - Tin cậy và vận hành#Việc nền và lịch chạy]] |
| Thử lại (retry) với giãn cách (backoff) | Gọi lại sau lỗi tạm thời, mỗi lần chờ lâu hơn | [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]] |
| Timeout | Thời gian chờ tối đa trước khi bỏ một lần gọi | [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]] |

### Giao diện và SEO

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| ARIA | Thuộc tính bổ sung vai trò, trạng thái cho trình đọc màn hình khi HTML không có thẻ phù hợp | [[Review giao diện - Truy cập được#Đánh dấu và nội dung]] |
| Bộ gõ (IME) | Phần mềm ghép phím thành chữ (tiếng Nhật, Telex); trong lúc ghép, phím `Enter` dùng để chọn chữ | [[Review giao diện - Đa ngôn ngữ và văn bản]] |
| Canonical | Thẻ chỉ ra URL chính của một nội dung có nhiều URL | [[Review danh mục - SEO#Thu thập và lập chỉ mục]] |
| Dữ liệu có cấu trúc (structured data) | Mô tả nội dung trang theo schema.org (thường dạng JSON-LD) để công cụ tìm kiếm hiển thị kết quả đẹp hơn | [[Review danh mục - SEO#Thẻ và nội dung]] |
| Hreflang | Thẻ chỉ bản ngôn ngữ khác của cùng trang | [[Review danh mục - SEO#Thu thập và lập chỉ mục]] |
| `noindex` | Chỉ thị không cho công cụ tìm kiếm đưa trang vào kết quả | [[Review danh mục - SEO#Thu thập và lập chỉ mục]] |
| Open Graph | Thẻ `og:*` quy định tiêu đề, ảnh, mô tả khi trang được chia sẻ lên mạng xã hội | [[Review danh mục - SEO#Thẻ và nội dung]] |
| Redirect 301 | Chuyển hướng vĩnh viễn từ URL cũ sang URL mới | [[Review danh mục - SEO#Thu thập và lập chỉ mục]] |
| `robots.txt` | File ở gốc trang web, cho công cụ tìm kiếm biết đường dẫn nào không được thu thập | [[Review danh mục - SEO#Thu thập và lập chỉ mục]] |
| Sitemap | File liệt kê các trang cần công cụ tìm kiếm biết | [[Review danh mục - SEO#Thu thập và lập chỉ mục]] |
| Trình đọc màn hình (screen reader) | Phần mềm đọc to nội dung trang cho người khiếm thị: NVDA, VoiceOver, TalkBack | [[Review giao diện - Truy cập được]] |
| Truy cập được (a11y) | Người khuyết tật, người dùng bàn phím, trình đọc màn hình đều dùng được | [[Review giao diện - Truy cập được]] |
| UI | Phần nhìn thấy: bố cục, màu, chữ, thành phần | [[Review giao diện]] |
| UX | Trải nghiệm khi dùng: dễ hiểu, ít bước, báo lỗi rõ, không mất dữ liệu | [[Review giao diện]] |
| WCAG | Chuẩn truy cập được của W3C; mức AA là mức thường yêu cầu | [[Review giao diện - Truy cập được]] |

### Extension trình duyệt

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| `activeTab` | Quyền tạm thời truy cập tab đang mở khi người dùng bấm vào extension, không gây cảnh báo lúc cài | [[Review danh mục - Extension trình duyệt#Manifest và quyền]] |
| Content script | Script của extension chạy bên trong trang web, đọc / sửa được DOM của trang | [[Review danh mục - Extension trình duyệt#Content script]] |
| Host permissions | Quyền extension truy cập các trang theo mẫu địa chỉ (`https://*.example.com/*`, `<all_urls>`) | [[Review danh mục - Extension trình duyệt#Manifest và quyền]] |
| Manifest V3 | Phiên bản hiện hành của định dạng `manifest.json`: nền chạy bằng service worker, cấm code tải từ xa | [[Review danh mục - Extension trình duyệt#Manifest và quyền]] |
| Service worker của extension | Phần nền của extension, chạy theo sự kiện và bị trình duyệt dừng khi không có việc | [[Review danh mục - Extension trình duyệt#Service worker và vòng đời]] |

### Hạ tầng

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| Ghim phiên bản (pin) | Chỉ định chính xác phiên bản / SHA / digest thay vì nhãn có thể trôi như `latest` | [[Review danh mục - Hạ tầng và triển khai#Container]] |
| IaC | Hạ tầng mô tả bằng code (Terraform…) thay vì bấm tay trên giao diện cloud | [[Review danh mục - Hạ tầng và triển khai#IaC]] |
| Lệch hạ tầng (drift) | Hạ tầng thật khác với code mô tả nó | [[Review danh mục - Hạ tầng và triển khai#IaC]] |
| Multi-stage build | Dockerfile nhiều giai đoạn: build ở giai đoạn đầu, image chạy chỉ chép kết quả | [[Review danh mục - Hạ tầng và triển khai#Container]] |
| Quyền tối thiểu (least privilege) | Chỉ cấp đúng quyền cần cho việc, không cấp rộng cho tiện | [[Review danh mục - Hạ tầng và triển khai#Workflow CI]] |
| `terraform plan` | Lệnh cho xem Terraform sẽ tạo / sửa / xoá gì trước khi làm thật | [[Review danh mục - Hạ tầng và triển khai#IaC]] |

### Tài liệu

| Thuật ngữ | Nghĩa | Chi tiết ở |
|---|---|---|
| ADR (Architecture Decision Record) | Ghi chép ngắn một quyết định thiết kế: bối cảnh, quyết định, hệ quả, phương án đã bỏ | [[Review danh mục - Tài liệu]] |
| Ghi chú phát hành (release notes, changelog) | Danh sách thay đổi của mỗi phiên bản cho người dùng / bên dùng đọc | [[Review danh mục - Tài liệu]] |
| Runbook | Hướng dẫn từng bước xử lý một việc vận hành hoặc sự cố | [[Review danh mục - Tài liệu]] |

## Nguồn

- [ISTQB Glossary](https://glossary.istqb.org/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [web.dev — Core Web Vitals](https://web.dev/articles/vitals)
