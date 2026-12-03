---
chu_de: cong-cu-ai-quy-trinh
cap_nhat: 2026-12-04
---
# Công cụ AI - Quy trình làm một việc

## Mô tả

**Tác dụng:** mọi việc giao cho AI đi qua cùng các bước: hiểu đúng, có plan được duyệt, làm có tiến độ, cập nhật đủ phần liên quan, tự kiểm, dọn sạch, báo cáo thật. Việc dở dang được phiên khác làm tiếp mà không mất thông tin.

**Dùng khi:** giao cho AI một việc (tính năng, sửa lỗi, refactor, tài liệu); AI tự lập kế hoạch; tiếp tục việc dở ở phiên mới. Quy tắc áp cho mọi bước: [[Công cụ AI - Quy tắc cho AI]].

## Quy ước

### Các bước

1. **Nhận việc.** Đọc câu giao việc, tiêu chí chấp nhận, ticket. Xác định phạm vi: làm gì, không làm gì. Chưa rõ → hỏi.
2. **Nạp ngữ cảnh vừa đủ.** Đọc file hướng dẫn của dự án, đi theo bản đồ tới đúng tài liệu cần ([[Playbook v2#Cách đọc]]). Đọc code liên quan: nơi sẽ sửa, nơi gọi, nơi dùng, test đang có. Không đọc cả repo.
3. **Lập plan** theo [[#Plan]].
4. **Chờ xác nhận.** Không sửa file trước khi plan được duyệt (tuỳ chọn *Plan phải được duyệt trước khi làm*).
5. **Làm từng bước của plan.** Xong bước nào đánh dấu bước đó. Gặp vấn đề → ghi vào plan; trong phạm vi thì sửa, ngoài phạm vi thì để báo cáo. Phải làm khác plan → dừng, cập nhật plan, báo lại.
6. **Cập nhật phần liên quan trong cùng thay đổi:** test ([[Test - Ca kiểm cho một việc]]), tài liệu / README / file hướng dẫn cho AI, `.env.example`, bản dịch, hook / CI. Danh sách nơi phải thêm / xoá theo: [[Review mã nguồn - Code thừa, xoá và thêm đủ]].
7. **Tự kiểm.** Chạy lệnh kiểm của dự án; review theo [[Review quy trình - Các bước review]]. Việc lớn: review ở phiên mới ([[Review quy trình - Các bước review#Bước 4. Tầng AI]]).
8. **Dọn.** Xoá file tạm, log debug, code bị comment, thử nghiệm bỏ dở. Plan: chuyển phần cần giữ vào mô tả PR. Worktree: [[Git - AI và git#Mỗi việc một phiên, một nhánh, một thư mục]].
9. **Báo cáo** theo [[#Báo cáo]].
10. **Ghi bài học.** Điều người dùng sửa / nhắc, lệnh hay, bẫy mới gặp → đề xuất thêm vào tài liệu dự án (riêng dự án) hoặc Playbook (dùng chung). Người dùng duyệt rồi mới ghi; không sửa Playbook khi đang làm việc của dự án.

Commit, push, PR theo mức quyền: [[Git - AI và git#Mức quyền]].

### Plan

- Việc nhỏ, rõ ràng (một chỗ sửa, không đổi hành vi chung): plan vài dòng ngay trong tin nhắn.
- Việc còn lại: plan theo mẫu dưới. Claude Code: dùng plan mode (`Shift+Tab` tới chế độ plan, hoặc gõ `/plan <mô tả>`); ở chế độ này AI chỉ đọc và lập plan, chưa sửa file.
- Việc kéo dài nhiều phiên: plan ghi ra file (tuỳ chọn *Nơi lưu plan*), để phiên sau đọc tiếp.

```markdown
# Plan — <mã việc>: <tên việc>

## Mục tiêu và tiêu chí chấp nhận
- <tiêu chí 1>

## Hiện trạng
- <file:dòng> — <đang làm gì>

## Thay đổi
- [ ] <file / phần> — <sửa gì>
- [ ] Test: <ca, mức> (kế hoạch test theo Test - Ca kiểm cho một việc)
- [ ] Phần liên quan: <tài liệu, .env.example, bản dịch…>

## Rủi ro và quay lui
- <điều có thể hỏng> — <cách phát hiện, cách quay lui>

## Câu hỏi cần người dùng trả lời
- <câu hỏi>

## Vấn đề gặp khi làm
- <ngày> — <vấn đề> — <đã xử lý / để báo cáo>
```

### Phiên và ngữ cảnh

- **Mỗi việc một phiên mới.** Xong việc → phiên mới cho việc sau (Claude Code: `/clear`). Nhiều việc song song: [[Git - AI và git#Mỗi việc một phiên, một nhánh, một thư mục]].
- Phiên dài bị tóm tắt tự động khi gần đầy ngữ cảnh. Sau khi tóm tắt, Claude Code đọc lại file hướng dẫn của dự án và plan, nhưng **lời dặn chỉ nằm trong hội thoại có thể mất** → điều đã thoả thuận ghi vào plan hoặc file hướng dẫn, không chỉ nói trong chat.
- Muốn tóm tắt chủ động, giữ đúng phần quan trọng: `/compact <giữ gì>`, ví dụ `/compact giữ plan và các quyết định về API`.
- Quay lại trạng thái trước: `/rewind` (hoặc `Esc` hai lần). Chỉ khôi phục file AI sửa bằng công cụ sửa file, **không** khôi phục thay đổi do lệnh shell (cài gói, migration, `git`) → việc đó dùng git.
- Làm tiếp việc dở: `claude --continue` (phiên gần nhất) hoặc `/resume`. Phiên mới hoàn toàn thì đọc plan + `git status` + `git diff` trước khi làm tiếp.

### Chọn model

- Lập plan, thiết kế, lỗi khó, review → model mạnh nhất, mức suy nghĩ cao.
- Việc lặp lại, đã rõ cách làm (đổi tên hàng loạt, viết test theo mẫu có sẵn, cập nhật tài liệu) → model nhanh, rẻ hơn.
- Claude Code: đổi model bằng `/model`; bí danh `opusplan` dùng Opus khi ở plan mode, Sonnet khi làm. Mức suy nghĩ: `/effort low|medium|high|xhigh|max`. Subagent đặt model riêng bằng trường `model` trong file subagent. Danh sách bí danh đổi theo phiên bản → xem `/model`.

### Báo cáo

```markdown
## Báo cáo — <mã việc>

**Đã làm:** <tóm tắt thay đổi; commit / nhánh / PR nếu có>

**Đã kiểm:**
| Lệnh / thao tác | Kết quả |
|---|---|
| <npm test> | <đạt 120/120> |

**Chưa làm / bỏ qua:** <việc, lý do>

**Nghi vấn, cần người kiểm kỹ:** <điều chưa đủ căn cứ, phần luôn cần người>

**Đề xuất ghi lại:** <bài học cho tài liệu dự án / Playbook>
```

Mục *Đã kiểm* chỉ ghi lệnh đã chạy thật. Báo cáo review dùng mẫu riêng: [[Review quy trình - Checklist và báo cáo]].

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Plan phải được duyệt trước khi làm | Có, trừ việc nhỏ rõ ràng | Người dùng nói "làm luôn" trong câu giao việc | File hướng dẫn dự án |
| Bắt đầu phiên ở plan mode | Không; người dùng chọn theo việc | Dự án nhiều rủi ro → `permissions.defaultMode: "plan"` trong `.claude/settings.json` | Repo |
| Nơi lưu plan | Plan mode của Claude Code (`~/.claude/plans/`); việc nhiều phiên → `.plans/<mã việc>.md` ở gốc repo, thêm vào `.git/info/exclude` | Nhóm muốn lưu plan cùng code → thư mục trong repo, commit | Máy / repo |
| Review ở phiên mới | Việc có đổi hành vi hoặc nhiều file | Việc chỉ đổi tài liệu → tự review trong phiên | File hướng dẫn dự án |
| Model | Mạnh nhất cho plan / review; nhanh hơn cho việc lặp lại; Claude Code: `opusplan` | Hết ngân sách sử dụng → model nhanh cho mọi việc, plan vẫn duyệt kỹ | Máy |
| Ghi bài học | Đề xuất trong báo cáo, người dùng duyệt rồi ghi | — | — |

## Cách dùng

### Câu giao việc

> *Làm việc `<mã việc>`: `<mô tả hoặc link ticket>`. Theo `Playbook v2/Công cụ AI/Công cụ AI - Quy trình làm một việc.md`. Mức quyền git `<0–3>`.*

Thêm khi cần: *"làm luôn, không cần duyệt plan"*, *"chỉ lập plan"*, *"tiếp tục theo `.plans/<mã việc>.md`"*.

Mang Playbook vào dự án (thiết lập theo một file Playbook) dùng câu giao việc riêng: [[Playbook common - Áp dụng vào dự án#Câu giao việc]].

## Bẫy

- Plan được duyệt nhưng làm lệch dần qua từng bước, báo cáo vẫn nói "theo plan".
- Phiên dài bị tóm tắt, ràng buộc chỉ nói trong chat bị mất, AI làm ngược điều đã thoả thuận.
- AI viết code rồi tự review trong cùng phiên → lặp lại đúng cách hiểu sai lúc viết.
- `/rewind` sau khi đã chạy migration / cài gói → file trở lại nhưng DB và thư viện thì không.
- Sửa code mà quên test, tài liệu, `.env.example` → PR qua CI nhưng người sau không chạy được.

## Nguồn

- [Claude Code — Permission modes (plan mode)](https://code.claude.com/docs/en/permission-modes)
- [Claude Code — Context window, compaction](https://code.claude.com/docs/en/context-window)
- [Claude Code — Checkpointing](https://code.claude.com/docs/en/checkpointing)
- [Claude Code — Sessions](https://code.claude.com/docs/en/sessions)
- [Claude Code — Model configuration](https://code.claude.com/docs/en/model-config)
