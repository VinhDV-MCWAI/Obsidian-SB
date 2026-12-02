---
chu_de: git-ai
cap_nhat: 2026-12-02
---
# Git - AI và git

## Mô tả

**Tác dụng:** AI làm được việc có đụng git mà không gây hại: biết mình được làm gì ở mức quyền nào, không đụng thay đổi của người khác, không bỏ qua kiểm tra, mỗi việc tách biệt.

**Dùng khi:** giao cho AI việc có commit / push / PR; thiết lập công cụ AI cho một dự án; chạy nhiều phiên AI song song.

## Quy ước

### Mức quyền

Mỗi dự án chọn **một** mức (tuỳ chọn #1), ghi vào bản ghi thiết lập ([[Playbook common - Áp dụng vào dự án#Bản ghi thiết lập]]). Không ghi → **mức 0**. Lời dặn lúc giao việc có thể nâng mức **cho riêng việc đó**.

| Mức | AI được làm thêm | Mặc định cho |
|---|---|---|
| 0. Chỉ soạn | Đọc (`status`, `diff`, `log`, `blame`, `show`); soạn danh sách file cần `git add`, commit message, mô tả PR để tôi tự chạy | Dự án công ty khi chưa có thoả thuận |
| 1. Commit ở máy | Tạo nhánh việc; `git add <file cụ thể>`; `git commit` | Dự án cá nhân |
| 2. Push nhánh việc | Push **nhánh việc của chính việc đó**; mở PR ở trạng thái **Draft** | Khi tôi giao rõ |
| 3. Hoàn thiện PR | Sửa theo góp ý review trên nhánh đó; chuyển Ready for review | Khi tôi giao rõ |

**Không mức nào được**, trừ khi tôi yêu cầu đúng lệnh đó trong lúc giao việc:

- Merge / đóng PR; duyệt PR.
- Push thẳng hoặc force push nhánh dài hạn ([[Git - Nhánh#Nhánh dài hạn]]); `push --force` trần ở bất kỳ đâu.
- Lệnh trong bảng [[Git - Sửa sai và khôi phục#Lệnh nguy hiểm]], `git stash` khi có thay đổi không phải của AI.
- Bỏ qua hook (`--no-verify`, `LEFTHOOK=0`), sửa cấu hình git, sửa ruleset / cài đặt repo / secrets.
- Tạo / xoá tag phiên bản.
- Đọc, in, commit bí mật ([[Git - Bảo mật và lộ bí mật]]).

### Khi AI commit (mức ≥ 1)

1. `git status` trước: có thay đổi **không phải của việc này** → không đụng, chỉ commit file của việc mình.
2. Stage **từng file cụ thể**; không `git add -A` / `git add .`.
3. Chạy kiểm tra của dự án trên phần đã đổi, để hook chạy bình thường; hook báo lỗi → sửa, không bỏ qua.
4. Review trước khi commit ([[Git - Review và duyệt#AI review]]).
5. Dự án dùng extension editor để quét (SonarQube for IDE…): mở các file sắp commit, chờ extension quét xong, đọc kết quả rồi mới commit ([[Playbook common - Các lớp kiểm tra#Quét editor]]).
6. Commit message theo [[Git - Commit#Định dạng]]; dòng ghi công AI theo tuỳ chọn #4.
7. Báo lại: commit nào, file nào, kiểm tra nào đã chạy và kết quả.

### Mỗi việc một phiên, một nhánh, một thư mục

- Mỗi việc giao cho AI chạy trong **phiên riêng**, trên **nhánh việc riêng**.
- Nhiều phiên song song trên cùng repo → mỗi phiên một **worktree** (thư mục làm việc riêng, chung kho git), không giẫm lên thay đổi của nhau:

```bash
git worktree add ../<repo>-<mã-việc> -b feat/<mã-việc>-<mô-tả> origin/dev
# ... phiên AI làm việc trong ../<repo>-<mã-việc> ...
git worktree remove ../<repo>-<mã-việc>     # sau khi PR merge
```

- Worktree mới chưa có `.env`, dependency, hook → chép `.env`, cài dependency, `lefthook install` trước khi làm.

### Tài khoản

AI dùng `gh` bằng tài khoản đang đăng nhập → trước khi push / mở PR, kiểm `gh auth status` đúng tài khoản của repo ([[Git - Cấu hình máy cá nhân#4. GitHub CLI nhiều tài khoản]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Mức quyền của AI | Công ty: 0; cá nhân: 1 | Tôi cho phép cao hơn | Bản ghi thiết lập |
| 2 | Chặn lệnh nguy hiểm bằng cấu hình công cụ AI | Có | Công cụ AI không hỗ trợ → chỉ dựa vào quy ước | Máy / repo |
| 3 | Mỗi phiên song song một worktree | Có | Chỉ chạy một phiên mỗi lúc | Máy |
| 4 | Dòng ghi công AI (`Co-authored-by`) | Theo quy ước nhóm; không có quy ước → tắt | Nhóm muốn ghi nhận AI | Cấu hình công cụ AI ([[Git - Commit#Tuỳ chọn áp dụng]] #6) |
| 5 | AI tự chạy review trước commit | Có | — | Quy ước |
| 6 | Công cụ AI được dùng với code dự án | Theo [[Git - Review và duyệt#Tuỳ chọn áp dụng]] #6 | — | Quy ước công ty |

## Thiết lập

### Chặn lệnh bằng cấu hình công cụ AI (tuỳ chọn #2)

Mỗi công cụ AI có cách riêng. Ví dụ Claude Code, file `.claude/settings.json` của dự án (hoặc `.claude/settings.local.json` nếu không commit):

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git diff:*)",
      "Bash(git log:*)"
    ],
    "deny": [
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Bash(git reset --hard:*)",
      "Bash(git clean:*)",
      "Bash(git commit --no-verify:*)",
      "Bash(gh pr merge:*)"
    ]
  }
}
```

- Mức 0: thêm `Bash(git commit:*)`, `Bash(git push:*)` vào `deny`.
- Mức 1: thêm `Bash(git push:*)` vào `deny`.
- Cú pháp có thể đổi theo phiên bản công cụ → đối chiếu tài liệu của công cụ khi áp dụng. Danh sách chặn là lớp phụ; ruleset trên GitHub vẫn là lớp chặn chính ([[Git - Bảo vệ nhánh và quyền]]).

### Câu giao việc

> *Làm việc `<mã-việc>` theo quy trình của dự án. Git theo `Playbook v2/Git/Git - AI và git.md`, mức quyền `<0–3>`.*

## Checklist

- [ ] Mức quyền đã ghi trong bản ghi thiết lập.
- [ ] Cấu hình công cụ AI chặn các lệnh nguy hiểm (nếu công cụ hỗ trợ).
- [ ] AI chỉ stage file của việc mình, không `git add -A`.
- [ ] Hook chạy, không bị bỏ qua.
- [ ] Phiên song song dùng worktree riêng; worktree xong việc đã gỡ.
- [ ] `gh auth status` đúng tài khoản trước khi push / mở PR.

## Bẫy

- AI chạy `git add -A` → commit luôn thay đổi dở dang của tôi hoặc file `.env`.
- AI gặp hook lỗi rồi tự thêm `--no-verify` cho xong → lỗi lọt lên CI hoặc production.
- Hai phiên AI cùng một thư mục làm việc → đổi nhánh dưới chân nhau, thay đổi lẫn lộn.
- AI `git stash` để "dọn" trước khi đổi nhánh → thay đổi của người khác bị cất mất mà không ai biết.
- AI dùng `gh` bằng tài khoản cá nhân trên repo công ty → PR mang danh tính sai.
- AI sửa lịch sử (`rebase -i`, `amend`) commit đã push → người review mất dấu.

## Công cụ

- `git worktree`; GitHub CLI `gh auth status`.
- Cấu hình quyền của công cụ AI (ví dụ Claude Code `permissions` trong `.claude/settings.json`).

## Nguồn

- [Git — git-worktree](https://git-scm.com/docs/git-worktree)
- [Claude Code — Settings, permissions](https://docs.anthropic.com/en/docs/claude-code/settings)
