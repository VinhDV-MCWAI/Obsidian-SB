---
loai: tien-do
cap_nhat: 2026-12-04
---
# Playbook common - Gộp Playbook cũ

## Mô tả

Checklist đưa mọi ý còn dùng được của `Playbook/` cũ (76 file, ~59 nghìn từ) vào Playbook v2, rồi xoá `Playbook/`. File này là tạm: làm xong bước 10 thì xoá cùng `Playbook/`. Lịch sử vẫn còn trong git.

Cách gộp mỗi file cũ:
- **Đã có**: v2 đã nhận ý. Chỉ đọc lướt bản cũ, ý nào còn thiếu thì thêm vào đúng file v2.
- **Gộp**: v2 có file đúng chủ đề. Chỉ thêm ý còn thiếu, viết theo [[Playbook common - Quy ước viết]], không chép nguyên văn, không lặp ý đã có.
- **Coding**: chưa có chỗ trong v2, đưa vào phần Coding mới (bước 4–9).
- **Bỏ**: không đưa sang; lý do ghi ở dòng đó.

Đánh `[x]` khi file cũ đã gộp xong và người dùng đã duyệt bước đó. Khi chưa duyệt, ghi "chờ duyệt" cuối dòng.

## Quyết định đã chốt (2026-12-04)

- [x] **Phần Coding đang ⏸ chờ thử thật** ([[Playbook common - Tiến độ#Thử thật]], từ 2026-12-05). Muốn xoá `Playbook/` thì phải viết phần Coding (bước 4–9, ~25 file cũ, ~20 nghìn từ). Đề xuất: làm bước 1–3 ngay vì chỉ gộp vào file có sẵn; bước 4–8 viết gọn (đích ≤ 40% số từ cũ), là quy ước tra cứu khi code, không thêm lời dặn cho AI.
- [x] **Quy trình một việc**: v2 đã bỏ có chủ ý ngày 2026-12-04. Đề xuất: chỉ thêm vào [[Công cụ AI - Quy tắc cho AI]] ý nào chặn được lỗi thật mà file đó chưa có; còn lại bỏ.
- [x] **File CV** (`Thống kê công việc cho CV`, `Mẫu - Tổng hợp CV cuối dự án`): không thuộc quy trình phát triển → chuyển sang `Job/`.
- [x] **Ghi chú theo đợt + Hộp đề xuất**: v2 đã có bảng [[Playbook common - Tiến độ#Thử thật]] và [[Review quy trình - Thêm vấn đề mới]]. Đề xuất: bỏ (Hộp đề xuất đang rỗng).

## Bước 1 — Kiểm phần đã có, phần bỏ, link ngoài

Kết quả 2026-12-04, đã duyệt: đã đọc hết các file dưới và tìm từng ý chính trong v2 theo từ khoá. Không thiếu ý nào phải thêm.

Đã có (theo bảng đối chiếu cũ trong Tiến độ):
- [x] `Playbook.md` → [[Playbook common - Áp dụng vào dự án]]. Ý "không ghi thông tin công ty" đã có ở [[Playbook common - Quy ước viết#Quy tắc viết]].
- [x] `Mục lục cho AI.md` → [[Playbook v2]]. Bỏ bảng "Kiến thức nền trong kho" (trỏ sang `Technical/`, `Testing/`): v2 tự đủ, không lấy ý từ hai thư mục đó.
- [x] `Duy trì Playbook.md` → [[Git - Commit]], [[Playbook common - Quy ước viết]]; "Đo hiệu quả" đã thay bằng [[Playbook common - Tiến độ#Thử thật]].
- [x] `01/Khởi tạo dự án.md` → [[Playbook common - Áp dụng vào dự án]], [[Công cụ AI - Thiết lập dự án cho AI]]. Không đưa lại `.me/` và khảo sát 7 bước: v2 đã chọn cách gọn hơn.
- [x] `01/Công cụ và hook của dự án.md` → [[Git - Hook local]], [[Review nền tảng - Lớp tích hợp#Quét editor]], [[Công cụ AI - Thiết lập dự án cho AI#Script kiểm lệch]]
- [x] `02/Git và quy trình.md` → các file của [[Git]]
- [x] `02/Phát hành và quay lui.md` → [[Git - Tag, phiên bản và release]], [[Deploy - Quy trình triển khai]], [[Deploy - Kiểu triển khai và quay lui]]
- [x] `04/Lệnh kiểm tra và thời điểm chạy.md` → [[Review nền tảng]], [[Review mã nguồn - Lint và kiểu]] (nợ cũ), [[Review quy trình - Checklist và báo cáo#Có sẵn từ trước]]
- [x] `08/Mẫu - Mô tả pull request.md` → [[Git - Pull request]]
- [x] `03 Review code/` (11 file) → [[Review]]

Bỏ (xoá cùng `Playbook/` ở bước 10):
- [x] `00 Nguồn gốc/` trừ Bản nháp 1 (`Kế hoạch triển khai`, `Ý tưởng, mong đợi và đắn đo`, `Đánh giá khả thi`, `Bản nháp 2 - Đề xuất bộ chuẩn`): lịch sử hình thành bộ cũ. Đã đọc các mục Còn mở, Đắn đo, Điều kiện để hiệu quả thật: không còn ý nào chưa xử lý. Skill `playbook` cũ ở `~/.claude/skills/` đã gỡ từ trước.
- [x] `Hộp đề xuất/` (2 file, rỗng)
- [x] `09/Ghi chú và cập nhật theo đợt.md`

Chuyển:
- [x] `09/Thống kê công việc cho CV.md`, `08/Mẫu - Tổng hợp CV cuối dự án.md` → `Job/`; bỏ link `[[Ghi chú]]` vì sẽ gãy. Còn nhắc `.me/` ở 2 dòng, giữ nguyên vì đây là ghi chú cá nhân.

Link từ ngoài `Playbook/`:
- [x] `README.md`: dòng `Playbook/` → `Playbook v2/`; cột "AI ở dự án được đọc?" của `Technical/`, `Testing/` từ "Chỉ file được mục lục liệt kê" → "Chỉ khi mình yêu cầu" vì mục lục cũ sẽ không còn.
- [x] `Technical/Aggregates/Công cụ bổ trợ cho AI lập trình.md`: dòng 6 → [[Công cụ AI - Thiết lập dự án cho AI]] (bỏ nhắc `.me/`); dòng 75 → [[Công cụ AI - Thiết lập dự án cho AI#Script kiểm lệch]]

## Bước 2 — Quy trình một việc, áp dụng vào dự án

Kết quả 2026-12-04, đã duyệt. Chỉ thêm ý chặn được một lỗi thật mà v2 chưa có. Không đưa lại cỡ việc, 12 bước, 3 cổng duyệt, mẫu kế hoạch, ký hiệu ✅ ➖ ⏭ ❌, `.me/`: v2 đã bỏ có chủ ý.

- [x] `02/Quy trình một việc.md`, `02/Nhận và làm rõ yêu cầu.md`, `08/Mẫu - Kế hoạch việc.md` → [[Công cụ AI - Quy tắc cho AI]]: plan ghi thêm cách hiểu yêu cầu, giả định, điều không làm, câu hỏi gom một lần kèm đề xuất; dòng mới "sửa ngoài plan thì dừng, báo"; "hỏi trước" thêm đổi cấu trúc DB / phân quyền / API đang có nơi gọi; bảng "Vì sao" thêm dòng tương ứng.
- [x] `02/Đối chiếu checklist và minh chứng.md`, `08/Mẫu - Minh chứng.md` → [[Công cụ AI - Quy tắc cho AI]] (mẫu báo cáo): thêm dòng *Đã dọn*. Phần còn lại (đạt từng yêu cầu, lệnh thật, chưa kiểm) đã có.
- [x] `04/Môi trường phát triển và dọn dẹp.md` → [[Công cụ AI - Quy tắc cho AI]]: dòng mới "dữ liệu, file, container tự tạo để thử thì xoá khi xong". Đã có sẵn ở nơi khác: `.env.example` ([[Git - Khởi tạo repo]]), kiểm cấu hình khi khởi động ([[Deploy - Cấu hình và bí mật]]), DB test riêng ([[Test - Dữ liệu test]]). Container dev, file lệnh chung → bước 5 (Coding).
- [x] `01/Bộ quy tắc và tài liệu tối thiểu.md` → [[Playbook common - Áp dụng vào dự án]] (tầng ưu tiên, dự án thắng). Không thêm.
- [x] `08/Mẫu - Quy tắc dự án.md`, `08/Mẫu - Bản đồ dự án.md` → [[Công cụ AI - Thiết lập dự án cho AI]]: `AGENTS.md` ghi thêm thành phần dùng chung đã có (để AI không viết lại), ngôn ngữ code / chữ người dùng thấy, vùng không được sửa; mẫu `AGENTS.md` có ví dụ tương ứng.
- [x] `04/Tài liệu dự án.md` → [[Git - Khởi tạo repo#File nền]]: thêm dòng `docs/` (cấu trúc gợi ý) và dòng `AGENTS.md`; bảng "code đổi thì tài liệu nào đổi" đã có ở [[Review danh mục - Tài liệu]].

## Bước 3 — Test, Review, Deploy, Vận hành

Kết quả 2026-12-04, đã duyệt. Phần Test, Review của v2 đã có gần hết; chỉ thêm bài học thực tế còn thiếu.

- [x] `02/Kế hoạch test cho một việc.md`, `08/Mẫu - Kế hoạch test.md` → [[Test - Ca kiểm cho một việc]]: câu "bốn loại ca" thêm không tồn tại, bản ghi của người khác và mã API tương ứng (422, 404, 401, 403); Bẫy thêm "chỉ kiểm có kết quả, không kiểm thứ tự / đúng bản ghi" và "ngày thử ≤ 12". Phần xin xác nhận, mẫu kế hoạch đã có.
- [x] `04/Chiến lược kiểm thử.md` → [[Test - Chiến lược và mức kiểm thử]]: Bẫy thêm "cấu hình phải kiểm đúng cách production nạp". Mock quá nhiều, test không assert, DB test riêng, `E2E` đã có.
- [x] `04/Công cụ kiểm tra tự động.md` → [[Review áp dụng - Chọn kiểm tra cho dự án]], [[Review mã nguồn - Định dạng và chính tả]] (formatter và lint không chồng luật). Không thêm.
- [x] `04/Bảo mật cơ bản.md` → các file [[Review bảo mật]]. Không thêm.
- [x] `04/Hợp đồng API giữa các phần.md` → [[Review danh mục - Hợp đồng và tương thích]]: thêm dòng kiểm "giá trị chép tay giữa hai đầu có ghi nguồn + test so hai bên"; Bẫy thêm "đặc tả sinh từ code thiếu phản hồi lỗi / luật riêng" và "comment tự đồng bộ nhưng thật ra chép tay". Bảng mức 1–4 dùng chung kiểu / enum / validate → bước 5.
- [x] `04/Dữ liệu và DB.md` → [[Review dữ liệu]] đã có (ràng buộc ở DB, unique có điều kiện khi xoá mềm, giao dịch, N+1, EXPLAIN). Đặt tên, unique không phân biệt hoa thường, khoá ngoại mặc định `restrict`, tách migration dữ liệu → bước 5.
- [x] `04/Log và theo dõi.md` → [[Review danh mục - Tin cậy và vận hành]]: Bẫy thêm "log lỗi trùng ở hai tầng". Mức log, trường bắt buộc, đặt tên sự kiện → bước 5; truy vấn log cần làm được → [[Playbook common - Tiến độ#Vận hành]].
- [x] `02/Vận hành và sự cố.md` → [[Review danh mục - Tin cậy và vận hành]]: Bẫy thêm bài học health check gọi route cũ làm sập cả trang. Cảnh báo, sao lưu, diễn tập, xử lý sự cố → [[Playbook common - Tiến độ#Vận hành]] (phần Vận hành đang tạm dừng).

## Bước 4 — Kế hoạch phần Coding

- [x] Kế hoạch: [[Playbook common - Tiến độ#Phần coding]] (16 file, chia 5 bước 5–9 dưới đây).

## Bước 5 — Coding: quy ước và phần dùng chung

Kết quả 2026-12-04, đã duyệt. ~3.600 từ (không tính code), ~60% nguồn cũ (~6.000 từ): phần dôi ra là *Tuỳ chọn áp dụng*, cấu hình mẫu, bảng thư viện mà bản cũ không có.

- [x] `Coding.md` (bản đồ, mới có 3 dòng; thêm dòng khi viết file tiếp)
- [x] `Coding - Quy ước viết code` ← `04/Quy ước viết code.md`, ý "Quy ước viết code" ở Tiến độ. Bỏ: mức PHẢI / NÊN, "tối thiểu mọi phiên", bảng chủ đề quy ước (đã có ở Quy tắc cho AI, Review). Thêm: ngưỡng mặc định (Review ghi "ngưỡng của dự án" mà chưa đâu định nghĩa), mức kiểm kiểu, cấu hình mẫu.
- [x] `Coding - Chia lớp và phần dùng chung` ← `04/Thiết kế code và chia lớp.md`, `00/Bản nháp 1` mục 7–9, ý "Phần dùng chung", "Kiểm cấu hình khi khởi động", "Dùng thư viện có sẵn" ở Tiến độ. Bỏ bảng SOLID (AI vốn biết).
- [x] `Coding - Dùng chung giữa FE và BE` ← `04/Hằng số, enum, thông báo.md`, `04/Hợp đồng API giữa các phần.md` (bảng mức), `00/Bản nháp 1` mục 3–4, ý "FE và BE cùng công nghệ" ở Tiến độ
- [x] Link "viết sau" trong [[Review mã nguồn - Thiết kế, đặt tên và comment]], [[Deploy - Cấu hình và bí mật]] → trỏ tới file Coding mới
- Chưa đưa sang: ý thích cũ "mọi thứ chạy trong container dev" (`04/Môi trường phát triển và dọn dẹp.md`). v2 chưa có chỗ; hỏi người dùng.

## Bước 6 — Coding: lỗi, DB, validate

- [x] `Coding - Lỗi, log và phản hồi API` ← `04/Giao dịch, lỗi và phản hồi API.md`, `04/Log và theo dõi.md` (mức, trường, đặt tên sự kiện), `00/Bản nháp 1` mục 5–6
- [x] `Coding - DB` ← phần còn lại của `04/Dữ liệu và DB.md`
- [x] `Coding - Validate` ← 10 file `05 Validate/`: quy tắc chung, Chữ, Email, Mật khẩu, Số và tiền, Ngày giờ, Điện thoại / URL / mã, Lựa chọn / ID / danh sách, Tham số danh sách, File và ảnh

Kết quả 2026-12-04, đã duyệt. ~4.600 từ (không tính code), ~65% nguồn cũ (~7.000 từ). Ý mới từ Tiến độ: kiểm địa chỉ ngoài (MX, email gửi đi, webhook), NFKC cho dữ liệu tiếng Nhật, index một phần cho xoá mềm. Phần kiểm file chuyển sang `Coding giải pháp - Upload và kho file` (bước 8); ca kiểm chỉ link sang Test / Review, không chép.

## Bước 7 — Coding: giao diện, thiết kế

- [x] `Coding - Giao diện` ← 4 file `06 Giao diện/` (truy cập được: đối chiếu [[Review giao diện - Truy cập được]] để không trùng)
- [x] `Coding - Thiết kế trước khi làm` ← `02/Thiết kế trước khi làm.md`

Kết quả 2026-12-04, đã duyệt. ~2.800 từ (không tính code), ~80% nguồn cũ (~3.500 từ): ít trùng Review nên giữ gần hết; thêm thao tác lâu (mốc thời gian, `beforeunload`), bảng tuỳ chọn, bảng thư viện React / Vue. Truy cập được chỉ link sang Review giao diện. Thiết kế trước khi làm gắn với plan ở Quy tắc cho AI, nơi lưu là `docs/`.

## Bước 8 — Coding giải pháp (1)

- [x] `Coding giải pháp.md` (bản đồ)
- [x] `Coding giải pháp - Đăng nhập, phiên và phân quyền` ← `07/Đăng nhập và phiên.md`, `07/Phân quyền theo vai trò.md`
- [x] `Coding giải pháp - Upload và kho file` ← `07/Upload file và kho file.md`
- [x] `Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi` ← `07/Thùng rác và xoá.md`, `07/Nhật ký thay đổi.md`
- [x] `Coding giải pháp - Tìm kiếm` ← `07/Tìm kiếm.md`

Kết quả 2026-12-04, đã duyệt. Thư mục `Coding/Coding giải pháp/`. ~4.200 từ (không tính code), ~110% nguồn cũ (~3.750 từ, tính cả `Validate - File và ảnh` chuyển sang Upload): thêm ý ở Tiến độ (trạng thái chờ + quét virus, đồng nghĩa, ưu tiên trường, tiếng Nhật), bảng tuỳ chọn, bảng thiết lập theo framework / DB.

## Bước 9 — Coding giải pháp (2), rà soát

- [x] `Coding giải pháp - Việc nền và dữ liệu dở dang` ← `07/Việc nền và thông báo tức thì.md`
- [x] `Coding giải pháp - Cache, hiệu năng và dịch vụ ngoài` ← `07/Hiệu năng, cache và dịch vụ ngoài.md`
- [x] `Coding giải pháp - URL và SEO` ← chỉ ý ở [[Playbook common - Tiến độ#Coding]]
- [x] Rà soát phần Coding: link gãy, trùng với Review, tổng số từ ≤ 8 nghìn; thêm Coding vào [[Playbook v2]]

Kết quả 2026-12-04, đã duyệt. 3 file mới ~3.050 từ (không tính code). Rà soát: mọi link trong `Coding/` trỏ đúng file và mục; dòng trùng chữ với Review chỉ còn link Nguồn chung; Coding đã thêm vào bản đồ `Playbook v2`. Tổng phần Coding ~19.000 từ (17 file, không tính code), ~83% nguồn cũ (~23.000 từ): vượt đích ban đầu 8 nghìn, gần mức ~18 nghìn đã sửa ở bước 6.

## Bước 10 — Dọn

- [ ] Tìm trong `Playbook v2/` và cả kho mọi link còn trỏ tới tên file cũ; sửa hết
- [ ] [[Playbook common - Tiến độ]]: Coding → ✅, bỏ ý Coding đã dùng ở "Phần tiếp theo", bỏ mục "Đối chiếu Playbook cũ"
- [ ] Hỏi người dùng: ý "container dev" (Playbook cũ) đưa thành một dòng tuỳ chọn hay bỏ, trước khi xoá
- [ ] Xoá `Playbook/`
- [ ] Xoá file này và dòng của nó ở [[Playbook common]]
- [ ] Commit
