---
chu_de: git-review
cap_nhat: 2026-12-02
---
# Git - Review và duyệt

## Mô tả

**Tác dụng:** review trên PR bắt được lỗi logic, thiết kế, rủi ro mà công cụ tự động không thấy; góp ý rõ ràng, phản hồi nhanh, duyệt đúng lúc.

**Dùng khi:** được nhờ review; nhận góp ý trên PR của mình; thiết lập AI review cho repo. File này nói **cách review trên git / GitHub**. Soi gì, lập checklist, báo cáo thế nào: [[Review]].

## Quy ước

### Thứ tự trước khi người review

1. CI xanh ([[Git - CI]]).
2. Tác giả **tự review** theo [[Review quy trình - Các bước review]]; đọc diff trên GitHub như người lạ; bình luận trước ở chỗ cần giải thích.
3. AI review xong, tác giả đã xử lý góp ý của AI ([[#AI review]]).
4. Chuyển *Ready for review* ([[Git - Pull request#Cách dùng]]).

### Người review

- Người duyệt bắt buộc: theo `CODEOWNERS` và số lượng trong ruleset ([[Git - Bảo vệ nhánh và quyền#Ai được làm gì trên nhánh nào]]).
- Phản hồi trong **1 ngày làm việc** (tuỳ chọn *Thời gian phản hồi review*). Không kịp → nói thời điểm sẽ xem, hoặc chuyển người khác.
- Phạm vi: **thay đổi trong diff và ảnh hưởng của nó**. Vấn đề có sẵn ngoài diff → tạo issue riêng, không chặn PR.
- Không bắt bẻ thứ formatter / linter đã lo.
- Thay đổi giao diện hoặc luồng phức tạp → chạy thử ở máy: `gh pr checkout <số>`.
- Người review không tự push vào nhánh của tác giả khi chưa báo.

### Cách góp ý

Mở đầu mỗi góp ý bằng nhãn để tác giả biết mức độ:

| Nhãn | Nghĩa | Chặn merge? |
|---|---|---|
| `blocking:` | Phải sửa: lỗi, rủi ro, sai yêu cầu | Có |
| `question:` | Cần tác giả giải thích | Đến khi có câu trả lời |
| `suggestion:` | Đề xuất cách tốt hơn | Không |
| `nit:` | Chi tiết nhỏ | Không |
| `praise:` | Ghi nhận chỗ làm tốt | Không |

- Góp ý vào code, không vào người. Nói **lý do** và **đề xuất**.
- Sửa nhỏ → dùng khối *suggestion* của GitHub để tác giả bấm áp dụng:

````markdown
```suggestion
const total = applyCoupon(subtotal, coupon) + tax(subtotal);
```
````

### Trạng thái review

| Chọn | Khi |
|---|---|
| **Approve** | Không còn `blocking:` / `question:` chưa trả lời (còn `nit:` vẫn duyệt được) |
| **Request changes** | Có ít nhất một `blocking:` |
| **Comment** | Chỉ hỏi / góp ý, chưa kết luận |

### Tác giả xử lý góp ý

- Trả lời **mọi** góp ý: sửa (commit mới, trả lời "Đã sửa ở `<sha>`"), hoặc giải thích vì sao không sửa.
- Người mở hội thoại bấm *Resolve*. Tác giả chỉ tự resolve khi sửa **đúng** như đề xuất (tuỳ chọn *Ai resolve hội thoại*). Ruleset bắt buộc resolve hết trước khi merge.
- Sửa xong → yêu cầu review lại: `gh pr edit <số> --add-reviewer <user>` hoặc nút re-request.

### Điều kiện để duyệt

- [ ] CI xanh; mô tả PR đủ ([[Git - Pull request#Mẫu mô tả PR]]).
- [ ] Thay đổi đúng một việc, không có thay đổi ngoài phạm vi.
- [ ] Hiểu được thay đổi làm gì, vì sao; đối chiếu được với ticket / yêu cầu.
- [ ] Có test cho hành vi mới / lỗi đã sửa.
- [ ] Tài liệu, `.env.example`, việc cần làm khi triển khai đã ghi.
- [ ] Không còn `blocking:` hay `question:` chưa xử lý.

### AI review

- Chạy **sau khi tác giả tự review, trước khi người review**. Tác giả đọc kết quả, sửa hoặc ghi lý do bỏ qua; không chuyển nguyên kết quả AI cho người review.
- AI review là **góp ý**, không phải duyệt: không tính vào số người duyệt bắt buộc.
- Cho AI đủ ngữ cảnh: ticket / yêu cầu, tài liệu liên quan, phạm vi diff, rủi ro đã biết; yêu cầu nêu kịch bản kiểm tra thực tế, không chỉ lỗi cú pháp.
- **Code công ty chỉ gửi cho công cụ AI công ty cho phép.** Không rõ → hỏi trước (tuỳ chọn *Được gửi code cho dịch vụ AI nào*).

| Cách | Chạy ở | Ghi chú |
|---|---|---|
| Lệnh review của dự án trên máy (skill `project-review`: [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]]); thêm lệnh có sẵn như Claude Code `/code-review`, `/security-review` | Máy, trước khi push / mở PR | Lệnh có sẵn không cần cấu hình repo |
| GitHub Copilot code review | PR trên GitHub | Gán Copilot làm reviewer; có thể tự gán qua ruleset. Cần gói Copilot |
| GitHub Action của công cụ AI (ví dụ `anthropics/claude-code-action`) | CI, mỗi PR | Cần secret API key: [[Git - CI]] |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Số người duyệt, CODEOWNERS | Theo [[Git - Bảo vệ nhánh và quyền#Tuỳ chọn áp dụng]] | — | GitHub |
| Thời gian phản hồi review | 1 ngày làm việc | — | Quy ước nhóm |
| Nhãn mức độ góp ý | Như [[#Cách góp ý]] | Nhóm có quy ước riêng | Quy ước nhóm |
| Ai resolve hội thoại | Người mở hội thoại | Nhóm cho tác giả tự resolve | Quy ước nhóm |
| AI review | Có, lệnh review trên máy | Thêm Copilot / Action khi nhóm dùng | Máy / GitHub |
| Được gửi code cho dịch vụ AI nào | Hỏi trước với code công ty | Repo cá nhân → tự quyết | Quy ước công ty |
| AI review tự động trên mọi PR | Không | Nhóm muốn mọi PR có AI review | GitHub |
| Bắt buộc chạy thử ở máy với thay đổi giao diện | Có | — | Quy ước nhóm |

## Cách dùng

```bash
gh pr list --search "review-requested:@me"   # PR đang chờ mình review
gh pr checkout <số>                          # lấy về chạy thử
gh pr diff <số>
gh pr review <số> --approve
gh pr review <số> --request-changes --body "blocking: ..."
gh pr review <số> --comment --body "question: ..."
```

## Bẫy

- Duyệt "LGTM" khi chưa đọc → ruleset bắt người duyệt mất ý nghĩa.
- PR quá lớn → người review đọc lướt; trả lại, đề nghị tách ([[Git - Pull request#Quy ước]]).
- Góp ý mơ hồ ("chỗ này chưa ổn") không lý do, không đề xuất → qua lại nhiều vòng.
- AI review trả về hàng chục góp ý nhỏ → mọi người bỏ qua luôn góp ý quan trọng; yêu cầu AI chỉ báo mức `blocking` / `question`, nit để riêng.
- Resolve hội thoại khi chưa sửa → ruleset coi như đã xong.

## Công cụ

- GitHub: review theo dòng, suggestion, re-request review.
- GitHub CLI: `gh pr review`, `gh pr checkout`, `gh pr diff`.
- AI: Claude Code, GitHub Copilot code review, GitHub Action của công cụ AI.

## Nguồn

- [GitHub — About pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews)
- [GitHub — Incorporating feedback in your pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request)
- [GitHub — Using Copilot code review](https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review)
- [Conventional Comments](https://conventionalcomments.org/)
- [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)
