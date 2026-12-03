---
chu_de: coding-giai-phap-upload
cap_nhat: 2026-12-04
---
# Coding giải pháp - Upload và kho file

## Mô tả

**Tác dụng:** file đi thẳng vào kho lưu trữ đối tượng (S3 hoặc tương đương), được kiểm và quét trước khi dùng; upload đứt giữa chừng tiếp tục được hoặc được dọn, không để file mồ côi.

**Dùng khi:** tính năng có tải file / ảnh lên, xem trước, tải về; nhập CSV / Excel. Lớp bọc kho file là thành phần dùng chung ([[Coding - Chia lớp và phần dùng chung#Thành phần định nghĩa một lần]]). Review soi ở [[Review bảo mật - File và upload]].

## Quy ước

### Luồng

```
Xin link → Gửi file thẳng vào kho → Báo xong → Server kiểm → Quét virus, xử lý nền → Sẵn sàng
   uploading                                    scanning                         ready / blocked
```

- Server cấp **link ký có hạn**; server không chuyển tiếp dữ liệu file.
- Bản ghi DB có trạng thái: `uploading` → `scanning` → `ready`, hoặc `blocked` khi kiểm / quét không đạt. Chỉ `ready` mới xem, tải, gắn vào dữ liệu khác được.
- Kho không cho đọc công khai; xem / tải bằng link ký ngắn hạn (vài phút; video dài thì dài hơn), cấp sau khi kiểm quyền.
- Chỉ người bắt đầu upload mới tiếp tục / huỷ được; người khác → 404.

### Kiểm file

| Kiểm | Ở đâu | Ghi chú |
|---|---|---|
| Dung lượng tối đa, số file mỗi lần, file 0 byte | Giao diện + server + proxy | Ba tầng cùng một giới hạn; proxy trả 413 không qua khung phản hồi |
| Loại file theo **nội dung** (magic bytes), đuôi trong danh sách cho phép | Server, khi báo xong | `Content-Type` do trình duyệt gửi giả được |
| Dung lượng thật = dung lượng đã khai, đủ mọi phần | Server, khi báo xong | Lệch → xoá file, 422 |
| Tên file | Server | Lưu bằng tên sinh ra; tên gốc (đã chuẩn hoá, bỏ `../`, ký tự điều khiển) chỉ giữ trong DB; trùng tên cùng thư mục (không phân biệt hoa thường, chưa xoá) → 422 hoặc thêm hậu tố |
| Ảnh: số điểm ảnh tối đa (~50 triệu), đọc được bằng thư viện ảnh | Việc nền | Chống ảnh "bom giải nén" |
| Virus | Việc nền | Không đạt → `blocked`, không cho tải |
| Metadata ảnh công khai (EXIF vị trí) | Việc nền | Xoá khi dự án yêu cầu |
| CSV / Excel | Server | Mã hoá (UTF-8, BOM, Shift-JIS), dòng trống, cột thiếu, số dòng tối đa; báo lỗi theo dòng |

### File lớn

- Chia phần: ≤ 100 MB gửi một lần; lớn hơn dùng multipart (phần 16–32 MB).
- Một phần lỗi mạng / 5xx → thử lại tối đa 3 lần, chờ tăng dần + ngẫu nhiên nhỏ. Link hết hạn → xin link mới cho phần đó.
- Lỗi khác / hết lượt thử → dừng, **giữ phần đã gửi**. Tiếp tục: chỉ gửi phần thiếu, kiểm đúng cùng một file (tên + dung lượng + thời điểm sửa).
- Lỗi kiểm toàn vẹn (mã kiểm phần sai) → không thử lại, báo ngay.
- Huỷ → server huỷ upload, kho xoá phần đã gửi. Bỏ dở → luật vòng đời của kho dọn upload treo ([[#Thiết lập]]) + việc định kỳ dọn bản ghi `uploading` quá 24 giờ ([[Coding giải pháp - Việc nền và dữ liệu dở dang]]).

### Xử lý nền và xem trước

- Ảnh nhỏ, kích thước, thời lượng video đọc trong việc nền, có giới hạn thời gian (60 s). Không đọc được → file vẫn dùng được, chỉ thiếu ảnh nhỏ, ghi log.
- Công cụ media (ffmpeg) chỉ cho đọc định dạng thông thường: file giả dạng danh sách phát có thể trỏ tới file khác trên máy.
- Lệnh xử lý bù cho file cũ chạy lặp lại an toàn.
- Xem trước: ảnh, PDF, video, nhạc, chữ thuần nhỏ. File chữ hiện dạng **chữ thuần**. HTML / SVG / XML không xem trước; tải về với `Content-Disposition: attachment` hoặc từ tên miền riêng.

### Xoá file

- DB trước, kho sau: xoá file trong kho **sau** khi DB lưu xong; DB lỗi thì file còn nguyên.
- Lưu file mới rồi DB lỗi → xoá file trong nhánh lỗi, hoặc để việc dọn định kỳ xoá file không có bản ghi.
- Thùng rác dựa vào phiên bản của kho: [[Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi#Thùng rác bằng phiên bản của kho file]].

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Đường đi của file | Trình duyệt → kho bằng link ký | File nhỏ, ít, dự án không có kho đối tượng → qua server, lưu đĩa / kho | Lớp bọc kho file |
| Quét virus | Bật khi file được người khác tải về | Chỉ người tải lên tự xem lại → tắt | Việc nền |
| Công cụ quét | ClamAV (clamd) trong worker | Dùng AWS → GuardDuty Malware Protection for S3 | Hạ tầng |
| Giới hạn dung lượng | 20 MB ảnh / tài liệu; 2 GB video | Theo nghiệp vụ | Hằng số + proxy |
| Hạn link xem / tải | 5 phút | Video dài → bằng thời lượng | Cấu hình |

## Thiết lập

S3 và tương thích (MinIO, R2):
- File nhỏ: link ký **POST** có điều kiện `content-length-range` → kho tự chặn file vượt cỡ (S3, MinIO). R2 không có link ký POST → dùng link ký PUT có ký kèm `Content-Length`. Link ký PUT không ký `Content-Length` thì không giới hạn được dung lượng; lúc báo xong vẫn kiểm dung lượng thật.
- File lớn: `CreateMultipartUpload` → ký link `UploadPart` cho từng phần → `CompleteMultipartUpload`; huỷ bằng `AbortMultipartUpload`.
- Luật vòng đời dọn upload treo:

```json
{ "Rules": [ { "ID": "abort-incomplete", "Status": "Enabled", "Filter": {},
  "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 1 } } ] }
```

Kiểm loại theo nội dung: `finfo` / luật `mimes` của Laravel (PHP), `filetype` hoặc `python-magic` (Python), `file-type` (Node).

Luật vòng đời, điều kiện POST ký **chưa chạy thử** trên MinIO / R2.

## Bẫy

- Giới hạn dung lượng chỉ đặt ở một tầng → lỗi 413 khó hiểu từ proxy, hoặc file khổng lồ lọt vào kho.
- Dùng file ngay khi báo xong, trước khi quét → file độc đã được người khác tải.
- SVG chứa script hiển thị trực tiếp → XSS.
- Thêm ffmpeg vào image ứng dụng → image nặng gần gấp đôi; tách worker media riêng.
- Tên file tiếng Việt trong ZIP hỏng khi giải nén trên hệ điều hành khác.

## Nguồn

- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [AWS S3 — Uploading objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [AWS S3 — Multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
- [ClamAV](https://docs.clamav.net/)
- [GuardDuty Malware Protection for S3](https://docs.aws.amazon.com/guardduty/latest/ug/gdu-malware-protection-s3.html)
