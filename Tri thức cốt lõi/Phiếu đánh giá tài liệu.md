---
loai: mau-danh-gia
cap_nhat: 2026-11-04
---
# Phiếu đánh giá tài liệu

Mỗi tài liệu của bộ sách có một phiếu riêng, lưu ở `Phiếu đánh giá/<số> <tên>.md`. Phiếu tách khỏi tài liệu để trang sách sạch, nhưng vẫn truy được từng thông tin về nguồn. Quy trình dùng phiếu nằm ở [[Kế hoạch bộ sách]], mục 3.

## Ai làm gì

| Người | Việc | Khi nào |
|---|---|---|
| AI viết | Tạo phiếu, ghi các khẳng định và nguồn, tự chấm mục A đến F | Phiên viết |
| AI kiểm chứng | Mở lại từng nguồn, chấm độc lập, ghi lỗi, đưa kết luận | Phiên mới |
| Bạn | Làm phần G, quyết định cuối cùng | Sau kiểm chứng |

Cách đánh dấu: `[x]` đạt, `[ ]` chưa đạt, `[-]` không áp dụng (phải ghi lý do).

## Cách kết luận

| Kết luận | Điều kiện | Việc tiếp theo |
|---|---|---|
| **Đạt** | Mục A và B đạt hết, các mục còn lại không còn lỗi đáng kể | Bạn làm phần G |
| **Sửa** | Có lỗi nhỏ hoặc vài khẳng định thiếu nguồn | Sửa rồi kiểm tra lại đúng chỗ đó |
| **Viết lại** | Sai ở mạch chính, nguồn không tồn tại, hoặc nhiều lỗi ở mục A | Viết lại, kiểm chứng lại từ đầu |

Chỉ cần một nguồn được phát hiện là không có thật, toàn bộ khẳng định trong tài liệu đó phải được kiểm tra lại.

## Nơi tham khảo để tự đối chiếu

| Lĩnh vực | Nơi tra |
|---|---|
| Lịch sử nói chung | Britannica, sách chuyên khảo, website các bảo tàng lớn |
| Lịch sử máy tính | Computer History Museum, IEEE History Center, Engineering and Technology History Wiki (ETHW) |
| Bài báo khoa học | Google Scholar, ACM Digital Library, IEEE Xplore |
| Giao thức, chuẩn | RFC Editor, trang chuẩn của IEEE, W3C, Unicode |
| Công nghệ cụ thể | Tài liệu chính thức của nhà sản xuất, MDN cho công nghệ web |
| Wikipedia | Không dùng làm chứng cứ; đọc phần chú thích để tìm nguồn gốc |

Hỏi một AI khác chỉ giúp tìm chỗ đáng nghi, không chứng minh được điều gì. Câu trả lời đó vẫn phải đối chiếu với nguồn.

## Mẫu phiếu

Chép toàn bộ phần dưới đây sang file phiếu của tài liệu.

```markdown
---
tai_lieu: <số>
ten: <tên tài liệu>
quyen: <số quyển>
muc_kho: thuong | kho | rui-ro-cao
ket_luan: chua-kiem-chung | dat | sua | viet-lai
---
# Phiếu đánh giá — <số> <tên>

## Thông tin

| Mục | Phiên viết | Phiên kiểm chứng |
|---|---|---|
| Ngày | | |
| Model và mức | | |

## A. Độ đúng (bắt buộc đạt hết)

- [ ] Mọi mốc thời gian, tên người, địa điểm đều khớp nguồn
- [ ] Mọi con số đều khớp nguồn, hoặc đã tính lại và ghi cách tính
- [ ] Cơ chế kỹ thuật được mô tả đúng, kể cả ở chỗ đơn giản hoá
- [ ] Không có câu suy đoán được viết như sự thật đã rõ
- [ ] Các khẳng định "đầu tiên", "lớn nhất", "phát minh bởi" đều có ít nhất hai nguồn độc lập
- [ ] Chỗ còn tranh cãi được nói rõ, nêu đủ các phía
- [ ] Không phóng đại vai trò của một người hay một phát minh
- [ ] Không tính ngược thời gian: không gán cho người xưa khái niệm của đời sau

## B. Nguồn (bắt buộc đạt hết)

- [ ] Mọi nguồn đều tồn tại, và đã được mở đọc thật
- [ ] Mỗi khẳng định quan trọng ghi rõ vị trí trong nguồn
- [ ] Nguồn chính ở bậc 1–3 của thang tin cậy
- [ ] Không dùng câu trả lời AI, blog hay tài liệu cá nhân trong kho làm chứng cứ
- [ ] Trong kho chỉ đọc thư mục `Tri thức cốt lõi/`
- [ ] Đã kiểm tra nguồn còn hiệu lực với thông tin có thể thay đổi

## C. Đúng mục đích bộ sách

- [ ] Bắt đầu từ nhu cầu có thật của con người ở thời điểm đó
- [ ] Trả lời được câu hỏi chính ghi trong Danh sách tài liệu
- [ ] Đi đủ mạch: cần gì, làm sao, vướng gì, ai giải quyết, hoạt động ra sao, ứng dụng, vấn đề mới
- [ ] Có phần ứng dụng và tác động đến đời sống, kinh tế, xã hội
- [ ] Nối được với tài liệu trước và dẫn sang tài liệu sau

## D. Người mới đọc hiểu

- [ ] Chỉ dùng những gì các tài liệu trước đã giải thích
- [ ] Mọi khái niệm mới được giải thích ngay lúc xuất hiện
- [ ] Mở đầu bằng chuyện cụ thể, không bằng định nghĩa hay bảng
- [ ] Viết thành văn liền mạch; bảng và sơ đồ chỉ hỗ trợ
- [ ] Thuật ngữ tiếng Anh có giải thích tiếng Việt ở lần đầu

## E. Không cóp nhặt, không nhiễu

- [ ] Tổng hợp từ nhiều nguồn, không bám theo một nguồn duy nhất
- [ ] Không chép đoạn dài; trích dẫn ngắn và có ghi nguồn
- [ ] Mỗi đoạn đều phục vụ mạch của tài liệu, không có chi tiết thừa
- [ ] Không lặp nội dung đã giải thích ở tài liệu khác, chỉ liên kết tới
- [ ] Mỗi tài liệu chỉ nói một việc
- [ ] Không mâu thuẫn với các tài liệu đã duyệt

## F. Phần kỹ thuật (không có thì ghi [-])

- [ ] Code, lệnh, phép tính đã được chạy thật
- [ ] Kết quả chạy được ghi lại, có môi trường và phiên bản

## Bảng khẳng định quan trọng

| # | Khẳng định | Nguồn 1 (tên, vị trí, liên kết) | Nguồn 2 | Mức | AI viết đã mở nguồn | Kiểm chứng |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

Mức: `chac` (đã kiểm chứng), `tranh-cai`, `don-gian-hoa`, `nhan-dinh`.
Kiểm chứng: `khop`, `lech`, `khong-tim-thay`.

## Chỗ còn tranh cãi hoặc chưa kiểm chứng được

## Lỗi phát hiện và cách sửa

| # | Vị trí | Lỗi | Ai phát hiện | Đã sửa |
|---|---|---|---|---|
| 1 | | | | |

## G. Bạn tự kiểm tra

- [ ] Đọc hết mà không bị vấp ở chỗ nào. Chỗ vấp:
- [ ] Tự kể lại nội dung bằng lời của mình, không nhìn tài liệu
- [ ] Trả lời được các câu hỏi Tự kiểm tra
- [ ] Chọn ngẫu nhiên 3 dòng trong bảng khẳng định, tự mở nguồn đối chiếu
  - Dòng ___ : khớp / lệch
  - Dòng ___ : khớp / lệch
  - Dòng ___ : khớp / lệch
- [ ] Tra thêm ở ít nhất một nơi ngoài danh sách nguồn của tài liệu. Nơi tra:
- [ ] Đọc thấy đáng tin và đúng thứ mình muốn có trong bộ sách

## Kết luận

| Người | Kết luận | Ngày | Ghi chú |
|---|---|---|---|
| AI kiểm chứng | | | |
| Bạn | | | |
```
