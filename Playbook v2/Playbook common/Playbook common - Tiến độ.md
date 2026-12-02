---
loai: tien-do
cap_nhat: 2026-12-02
---
# Playbook common - Tiến độ

## Mô tả

Playbook mới, viết lại dần từ `Playbook/` cũ và ghi chú cá nhân. Bản cũ giữ nguyên để đối chiếu, dọn sau. Cách viết: [[Playbook common - Quy ước viết]].

Ký hiệu: ✅ xong · 🔄 đang làm · ⬜ chưa làm.

## Chung toàn Playbook

| File | Trạng thái | Nguồn cũ để đối chiếu |
|---|---|---|
| [[Playbook v2]] (bản đồ gốc), [[Playbook common]] (bản đồ) | ✅ | `Playbook/Mục lục cho AI.md`; `Untitled.md` (Document: readme, map tree) |
| [[Playbook common - Áp dụng vào dự án]] | ✅ | `Playbook/Playbook.md` #Năm nguyên tắc, #Ba lớp tài liệu; `Khởi tạo dự án.md`; `Untitled.md` (Đồng bộ dữ liệu) |

## Phần git — [[Git]]

| Bước | File | Trạng thái | Nguồn cũ để đối chiếu |
|---|---|---|---|
| 1 | [[Git]] (mục lục) | ✅ | `Playbook/Duy trì Playbook.md` (bảng nơi gốc) |
| 1 | [[Git - Cấu hình máy cá nhân]] | ✅ | — (mới) |
| 2 | [[Git common]] (bản đồ) | ✅ | — (mới) |
| 2 | [[Git common - Thuật ngữ]] | ✅ | — (mới) |
| 2 | [[Git common - Các lớp kiểm tra]] | ✅ | `Lệnh kiểm tra và thời điểm chạy.md`; `Untitled.md` (Kiểm tra tự động) |
| 2 | [[Git common - Hệ điều hành]] | ✅ | — (mới) |
| 2 | [[Git - Khởi tạo repo]] | ✅ | bản nháp git (A); `Untitled.md` (env example, Terraform, README) |
| 2 | [[Git - Bảo vệ nhánh và quyền]] | ✅ | `Git và quy trình.md` #Bảo vệ nhánh; bản nháp git (A) |
| 3 | [[Git - Nhánh]] | ✅ | `Git và quy trình.md` #Nhánh; `Untitled.md` (Branch name) |
| 3 | [[Git - Commit]] | ✅ | `Git và quy trình.md` #Commit; `Duy trì Playbook.md` #Lịch sử và commit |
| 4 | [[Git - Hook local]] | ✅ | `Công cụ và hook của dự án.md` #Git hook; `Untitled.md` (Git hook) |
| 4 | [[Git - Sửa sai và khôi phục]] | ✅ | `Git và quy trình.md` #Lệnh nguy hiểm |
| 5 | [[Git - Pull request]] | ✅ | `Git và quy trình.md` #Pull request; `Mẫu - Mô tả pull request.md`; `Untitled.md` |
| 5 | [[Git - Review và duyệt]] | ✅ | `Git và quy trình.md` #Pull request; `Untitled.md` (AI Review) |
| 5 | [[Git - Merge và xung đột]] | ✅ | `Git và quy trình.md` #Merge và xung đột |
| 6 | [[Git - CI]] | ✅ | bản nháp git (A); `Untitled.md` (CI/CD) |
| 6 | [[Git - Bảo mật và lộ bí mật]] | ✅ | `Untitled.md` (git leak) |
| 7 | [[Git - Cập nhật dependency tự động]] | ✅ | bản nháp git (A) (Dependabot) |
| 7 | [[Git - Tag, phiên bản và release]] | ✅ | `Phát hành và quay lui.md`; `Untitled.md` (Deploy: tag live, kiểm branch / HEAD) |
| 7 | [[Git - AI và git]] | ✅ | `Git và quy trình.md` #AI và git |

### Bản nháp git (A) — Playbook/git/Git.md, đã xoá ngày 2026-12-02

Ghi lại từng ý để đối chiếu, kèm nơi nhận ý đó:

| Ý trong bản nháp | Đưa vào |
|---|---|
| Nhánh quan trọng (dev, stg, trial, prod, main) chỉ nhận PR; cấm commit thẳng, force push; reviewer approve mới merge | [[Git - Bảo vệ nhánh và quyền]] ✅, [[Git - Nhánh]] ✅ |
| Xoá nhánh sau khi merge PR | [[Git - Khởi tạo repo#Cài đặt chung của repo]] ✅ |
| Nhánh mặc định là `main` vì ổn định, đại diện prod, ít nhầm lẫn | [[Git - Khởi tạo repo#Quy ước]] ✅ |
| Có vấn đề bảo mật → checkout về dev để test | [[Git - Cập nhật dependency tự động#Hai loại cập nhật]] ✅ |
| Dependabot: vá bảo mật target `main` rồi merge về nhánh khác; thường → `dev` trước rồi `main`; gom nhóm PR, tự merge khi CI xanh | [[Git - Cập nhật dependency tự động]] ✅ |
| Hook local (lefthook, pre-commit): lint, security, SonarLint, test trước push | [[Git - Hook local]] ✅ (SonarLint để ở editor + CI) |
| Giả lập GitHub Actions ở local để đỡ tốn phút chạy | [[Git - CI#Chạy CI ở máy]] ✅ |
| CI/CD như môi trường mới hoàn toàn: clear cache, build, migrate, run | [[Git - CI#Nội dung CI]] ✅ |

## Phần tiếp theo

Phần git đã xong (2026-12-02). Các phần đã hẹn, chờ lên kế hoạch:

- **Review**: nội dung cần soi từng mặt (bảo mật, dữ liệu, test, hiệu năng…), từ `Playbook/03 Review code/` và `Untitled.md` (Code quality, Security, Review trong và sau khi coding). [[Git - Review và duyệt]] link sang khi có.
- **Deploy**: kiểu triển khai, khoá deploy, kiểm env trước deploy, từ `Untitled.md` (Deploy, Các loại deploy).
- **Công cụ AI**: quét bằng extension editor trước commit, lệnh / kỹ năng của dự án, kiểm tra lệch tài liệu, từ `Playbook/01 Khởi tạo dự án/Công cụ và hook của dự án.md` và `Untitled.md` (Đồng bộ dữ liệu, Note tài liệu AI). [[Git - AI và git]] link sang khi có.

## Rà soát phần git (2026-12-02)

### Đã chạy thử

| Thứ | Kết quả |
|---|---|
| `check-push.sh` ([[Git - Hook local#3. Script]]) | Chặn push `main` / `dev`, tên sai mẫu, tên có dấu; cho qua tên đúng, push tag, xoá nhánh |
| `check-env.sh` | Báo thiếu `.env`, báo đúng khoá thiếu, im lặng khi đủ; không bao giờ chặn |
| `check-lockfile.sh` | Báo khi lockfile đổi sau merge |
| `preflight-git.sh` ([[Git - Tag, phiên bản và release#Kiểm git trước triển khai]]) | Chặn file lạ, dở merge, tag không có, commit ngoài `origin/main`; cảnh báo khi `origin/main` đi trước |
| Link `[[File#Mục]]` trong cả Playbook v2 | Không link gãy |

### Chưa kiểm được, phải thử khi áp dụng lần đầu

Ghi lại để AI nhắc khi áp dụng vào dự án đầu tiên; thử xong thì cập nhật file gốc và xoá dòng ở đây.

| Điểm | File |
|---|---|
| R2 / R3: "Restrict updates" + bypass *For pull requests only* cho team có cho merge PR không | [[Git - Bảo vệ nhánh và quyền#R2 — Chỉ release merge vào main]] |
| Hai ruleset cùng đặt *Allowed merge methods* cho `dev` → kết quả có đúng chỉ còn squash | [[Git - Merge và xung đột#Thiết lập]] |
| Workflow CI mẫu chạy trên GitHub thật (YAML, service DB, `ci-ok`, `pr-title`) | [[Git - CI#Thiết lập]] |
| Cú pháp lefthook khi dùng bản 2.x | [[Git - Hook local#1. Cài lefthook]] |
| Cú pháp `[[allowlists]]` theo bản gitleaks đang dùng | [[Git - Bảo mật và lộ bí mật#2. gitleaks]] |
| `git filter-repo --sensitive-data-removal` có trong bản đang cài | [[Git - Bảo mật và lộ bí mật#Viết lại lịch sử]] |
| Cú pháp chặn lệnh trong cấu hình công cụ AI | [[Git - AI và git#Chặn lệnh bằng cấu hình công cụ AI (tuỳ chọn #2)]] |
| Giá Secret Protection / Code Security cho repo private | [[Git - Bảo mật và lộ bí mật#Tuỳ chọn áp dụng]] |

### Nội dung cũ không thuộc phần git, chuyển cho phần khác

| Nội dung cũ | Chuyển cho |
|---|---|
| `Phát hành và quay lui.md`: checklist trước / trong / sau phát hành, bảng quay lui theo loại thay đổi (migration…), cờ tính năng | Phần deploy |
| `Công cụ và hook của dự án.md`: quét extension editor, kiểm tra lệch tài liệu, lệnh / kỹ năng của dự án | Phần công cụ AI |
| `Duy trì Playbook.md` #Lịch sử và commit: định dạng commit cho kho Obsidian | [[Playbook common - Quy ước viết#Lịch sử và commit kho]] ✅ |
