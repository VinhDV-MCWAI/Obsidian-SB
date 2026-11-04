---
loai: ke-hoach
trang_thai: dang-dung
cap_nhat: 2026-11-04
---
# Kế hoạch bộ sách

File này nói **vì sao và viết thế nào**. Toàn bộ tài liệu cần viết nằm ở [[Danh sách tài liệu]]. Tiến độ và ghi chú tiếp tục nằm ở [[Ghi chú tiến độ]]. Tiêu chí kiểm tra từng tài liệu nằm ở [[Phiếu đánh giá tài liệu]].

**AI đọc file này trước khi làm bất kỳ tài liệu nào, và phải làm đúng phần nhắc nhở ở mục 4.**

## Phạm vi đọc của AI

Thư mục `Tri thức cốt lõi/` là phần do AI viết, tách biệt với toàn bộ phần còn lại do bạn tự viết. Tài liệu cá nhân chưa được kiểm chứng, nên AI không dùng chúng khi viết sách. Việc này cũng tránh tốn token vào những tài liệu không cần thiết.

- **Trong kho, AI chỉ đọc thư mục này.** Không mở, tìm kiếm hay liệt kê bất kỳ thư mục nào khác (`Technical/`, `Playbook/`, `Testing/`, `Job/`, `Memories Of Life/`...), kể cả khi thấy có liên quan.
- **Nguồn của sách là nguồn uy tín bên ngoài**, theo thang tin cậy ở mục 5.
- **Không đọc `Đối chiếu với tài liệu cá nhân.md`** khi viết hay kiểm chứng. File đó chỉ dùng khi bạn yêu cầu đối chiếu.
- **Đọc vừa đủ:** ở [[Danh sách tài liệu]] chỉ tìm đúng dòng của tài liệu đang làm và hai dòng liền kề; ở các tài liệu đã viết chỉ đọc tài liệu trước đó và những tài liệu cần liên kết tới.

Việc đối chiếu với tài liệu cá nhân để sau, khi bạn yêu cầu. Nếu sách đạt chất lượng, bạn có thể rút gọn phần cá nhân dựa trên sách.

## 1. Bộ sách này là gì

Đây là **bộ sách tri thức về lịch sử hình thành, phát triển và ứng dụng công nghệ thông tin của nhân loại**. Sách bắt đầu từ những nhu cầu nguyên thuỷ nhất, rồi lần theo từng vấn đề, từng phát minh và từng bước cải tiến cho đến công nghệ hiện đại.

Đây không đơn thuần là sách học lập trình, phần cứng hay khoa học máy tính. Các kiến thức đó xuất hiện như một phần của câu chuyện: con người đã cần gì, đã nghĩ ra gì, và điều đó đã thay đổi thế giới ra sao.

Sách hướng đến tri thức chung của nhân loại, không chứa trải nghiệm hay dự án cá nhân. Người chưa biết gì đọc từ đầu vẫn hiểu. Người có kinh nghiệm có thể mở thẳng quyển mình cần.

Bộ sách đi theo hai trục:

- **Phần Một đọc theo thời gian:** chuyện gì xảy ra, vì sao, ai làm, rồi vấn đề gì nảy sinh tiếp.
- **Từ Phần Hai trở đi đọc theo từng bộ phận:** phóng to từng thứ (bộ nhớ, CPU, mạng, database...). Mỗi bộ phận vẫn kể lịch sử riêng của nó, từ dạng đơn giản nhất đến hiện đại.

Quyển 26 (Viết phần mềm) và Quyển 29 (Review, QA) nằm trong bộ sách và viết theo góc lịch sử: con người đã học cách làm phần mềm ra sao.

**Bộ kỹ năng nghề** là một bộ riêng, gồm Quyển 33. Bộ này phục vụ việc chứng minh năng lực trong công việc và phỏng vấn, không thuộc mạch lịch sử, nhưng dùng chung quy trình chất lượng. Khi chấm phiếu, các tiêu chí lịch sử ở mục C được ghi `[-]`.

## 2. Cách viết (áp dụng cho mọi tài liệu)

**Sợi chỉ xuyên suốt:**

```text
Con người cần gì → làm bằng cách nào → cách đó vướng gì → ai đã giải quyết ra sao
→ giải pháp mới hoạt động thế nào → được ứng dụng và thay đổi thế giới ra sao
→ nó lại sinh ra vấn đề gì → (sang tài liệu sau)
```

**Quy tắc:**

1. Mỗi tài liệu chỉ dùng những gì các tài liệu trước đã giải thích. Khái niệm mới phải được giải thích ngay lúc xuất hiện.
2. Bắt đầu bằng chuyện cụ thể, rồi mới đến khái niệm. Không mở đầu bằng định nghĩa hay bảng.
3. Viết thành đoạn văn liền mạch như sách. Bảng và sơ đồ chỉ để hỗ trợ, không thay cho lời giải thích.
4. Mỗi tài liệu một việc, không gom nhiều chủ đề. Dài cũng được, nhưng không lan man.
5. Thuật ngữ tiếng Anh giữ nguyên kèm giải thích tiếng Việt ở lần đầu.
6. Không phóng đại vai trò của một người hay một phát minh. Phát minh thường có nhiều người đóng góp, và phải nói rõ điều đó.

**Khung một tài liệu:**

| Mục | Nội dung |
|---|---|
| Ở tài liệu trước | Một đoạn ngắn nối mạch |
| Câu chuyện | Bối cảnh, con người, nhu cầu lúc đó |
| Giải pháp | Nó là gì, hoạt động ra sao, giải thích từ dễ đến khó |
| Ứng dụng và tác động | Được dùng vào việc gì, đã thay đổi đời sống, kinh tế, xã hội ra sao |
| Vấn đề mới | Vì sao chưa đủ, dẫn sang tài liệu sau |
| Đào sâu | Phần dành cho người muốn hiểu kỹ hơn (có thể bỏ qua) |
| Ngày nay còn thấy nó ở đâu | Nối với thế giới hiện tại |
| Tự kiểm tra | Vài câu hỏi |
| Nguồn | Nguồn tham khảo đã đọc |

## 3. Quy trình làm việc

Làm **từng tài liệu một**, theo số thứ tự trong [[Danh sách tài liệu]]. Câu lệnh: *"Làm tài liệu số 001 theo Kế hoạch bộ sách"*.

**Phiên viết:**

1. Đọc file này, [[Ghi chú tiến độ]] và [[Phiếu đánh giá tài liệu]].
2. Gửi khối nhắc nhở đầu phiên (mục 4). Model không khớp thì hỏi bạn trước khi làm tiếp.
3. Tìm nguồn uy tín bên ngoài, chốt danh sách nguồn (mục 5).
4. Gửi dàn ý và danh sách nguồn để bạn xác nhận.
5. Viết tài liệu. Đồng thời tạo phiếu `Phiếu đánh giá/<số> <tên>.md` từ mẫu, ghi từng khẳng định quan trọng kèm nguồn.
6. Tự chấm theo phiếu, sửa những gì chưa đạt.
7. Gửi khối nhắc nhở cuối phiên.

**Phiên kiểm chứng (phiên mới, không tham gia viết):**

8. Bạn nói: *"Kiểm chứng tài liệu số 001 theo Phiếu đánh giá"*.
9. AI mở lại từng nguồn, đối chiếu từng khẳng định, tìm lỗi, ghi kết quả vào phiếu và nêu kết luận.
10. Có lỗi thì sửa, ghi lại ở phiếu. Lỗi nặng thì kiểm chứng lại sau khi sửa.

**Bạn duyệt:**

11. Bạn tự kiểm tra theo phần dành cho người đọc trong phiếu.
12. **Bạn chưa xác nhận thì không sang tài liệu tiếp theo.**
13. Đánh dấu ô trong [[Danh sách tài liệu]], ghi vào nhật ký ở [[Ghi chú tiến độ]].

Tài liệu đầu tiên là bản mẫu: duyệt xong giọng văn và độ sâu thì các tài liệu sau theo đúng như vậy.

Không sửa bất kỳ file nào ngoài thư mục này.

## 4. Nhắc nhở về model

Model và mức effort chỉ giúp suy luận tốt hơn, **không đảm bảo thông tin đúng**. Độ đúng đến từ quy trình ở mục 5.

**Chọn theo mức khó của tài liệu:**

| Mức khó | Gồm | Phiên viết | Phiên kiểm chứng |
|---|---|---|---|
| Thường | Kể lịch sử, khái niệm phổ biến | Opus 5.5, mức high | Opus 5.5, mức high trở lên, hoặc Fable 5.1 |
| Khó | Cơ chế phức tạp, lịch sử có nhiều tranh cãi | Opus 5.5 mức xhigh, hoặc Fable 5.1 | Fable 5.1 nếu có, không thì Opus 5.5 mức xhigh |
| Rủi ro cao | Bảo mật, tiền, toàn vẹn dữ liệu | Như mức Khó | Như mức Khó, và nên nhờ người có kinh nghiệm đọc |

- Không viết ở mức medium. Chỉ dùng mức max khi high hoặc xhigh chưa đủ.
- Việc đơn giản (đánh dấu tiến độ, đổi tên file) dùng Sonnet 5.5.
- Gõ `/model` để xem tài khoản có model nào. Không có Fable 5.1 thì dùng Opus 5.5.
- Bảng này ghi nhận ngày 2026-11-04. Khi có model mới, AI phải nói ra và hỏi bạn có đổi không.

**Khối nhắc nhở đầu phiên (AI gửi trước khi làm):**

```text
Tài liệu: <số> <tên> — Quyển <n>
Vai trò phiên này: Viết / Kiểm chứng
Phạm vi: chỉ đọc thư mục Tri thức cốt lõi và nguồn uy tín bên ngoài
Mức khó: Thường / Khó / Rủi ro cao
Model đề nghị: <model, mức>. Phiên này đang chạy: <model>
Tài liệu trước đó: <đã duyệt chưa>
```

**Khối nhắc nhở cuối phiên (AI gửi sau khi viết xong):**

```text
Đã viết: <số> <tên>. Phiếu: <đường dẫn>
Bước tiếp theo: mở phiên mới, chọn <model, mức>, gõ "Kiểm chứng tài liệu số <số> theo Phiếu đánh giá"
Sau kiểm chứng: bạn chọn 3 khẳng định trong phiếu và tự đối chiếu với nguồn
Việc cần bạn duyệt: <liệt kê chỗ còn tranh cãi hoặc chưa kiểm chứng được>
```

## 5. Đảm bảo chất lượng

AI có thể viết sai rất trôi chảy, và có thể tạo ra nguồn không có thật. Vì vậy mọi thông tin phải **truy được về nguồn**, và người đọc phải tự kiểm tra được.

**Bảy quy tắc:**

1. **Chốt nguồn trước khi viết.** Mỗi tài liệu chọn nguồn đáng tin theo thang bên dưới.
2. **Khẳng định quan trọng phải có nguồn đã thực sự mở đọc**, ghi rõ vị trí. Mốc thời gian, tên người, con số, cơ chế đều tính là khẳng định quan trọng. Không kiểm chứng được thì bỏ đi hoặc ghi rõ "chưa kiểm chứng".
3. **Phân biệt mức chắc chắn:** đã kiểm chứng, còn tranh cãi, cách nói đơn giản hoá, nhận định của người viết.
4. **Kiểm chứng ở phiên riêng,** không để người viết tự chấm cho mình. Cách này không bắt được mọi lỗi, nên vẫn cần quy tắc 6 và 7.
5. **Chạy thử phần kỹ thuật:** code, lệnh, phép tính phải chạy thật, ghi kết quả.
6. **Bạn kiểm tra ngẫu nhiên** theo phiếu.
7. **Nhờ người có kinh nghiệm** đọc các tài liệu rủi ro cao.

**Thang tin cậy của nguồn:**

| Bậc | Loại | Ví dụ | Dùng thế nào |
|---|---|---|---|
| 1 | Nguồn gốc | Bài báo gốc, bằng sáng chế, chuẩn kỹ thuật (RFC, IEEE), hiện vật | Dùng trực tiếp |
| 2 | Học thuật | Sách chuyên khảo, giáo trình, bách khoa có biên tập như Britannica | Dùng trực tiếp |
| 3 | Tổ chức uy tín | Bảo tàng (Computer History Museum, British Museum), IEEE, ACM, tài liệu chính thức của nhà sản xuất | Dùng trực tiếp |
| 4 | Tổng hợp mở | Wikipedia | Chỉ để tìm nguồn, đọc tiếp nguồn nó dẫn |
| 5 | Blog, diễn đàn, video, tóm tắt | | Chỉ để tìm hướng, không dùng làm chứng cứ |
| Không dùng | Câu trả lời của AI, tài liệu cá nhân trong kho | | Không dùng làm nguồn |

Mốc lịch sử và khẳng định "đầu tiên", "phát minh bởi" cần **ít nhất hai nguồn độc lập** từ bậc 1–3. Hai nguồn cùng chép từ một chỗ chỉ tính là một.

**Tránh cóp nhặt và nhiễu thông tin:**

- Tổng hợp từ nhiều nguồn rồi viết lại theo mạch của sách, không chép đoạn dài. Trích dẫn thì ngắn và ghi nguồn.
- Chi tiết nào không phục vụ mạch của tài liệu thì bỏ.
- Mỗi sự thật chỉ giải thích kỹ ở một nơi, nơi khác liên kết tới.
- Sửa lỗi nào thì ghi vào phiếu của tài liệu đó.

## 6. Độ tin cậy của sách

Sách tổng hợp từ nguồn uy tín, nhưng bản thân nó không phải nguồn gốc. Mức tin cậy của từng tài liệu nằm ở phiếu đánh giá của tài liệu đó: chỉ tin tài liệu đã có kết luận **Đạt**, và khi cần chắc chắn thì đọc thẳng nguồn được dẫn.
