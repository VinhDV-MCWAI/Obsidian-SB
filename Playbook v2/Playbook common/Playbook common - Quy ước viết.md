---
loai: quy-uoc
cap_nhat: 2026-12-02
---
# Playbook common - Quy ước viết

## Mô tả

**Tác dụng:** mọi quy ước để viết, sửa, refactor tài liệu Playbook v2 cho đúng cấu trúc, không trùng lặp, AI đọc theo bản đồ lấy được đúng thông tin.

**Dùng khi:** viết phần / file mới; sửa, gộp, tách, đổi tên tài liệu. Cách *đọc* Playbook: [[Playbook v2#Cách đọc]]. Tiến độ: [[Playbook common - Tiến độ]].

## Quy ước

### Cấu trúc thư mục

```
Playbook v2/
├── Playbook v2.md                     ← bản đồ gốc: chỉ có các phần + cách đọc
├── Playbook common/                   ← chung cho mọi phần
│   ├── Playbook common.md             ← bản đồ
│   ├── Playbook common - Quy ước viết.md   ← file này
│   ├── Playbook common - Tiến độ.md
│   └── Playbook common - <chủ đề>.md
├── Git/                               ← một phần
│   ├── Git.md                         ← bản đồ của phần
│   ├── Git - <chủ đề>.md
│   └── Git common/                    ← chung trong phạm vi Git
│       ├── Git common.md              ← bản đồ
│       └── Git common - <chủ đề>.md
├── Review/                            ← phần viết như sách
│   ├── Review.md                      ← mục lục
│   ├── Review nền tảng/               ← một chương
│   │   ├── Review nền tảng.md         ← bản đồ chương
│   │   └── Review nền tảng - <chủ đề>.md
│   └── Review common/                 ← tra cứu chung của sách
└── Deploy/                            ← phần khác, cùng cấu trúc
```

- **Tên thư mục = tên bản đồ = tiền tố tên file** bên trong (`Git/` → `Git.md` → `Git - …`).
- Mọi tên thư mục và tên file **không trùng toàn kho** vì Obsidian tìm link theo tên file. Thư mục chung đặt tên theo phạm vi (`Git common/`, `Playbook common/`), không đặt trần là `common/`.

### Bản đồ

Mỗi thư mục có **một bản đồ**: note cùng tên thư mục, nằm **trong** thư mục đó (kiểu *folder note* của Obsidian, đóng vai README). Bản đồ như một đường dẫn: AI đi từ bản đồ gốc → bản đồ phần → file → mục, chỉ nạp đúng thứ cần ([[Playbook v2#Cách đọc]]).

- Bản đồ chỉ có: một câu mô tả, bảng link tới **cấp ngay dưới**. Không mô tả nội dung của cấp sâu hơn; cấp nào tự mô tả mình.
- Không link lên bản đồ cấp trên: AI đọc từ gốc xuống nên đã đi qua cấp trên; người xem dùng backlinks của Obsidian.
- Mỗi dòng "làm gì" nói **dùng để làm gì** theo cách người dùng sẽ yêu cầu (ví dụ "viết / sửa / refactor tài liệu Playbook"), không nói vai trò trong cấu trúc ("dùng chung", "common"), đủ rõ để AI chọn đúng mà không phải mở thử.
- Không thêm bảng hay mục khác vào bản đồ.
- Thêm / đổi tên / xoá file → sửa bản đồ **trong cùng lần sửa**. Không có trong bản đồ = AI không biết tới.

Khung:

```markdown
---
loai: ban-do
cap_nhat: YYYY-MM-DD
---
# <Tên thư mục>

<1 câu: thư mục chứa gì.>

| File | Làm gì |
|---|---|
| [[<file hoặc bản đồ con>]] | <một dòng> |
```

#### Phần viết như một cuốn sách

Phần lớn, có nhiều bước hoặc nhiều nhóm (ví dụ [[Review]]) viết như một cuốn sách:

- Mỗi **chương** là một thư mục con có bản đồ riêng (menu con). Tên thư mục theo quy tắc chung: `Review nền tảng/` → `Review nền tảng.md` → `Review nền tảng - …`.
- Chương chia theo nhóm (ví dụ [[Review danh mục]]): nhóm có từ hai file trở lên → thư mục con có bản đồ riêng (`Review dữ liệu/` → `Review dữ liệu.md` → `Review dữ liệu - …`); nhóm một file → file thẳng trong chương (`Review danh mục - <nhóm>.md`).
- Bản đồ của phần là **mục lục**: các dòng xếp theo thứ tự đọc, cột đầu đặt tên *Chương*, mô tả mở đầu bằng việc của chương ("Hiểu: …", "Tra: …").
- Không đánh số chương ("Chương 3", "chương 1") ở bất cứ đâu; thứ tự đọc là thứ tự dòng trong mục lục. Nhắc tới chương khác → link tên chương (`[[Review danh mục]]`). Đổi thứ tự / thêm chương chỉ sửa mục lục.
- Bản đồ chương ghi "đọc theo thứ tự" khi các file nối tiếp nhau; các file tra cứu thì không cần.
- Thuật ngữ và tra cứu dùng chung cho cả sách nằm trong thư mục chung của phần (`Review common/`), đặt dòng cuối mục lục.

Riêng bản đồ gốc [[Playbook v2]] có thêm mục *Cách đọc*: quy tắc đọc đệ quy dùng cho mọi yêu cầu. Sửa cấu trúc bản đồ / tiêu đề mục → kiểm lại mục đó còn đúng.

### Không trùng lặp và nội dung chung

- **Một nội dung chỉ có một nơi gốc.** Nơi khác link tới đúng mục, không chép lại; muốn nhắc cho dễ đọc thì tối đa 1 dòng tóm tắt + link.
- Nội dung chỉ thuộc một chủ đề → để trong file chủ đề đó.
- Nội dung **dùng ở từ hai file trở lên** trong phần, không thuộc riêng file nào, hoặc làm file chủ đề quá dài → tách ra thư mục chung của phần (`Git common/`).
- Nội dung dùng ở **nhiều phần** → thư mục chung của phạm vi nhỏ nhất bao được các phần đó (thường là `Playbook common/`).
- File chỉ tham chiếu thư mục chung của **phạm vi mình hoặc phạm vi cha**. Cần nội dung ở phần khác → link tới file nơi gốc của phần đó.
- Viết thêm nội dung → đọc bản đồ của phần trước: chủ đề đã có file → viết vào / link tới file đó, không tạo file mới trùng chủ đề.

### Link

- **Link viết ngay tại chỗ cần**, trong câu hoặc dòng đang nói tới; không gom thành mục "Liên quan" cuối file.
- Link tới mục cụ thể khi có thể: `[[File#Heading]]`, chữ của heading phải khớp.
- Không tham chiếu bằng số thứ tự kiểu `#4`, "tuỳ chọn #5". Link tới mục (`[[File#Mục]]`) hoặc gọi đúng tên dòng / tuỳ chọn, để người đọc không phải mở file khác rồi đếm dòng.
- Tên mục (heading) **không dùng định dạng** (backtick, in đậm, link) để link tới được và không gãy.
- Link trong khối code không bấm được → đặt link ở dòng chữ ngay trên / dưới khối code.
- Nguồn tham khảo bên ngoài (tài liệu chính thức) để cuối file, mục **Nguồn**.

### Khung một file chủ đề

```markdown
---
chu_de: <phần>-<slug>
cap_nhat: YYYY-MM-DD
---
# <Phần> - <Chủ đề>

## Mô tả
**Tác dụng:** …
**Dùng khi:** …

## Quy ước
## Tuỳ chọn áp dụng
## Thiết lập
## Cách dùng
## Checklist
## Bẫy
## Công cụ
## Nguồn
```

Tiêu đề mục cấp 2 **chỉ dùng đúng các tên trên, đúng nghĩa dưới đây**, để AI chọn mục theo ý định của yêu cầu mà không đọc cả file. Mục nào không có nội dung thì bỏ; mục con (cấp 3) đặt tên tự do, rõ nghĩa.

| Mục | Chứa | Yêu cầu thường gặp |
|---|---|---|
| Mô tả | Là gì, để làm gì, dùng khi nào | Giải thích, là gì, chưa hiểu, có nên dùng không |
| Quy ước | Quy định phải theo, lựa chọn mặc định và lý do | Quy định thế nào, chuẩn, đặt tên, định dạng |
| Tuỳ chọn áp dụng | Bảng mọi lựa chọn khi mang vào dự án / máy / tài khoản | Áp dụng, lên plan, thiết lập cho dự án, xác nhận |
| Thiết lập | Các bước làm một lần: cài, cấu hình, khởi tạo, làm lại | Cài đặt, setup, khởi tạo, cấu hình lại |
| Cách dùng | Các bước làm mỗi lần, lệnh, tình huống | Làm, thực hiện, chạy, xử lý tình huống |
| Checklist | Các dòng kiểm có / không | Kiểm tra, review, đã đúng chưa |
| Bẫy | Sai lầm hay gặp, nguyên nhân lỗi | Lỗi, sự cố, cần lưu ý gì, rủi ro |
| Công cụ | Tên công cụ, phiên bản, cách cài | Dùng công cụ gì, cài gì |
| Nguồn | Link tài liệu bên ngoài | Nguồn, tài liệu gốc, kiểm chứng |

Không giới hạn số dòng; chỉ cần nội dung **đúng phạm vi của file** và **không trùng** nơi khác. Thêm tên mục mới có nghĩa riêng → thêm vào bảng này trước.

Ngoại lệ: [[Playbook common - Tiến độ]] là file ghi chép, không phải hướng dẫn → tiêu đề tự do.

### Mục Tuỳ chọn áp dụng

Playbook được mang vào từng dự án / máy / tài khoản theo quy trình cố định ở [[Playbook common - Áp dụng vào dự án]]. Để AI làm đúng mà không cần dặn thêm, mọi file có phần thiết lập phải có mục **Tuỳ chọn áp dụng**:

- Liệt kê **mọi** lựa chọn người áp dụng phải quyết, không chỉ những cái "hay đổi".
- Mỗi dòng: tuỳ chọn · mặc định của Playbook · khi nào nên chọn khác · ai làm / ở đâu (máy, repo, GitHub).
- Thiết lập nào trong file mà không có dòng tương ứng ở đây → coi như tài liệu thiếu, phải bổ sung.
- Đầu mục ghi một dòng link tới quy trình áp dụng.

```markdown
## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
```

### Quy tắc viết

- Tiếng Việt, câu ngắn. Lệnh, tên công cụ, khoá cấu hình giữ nguyên tiếng Anh.
- Được ghi tên công cụ cụ thể và cấu hình mẫu; ghi phiên bản tối thiểu khi tính năng cần.
- Hướng dẫn phải dùng được trên **macOS, Linux (kể cả máy chủ Ubuntu), Windows**. Phần khác nhau giữa các hệ điều hành → để trong thư mục chung của phạm vi đó, file chủ đề link tới.
- Quyền / luật: viết theo hướng **"ai được làm gì"** (cấm mặc định, mở đúng việc), không liệt kê dài những điều cấm.
- Cú pháp lệnh / cấu hình đối chiếu tài liệu chính thức trước khi ghi; chưa kiểm được thì ghi rõ "cần kiểm tra" và thêm vào danh sách cần kiểm trong [[Playbook common - Tiến độ]].
- Script mẫu: chạy thử trước khi ghi khi có thể; ghi lại đã thử những trường hợp nào.
- Mỗi dòng checklist một câu, kiểm được.
- Trong một file, mỗi ý chỉ ở một mục: *Checklist* không chép lại *Quy ước*; *Bẫy* chỉ ghi nguyên nhân / tình huống mà *Quy ước* và *Checklist* chưa nói. Không còn gì mới → bỏ mục đó.
- Viết tối giản, trọng tâm; bỏ câu chỉ nhắc lại ý đã có.
- Không thông tin công ty / khách hàng / hệ thống cụ thể.

## Cách dùng

### Quy trình viết một phần mới

1. Lên kế hoạch: danh sách file, phạm vi từng file, nội dung chung, nguồn cũ để đối chiếu → ghi vào [[Playbook common - Tiến độ]] → chờ xác nhận.
2. Tạo thư mục + bản đồ của phần theo [[#Bản đồ]].
3. Viết từng nhóm 2–3 file, mỗi nhóm chờ xác nhận. Viết xong file nào → thêm dòng vào bản đồ, cập nhật trạng thái trong Tiến độ.
4. Xong phần: rà soát (link gãy, chỗ lệch giữa các file, chạy thử script), ghi kết quả và điểm chưa kiểm được vào Tiến độ; thêm phần vào bảng của [[Playbook v2]].

### Lịch sử và commit kho

Kho Obsidian là repo git → xem một file đã đổi thế nào: `git log --follow -p -- "Playbook v2/<thư mục>/<file>.md"`. Không giữ bản cũ song song trong kho (Playbook cũ là ngoại lệ tạm thời, giữ để đối chiếu rồi dọn).

```
docs(playbook-v2): <tóm tắt thay đổi>

- <file>: <đổi gì, vì sao>
Dự án nên cập nhật: <có / không — đổi tuỳ chọn áp dụng, quy trình hay script>
```

Ghi chú ngoài Playbook: `docs(technical): …`, `notes(<thư mục>): …`.
