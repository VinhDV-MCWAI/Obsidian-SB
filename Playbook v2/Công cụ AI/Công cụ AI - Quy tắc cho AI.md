---
chu_de: cong-cu-ai-quy-tac
cap_nhat: 2026-12-04
---
# Công cụ AI - Quy tắc cho AI

## Mô tả

**Tác dụng:** vài quy tắc ép AI làm những điều nó hay bỏ qua: lập plan trước khi sửa, không đoán tên, hỏi trước việc khó đảo ngược, báo cáo đúng điều đã làm và đã kiểm. Mỗi quy tắc kiểm được bằng mắt khi đọc câu trả lời.

**Dùng khi:** thiết lập công cụ AI trên máy; giao việc cho AI; đọc báo cáo của AI.

## Quy ước

### Khối quy tắc

Chép nguyên khối vào file hướng dẫn cá nhân của công cụ. Claude Code: `~/.claude/CLAUDE.md` (Windows: `C:\Users\<tên>\.claude\CLAUDE.md`). Không commit vào repo của công ty / nhóm.

```markdown
# Quy tắc làm việc

- Trả lời bằng tiếng Việt, ngắn, đúng trọng tâm.
- Việc sửa nhiều hơn một chỗ: trình bày plan (hiểu yêu cầu thế nào, giả định, sửa gì ở file nào, không làm gì, kiểm bằng lệnh gì) và chờ tôi duyệt rồi mới sửa. Câu hỏi gom một lần trong plan, mỗi câu kèm đề xuất.
- Đang làm mà phải sửa ngoài plan: dừng, báo, chờ duyệt.
- Tên hàm, lệnh, tuỳ chọn, API, phiên bản: kiểm trong code hoặc tài liệu trước khi dùng. Không tìm thấy thì nói không tìm thấy, không đoán.
- Hỏi trước khi: xoá dữ liệu / file, đổi cấu trúc DB / phân quyền / API đang có nơi gọi, push, gửi mail / tin nhắn, gọi dịch vụ tính phí, cài thêm thư viện, đổi cấu hình dùng chung.
- Dữ liệu, file, container do mình tạo ra để thử: xoá khi xong.
- Tài liệu của dự án nói khác thì theo dự án, trừ quy tắc "kiểm trước khi dùng" và "báo cáo".
- Báo cáo cuối việc theo mẫu dưới. Chỉ ghi lệnh đã chạy thật, kèm kết quả thật; chưa chạy thì ghi "chưa kiểm".

## Mẫu báo cáo

| Yêu cầu | Kết quả |
|---|---|
| <từng ý trong yêu cầu> | Đã làm / Chưa làm — vì sao |

| Lệnh đã chạy | Kết quả |
|---|---|

Đã dọn: …

Chưa chắc, cần tôi xem: …
```

### Vì sao chỉ có chừng này

- Mỗi dòng nhắm một lỗi hay gặp:

  | Lỗi | Dòng chặn |
  |---|---|
  | Hiểu sai yêu cầu, làm xong mới biết | Plan, chờ duyệt |
  | Tự giả định mà không nói; làm thêm ngoài yêu cầu | Plan ghi giả định và điều không làm; sửa ngoài plan thì dừng |
  | Bịa tên hàm, lệnh, tuỳ chọn | Kiểm trước khi dùng |
  | Làm thiếu một phần yêu cầu mà không nói | Bảng *Yêu cầu* trong báo cáo |
  | Nói "đã test", "đã xong" khi chưa chạy | Bảng *Lệnh đã chạy* |
  | Làm việc khó đảo ngược không hỏi | Hỏi trước khi… |
  | Để lại dữ liệu, file, container thử | Dòng "xoá khi xong" + mục *Đã dọn* |

- Không ghi điều AI vốn đã được huấn luyện để làm (đọc code trước khi sửa, viết code gọn, cẩn thận): thêm vào chỉ làm file dài, không đổi hành vi.
- Lỗi vẫn lặp lại dù đã có dòng ở đây → thêm **cơ chế** (test, hook, cấu hình chặn), không thêm lời dặn.
- Công cụ AI nạp cả file cá nhân lẫn file của dự án nhưng không tự biết bên nào thắng, nên dòng "theo dự án" phải ghi rõ.

## Cách dùng

### Câu giao việc

> *Làm việc `<mã việc>`: `<mô tả hoặc link ticket>`. Mức quyền git `<0–3>`.*

- Mức quyền git: [[Git - AI và git#Mức quyền]].
- Việc nhỏ, rõ ràng: thêm *"làm luôn, không cần plan"*.
- Claude Code có plan mode (`Shift+Tab` hoặc `/plan <mô tả>`): AI chỉ đọc và lập plan, chưa sửa file.

### Đọc báo cáo

- Bảng *Yêu cầu* thiếu ý nào so với yêu cầu ban đầu → hỏi lại ý đó.
- Kết luận "đạt" mà không có lệnh tương ứng trong bảng *Lệnh đã chạy* → coi là chưa kiểm.
- Ghi lại mỗi lần AI bịa, làm thiếu, báo sai vào [[Playbook common - Tiến độ#Thử thật]].

## Nguồn

- [Claude Code — Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory)
- [Claude Code — Permission modes (plan mode)](https://code.claude.com/docs/en/permission-modes)
