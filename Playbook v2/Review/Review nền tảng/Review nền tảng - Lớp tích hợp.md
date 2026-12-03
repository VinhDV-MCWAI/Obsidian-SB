---
chu_de: review-nen-tang-lop-tich-hop
cap_nhat: 2026-12-03
---
# Review nền tảng - Lớp tích hợp

## Mô tả

**Tác dụng:** lớp tích hợp là nơi gắn kiểm tra vào để nó tự chạy hoặc được gọi: editor, hook git, lệnh review, CI, dịch vụ GitHub, luật repo, review PR, sau deploy, chạy định kỳ. File này nói mỗi lớp chạy khi nào, trên phần nào, bỏ qua được không và dùng để làm gì.

**Dùng khi:** quyết định một kiểm tra đặt ở lớp nào; thiết kế hook, CI, lệnh review; hiểu vì sao một kiểm tra chạy ở chỗ này mà không ở chỗ khác. Thứ tự các lớp trong một thay đổi: [[Review nền tảng - Vòng đời kiểm tra]].

## Quy ước

### Các lớp

| Lớp | Chạy khi | Trên phần nào | Cách kiểm hợp | Bỏ qua được? | Dùng để | Thiết lập |
|---|---|---|---|---|---|---|
| Editor (extension IDE) | Lúc gõ, lưu, mở file | File đang mở | Tự động, công cụ hỗ trợ | Có | Báo sớm nhất; vài công cụ chỉ có ở đây (chính tả, SonarQube for IDE) | [[Review áp dụng - Chọn kiểm tra cho dự án#Extension editor]] |
| Hook `pre-commit` | `git commit` | File đã stage | Tự động | Có (`--no-verify`, `LEFTHOOK=0`) | Chặn lỗi nhanh trước khi tạo commit; mục tiêu vài giây | [[Git - Hook local#Hook nào chạy gì]] |
| Hook `commit-msg` | `git commit` | Commit message | Tự động | Có | Đúng định dạng commit | [[Git - Commit]] |
| Hook `pre-push` | `git push` | Phần bị ảnh hưởng | Tự động | Có | Bước chậm hơn: type check, test liên quan, tên nhánh | [[Git - Hook local#Hook nào chạy gì]] |
| Hook `post-merge`, `post-rewrite` | Sau `git pull` | Repo trên máy | Tự động | Không chặn, chỉ cảnh báo | Nhắc `.env` thiếu khoá, lockfile đổi | [[Git - Hook local#Hook nào chạy gì]] |
| Lệnh review | Người gọi, trước commit / trước PR / khi review PR | Phạm vi review | Gọi lại các lớp trên, quét editor, rồi AI review | Có | Gom kết quả máy, lập checklist, để AI soi phần máy không làm được | [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]] |
| CI | Push, PR | Toàn repo, môi trường sạch | Tự động, công cụ hỗ trợ | Không (required check) | **Nguồn sự thật**: chạy đủ mọi kiểm tra máy | [[Git - CI]] |
| Dịch vụ GitHub | Mỗi push; khi có lỗ hổng mới công bố | Toàn repo, cả lịch sử | Tự động, công cụ hỗ trợ | Push protection: không; cảnh báo: phải xử lý | Quét bí mật, lỗ hổng thư viện (Dependabot), lỗ hổng code (CodeQL) | [[Git - Bảo mật và lộ bí mật]], [[Git - Cập nhật dependency tự động]] |
| Luật repo | Merge | PR | Tự động | Không | Chặn push thẳng; buộc CI xanh và có người duyệt | [[Git - Bảo vệ nhánh và quyền]] |
| Review PR | Trước merge | Diff của PR | AI review, review thủ công, kiểm thử thủ công | Không (luật repo buộc duyệt) | Quyết định cuối của người | [[Git - Review và duyệt]] |
| Sau deploy | Mỗi lần triển khai | Môi trường đích | Tự động (smoke test) | Không | Bản vừa lên chạy được với cấu hình thật | [[Deploy - Quy trình triển khai#3. Smoke test]] |
| Định kỳ | Theo lịch | Toàn repo / hạ tầng | Tự động, công cụ hỗ trợ | — | Bắt thứ đổi mà code không đổi: lỗ hổng mới, lệch hạ tầng | [[Deploy - Hạ tầng bằng Terraform#Lệch hạ tầng (drift)]], [[Git - Cập nhật dependency tự động]] |

- Lớp càng sớm càng nhanh, nhưng càng dễ bị bỏ qua.
- Editor và hook là lớp **báo sớm**. CI, luật repo và review PR là lớp **bắt buộc**. Kiểm tra quan trọng phải có ở CI, không chỉ ở hook.
- Hook chỉ chạy trên file đã đổi; CI chạy toàn bộ.
- Máy chủ không có editor → bỏ lớp editor; mọi kiểm tra quan trọng đã có ở CI.

## Cách dùng

### Quét editor

Lớp editor không ghi kết quả ở đâu cả. Muốn tính kết quả của nó vào một lần review thì phải quét có chủ đích:

- SonarQube for IDE trên VS Code chỉ quét **file đang mở** (khi mở, sửa, lưu). Muốn quét các file của một thay đổi thì phải mở **từng file**, chờ quét xong, rồi đọc tab *Problems*.
- Mở file vào cửa sổ VS Code đang chạy bằng `code -r <file>`; lệnh này giống nhau trên macOS / Linux / Windows. Lệnh `code` phải có trong PATH; trên macOS cài bằng *Shell Command: Install 'code' command in PATH*.
- Claude Code chạy trong VS Code đọc được chẩn đoán của editor (tab Problems). Công cụ AI khác không đọc được → người mở file rồi chép cảnh báo cho AI.
- Lệnh review viết cho AI phải ghi rõ bước "mở từng file → chờ → đọc chẩn đoán". Không ghi thì AI bỏ qua và báo "0 cảnh báo".
- Nút *Analyze Changed Files* ở Source Control của SonarQube for IDE đang là tính năng thử nghiệm (IDE Labs). Cần kiểm tra lại trước khi dựa vào nó.

## Bẫy

- Kiểm tra chỉ có ở hook → `--no-verify` là lọt.
- Extension chỉ quét file đang mở → không mở file thì không thấy cảnh báo.

## Công cụ

- lefthook (`lefthook run <hook>` để gọi lại hook), GitHub CLI (`gh pr checks <số>` để đọc kết quả CI của PR).

## Nguồn

- [lefthook — lefthook run](https://lefthook.dev/usage/commands/run)
- [SonarQube for VS Code — Running an analysis](https://docs.sonarsource.com/sonarqube-for-vs-code/getting-started/running-an-analysis)
- [SonarQube for VS Code — Scan my project](https://docs.sonarsource.com/sonarqube-for-vs-code/using/scan-my-project)
- [GitHub CLI — gh pr checks](https://cli.github.com/manual/gh_pr_checks)
