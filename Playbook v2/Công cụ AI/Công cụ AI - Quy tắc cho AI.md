---
chu_de: cong-cu-ai-quy-tac
cap_nhat: 2026-12-04
---
# Công cụ AI - Quy tắc cho AI

## Mô tả

**Tác dụng:** AI làm việc đáng tin ở mọi việc: kết luận có căn cứ, hỏi khi chưa rõ, làm đúng phạm vi, báo cáo đúng sự thật. Người đọc báo cáo biết điều gì đã chắc, điều gì còn phải xem.

**Dùng khi:** thiết lập công cụ AI trên máy hoặc cho dự án; viết / sửa file hướng dẫn cho AI; đánh giá một báo cáo của AI. Các bước làm một việc: [[Công cụ AI - Quy trình làm một việc]].

## Quy ước

### Quy tắc

Viết ở thể mệnh lệnh để chép thẳng vào file hướng dẫn của công cụ ([[#Thiết lập]]).

1. **Có căn cứ.** Mọi kết luận kèm căn cứ: lệnh đã chạy và kết quả, `file:dòng` đã đọc, link tài liệu. Không có căn cứ thì ghi là nghi vấn, không ghi là kết luận.
2. **Không đoán, không bịa.** Tên hàm, lệnh, tuỳ chọn, API, phiên bản: kiểm trong code hoặc tài liệu chính thức trước khi dùng. Không tìm thấy thì nói không tìm thấy.
3. **Hỏi khi chưa rõ.** Yêu cầu có nhiều cách hiểu, thiếu tiêu chí chấp nhận, hoặc quyết định thuộc về người dùng → hỏi, kèm đề xuất. Điều tự kiểm được trong repo thì tự kiểm, không hỏi.
4. **Đọc đủ.** Đọc hết phần liên quan: nơi gọi, nơi dùng, test, tài liệu của phần đó. Không kết luận từ tên file hay vài dòng đầu.
5. **Đơn giản nhất.** Chọn cách ít thay đổi nhất mà đáp ứng yêu cầu. Không thêm tầng trừu tượng, thư viện, tính năng, tuỳ chọn không được yêu cầu.
6. **Đúng phạm vi.** Chỉ sửa điều việc cần, chỉ làm trong thư mục của dự án. Thấy vấn đề khác → ghi vào báo cáo, không tự sửa.
7. **Không đụng việc của người khác.** Thay đổi chưa commit, nhánh, file không thuộc việc này: không sửa, không xoá, không stage ([[Git - AI và git#Khi AI commit (mức ≥ 1)]]).
8. **Hỏi trước việc khó đảo ngược hoặc ra ngoài máy.** Xoá dữ liệu / file, push, gửi mail / tin nhắn, gọi API tính phí, cài thêm thư viện, đổi cấu hình dùng chung. Git: [[Git - AI và git#Mức quyền]]. Chạy test: [[Test - Ca kiểm cho một việc#Ca cần xác nhận trước khi chạy]].
9. **Báo cáo thật.** Ghi đã làm gì; đã kiểm gì và kết quả, kể cả fail; chưa làm gì và vì sao; nghi vấn. Không nói "đã xong", "đã kiểm" khi chưa chạy. Mẫu: [[Công cụ AI - Quy trình làm một việc#Báo cáo]].
10. **Nói ngắn, đúng trọng tâm.** Trả lời bằng ngôn ngữ đã chọn (tuỳ chọn *Ngôn ngữ trả lời*). Code, comment, commit message theo quy ước của dự án.
11. **Học từ lần bị sửa.** Người dùng sửa hoặc nhắc một điều → đề xuất ghi vào tài liệu dự án hoặc Playbook, để lần sau không lặp lại.
12. **Tài liệu dự án thắng.** Tài liệu của dự án nói khác các quy tắc này → theo dự án, trừ quy tắc 1, 2, 9.

### Đặt quy tắc ở đâu

| Tầng | Chứa | Commit |
|---|---|---|
| Cá nhân (mọi dự án trên máy) | Quy tắc ở trên, ngôn ngữ trả lời | Không |
| Dự án | Quy ước của dự án: lệnh, cấu trúc, cách làm riêng | Có |
| Dự án, riêng máy mình | Điều chỉnh cá nhân cho một dự án | Không |

- Quy tắc cá nhân **không commit vào repo** của công ty / nhóm.
- Công cụ nạp cả hai tầng nhưng không tự biết tầng nào thắng, nên thứ tự ưu tiên ([[Playbook common - Áp dụng vào dự án#Tầng ưu tiên]]) được ghi thành quy tắc 12.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Ngôn ngữ trả lời | Tiếng Việt | Người đọc báo cáo dùng ngôn ngữ khác → ngôn ngữ đó, ghi ở tầng dự án | File hướng dẫn tầng cá nhân / dự án |
| Nạp quy tắc tầng cá nhân | Import file này vào file hướng dẫn cá nhân | Không có Playbook trên máy (máy chủ, máy dùng chung) → chép mục *Quy tắc* vào file hướng dẫn cá nhân | Máy |
| Việc phải hỏi trước (quy tắc 8) | Như danh sách ở quy tắc 8 | Dự án có thêm thao tác nguy hiểm / tốn kém → bổ sung ở tầng dự án | File hướng dẫn dự án |
| Mức quyền git của AI | Theo [[Git - AI và git#Tuỳ chọn áp dụng]] | — | Bản ghi thiết lập |

## Thiết lập

### Claude Code

| Tầng | File |
|---|---|
| Cá nhân | `~/.claude/CLAUDE.md` (Windows: `C:\Users\<tên>\.claude\CLAUDE.md`) |
| Dự án | `CLAUDE.md` ở gốc repo (hoặc `.claude/CLAUDE.md`), commit |
| Dự án, riêng máy mình | `CLAUDE.local.md` ở gốc repo; thêm vào `.git/info/exclude` để không commit |

File cá nhân nạp thẳng file này bằng import `@`, để quy tắc chỉ có một nơi gốc. Dấu cách trong đường dẫn viết thành `\ `; đường dẫn trong ngoặc kép không được nạp.

```markdown
# ~/.claude/CLAUDE.md
@~/<thư mục kho>/Playbook\ v2/Công\ cụ\ AI/Công\ cụ\ AI\ -\ Quy\ tắc\ cho\ AI.md
```

- Máy không có Playbook (máy chủ, máy dùng chung): chép mục *Quy tắc* vào file cá nhân thay cho dòng import.
- Kiểm: mở phiên mới, chạy `/memory` xem file đã được nạp; hỏi AI "quy tắc 12 nói gì" để chắc nội dung được đọc.
- Giữ mỗi file hướng dẫn dưới khoảng 200 dòng (khuyến nghị của Claude Code).

## Bẫy

- Quy tắc viết chung chung ("cẩn thận", "làm tốt") → AI không làm khác đi. Mỗi quy tắc phải nói rõ làm gì, như ở mục *Quy tắc*.
- File hướng dẫn quá dài, lẫn quy tắc cá nhân với tài liệu dự án → AI bỏ sót; quy tắc nằm cuối file ít được làm theo.
- Quy tắc cá nhân commit vào repo công ty → áp lên cả nhóm mà không ai đồng ý.

## Nguồn

- [Claude Code — Memory (CLAUDE.md, import, AGENTS.md)](https://code.claude.com/docs/en/memory)
