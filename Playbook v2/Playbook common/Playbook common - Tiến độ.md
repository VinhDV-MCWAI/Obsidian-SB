---
loai: tien-do
cap_nhat: 2026-12-03
---
# Playbook common - Tiến độ

## Mô tả

Playbook mới, viết lại dần từ `Playbook/` cũ và ghi chú cá nhân. Bản cũ giữ nguyên để đối chiếu, dọn sau. Cách viết: [[Playbook common - Quy ước viết]].

Ký hiệu: ✅ xong · 🔄 đang làm · ⬜ chưa làm.

## Chung toàn Playbook

| File | Trạng thái | Nguồn cũ để đối chiếu |
|---|---|---|
| [[Playbook v2]] (bản đồ gốc), [[Playbook common]] (bản đồ) | ✅ | `Playbook/Mục lục cho AI.md`; `Untitled.md` (Document: readme, map tree) |
| Playbook common - Các lớp kiểm tra (2026-12-03 chuyển vào [[Review nền tảng]], [[Review áp dụng]], [[Review danh mục]] rồi xoá) | ✅ chuyển từ `Git common/` (2026-12-02), thêm danh mục theo loại dự án, không chạy trùng, extension editor | `Lệnh kiểm tra và thời điểm chạy.md`; `Untitled.md` (Kiểm tra tự động) |
| [[Playbook common - Áp dụng vào dự án]] | ✅ | `Playbook/Playbook.md` #Năm nguyên tắc, #Ba lớp tài liệu; `Khởi tạo dự án.md`; `Untitled.md` (Đồng bộ dữ liệu) |

2026-12-03: bỏ link "Bản đồ cấp trên" khỏi mọi bản đồ và bỏ số chương ("Chương N") khỏi tài liệu; [[Playbook common - Quy ước viết#Bản đồ]] ghi quy tắc mới. Các ghi chú lịch sử bên dưới vẫn giữ số chương như lúc viết.

2026-12-03: thêm **mảng của dự án** (UI, API, DB, mail, upload, SEO…) vào Review. Quyết định: hook, CI chạy toàn bộ, không lọc (dễ dựng, bắt lỗi lan sang mảng khác); chỉ phần review (nhóm checklist, lệnh chậm thêm, xem tay) lọc theo mảng bị chạm. Gọi là "mảng" vì "phạm vi" đã dùng cho tập file review. Sửa: [[Review áp dụng - Cấu hình review của dự án#Mảng của dự án]] (quy ước, tuỳ chọn, mẫu `docs/review.md`, skill), [[Review áp dụng - Chọn kiểm tra cho dự án]] (bước khảo sát), [[Review quy trình - Các bước review]] (bước 1–3), mẫu báo cáo.

## Phần git — [[Git]]

| Bước | File | Trạng thái | Nguồn cũ để đối chiếu |
|---|---|---|---|
| 1 | [[Git]] (mục lục) | ✅ | `Playbook/Duy trì Playbook.md` (bảng nơi gốc) |
| 1 | [[Git - Cấu hình máy cá nhân]] | ✅ | — (mới) |
| 2 | [[Git common]] (bản đồ) | ✅ | — (mới) |
| 2 | [[Git common - Thuật ngữ]] | ✅ | — (mới) |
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

## Phần review — [[Review]] (xong 2026-12-03)

Phạm vi: **soi gì, lập checklist, báo thế nào** khi review một thay đổi (trước commit, trước PR, review PR người khác). Thao tác trên GitHub (nhãn góp ý, approve, AI review trên PR) ở [[Git - Review và duyệt]]. Kiểm tra máy chạy ở lớp nào ở [[Review nền tảng - Lớp tích hợp]].

Quyết định (2026-12-02):
- Không chia mức review theo cỡ việc. Thay đổi chạm tới một mặt, dù nhỏ, thì mở file mặt đó.
- Phát hiện không xếp mức nặng nhẹ.
- Mỗi lần review lập một checklist riêng; checklist điền xong chính là báo cáo.
- Dòng checklist có nhãn FE / BE / DevOps để lọc theo loại dự án.
- Phễu máy → AI → người. Máy đạt là chắc chắn, tầng sau bỏ qua. AI (phiên mới) và người cùng soi phần không chắc; người review sau cùng.
- AI không đáng tin tuyệt đối: mỗi dòng đạt phải có căn cứ; báo cáo AI có mục "Cần người kiểm kỹ" và là thứ bàn giao cho người.
- Viết tối giản, không lặp giữa các file (người dùng nhắc 2026-12-02).
- Vấn đề mới gặp được phân loại (mặt, loại dự án; trong Giao diện thì UI / UX / truy cập được / SEO) rồi thêm vào file mặt.

| Bước | File | Phạm vi | Trạng thái | Nguồn cũ để đối chiếu |
|---|---|---|---|---|
| 1 | [[Review]] (bản đồ) | Bảng link các file đã viết | ✅ | — |
| 1 | Review - Quy trình (2026-12-03 chuyển vào [[Review quy trình]], [[Review nền tảng]], [[Review áp dụng]]) | Phễu review, việc AI hay làm sai, khi nào review, các mặt cần soi, các bước, thêm vấn đề mới, cấu hình review của dự án, lệnh review cho AI | ✅ | `Review code - quy trình.md`; `Review - Chọn kiểm tra theo rủi ro.md`; `Untitled.md` (Compare document, Kiểm tra tự động); ghi chú `Untitled-1` (2026-12-02) |
| 1 | Review - Checklist và báo cáo (2026-12-03 chuyển vào [[Review quy trình - Checklist và báo cáo]]) | Lập checklist một lần review, trường của phát hiện, mẫu báo cáo, đưa lên PR | ✅ | `Review - Báo cáo phát hiện.md`; ghi chú `Untitled-1` |
| 2 | Review - Bảo mật (2026-12-03 chuyển vào [[Review bảo mật]]) | Quyền theo bản ghi, đầu vào, truy vấn, đầu ra, bí mật / log; chống lạm dụng: rate limit, spam, DoS, đường vào vòng qua proxy / gateway / middleware, gọi URL ra ngoài | ✅ | `Review - Bảo mật.md`; `Untitled.md` (Security & abuse prevention, Thủ công or tool) |
| 2 | Review - Đúng nghiệp vụ và trường hợp biên (2026-12-03 chuyển vào [[Review đúng chức năng]]) | Tiêu chí chấp nhận, giá trị biên, rỗng / null, bất đồng bộ, đồng thời, kiểu dữ liệu (không chỉ tin test / build) | ✅ | `Review - Đúng nghiệp vụ và trường hợp biên.md`; `Untitled.md` (Code quality & correctness) |
| 3 | Review - Hợp đồng và tương thích (2026-12-03 chuyển vào [[Review danh mục - Hợp đồng và tương thích]]) | Mapping trường suốt chuỗi, API, env, đa ngôn ngữ, client cũ; ảnh hưởng khi nâng thư viện, thư viện ngoài phạm vi việc | ✅ | `Review - Hợp đồng và tương thích.md`; `Untitled.md` (Dependency upgrade) |
| 3 | Review - Dữ liệu và migration (2026-12-03 chuyển vào [[Review dữ liệu]]) | Migration quay lui được / chạy trên dữ liệu thật, đổi cấu trúc theo hai bước (expand / contract), ràng buộc, giao dịch, xoá | ✅ | `Review - Dữ liệu và migration.md` |
| 3 | Review - Hiệu năng (2026-12-03 chuyển vào [[Review hiệu năng]]) | N+1, phân trang, index, tải cả bảng, gọi mạng trong vòng lặp, cache và làm mới cache | ✅ | `Review - Dữ liệu và migration.md`, `Review - Vận hành, log và lỗi.md` (các dòng hiệu năng); `Untitled.md` (cache id + updated_at, performance) |
| 4 | Review - Lỗi, log và vận hành (2026-12-03 chuyển vào [[Review danh mục - Tin cậy và vận hành]]) | Không nuốt lỗi; tách lỗi client / server / dịch vụ ngoài; giả lập dịch vụ ngoài lỗi; log; timeout, thử lại; việc nền chạy lại an toàn; dùng sai tài nguyên môi trường | ✅ | `Review - Vận hành, log và lỗi.md`; `Untitled.md` (Code quality: lỗi upstream) |
| 4 | Review - Giao diện (2026-12-03 chuyển vào [[Review giao diện]], [[Review danh mục - SEO]]) | Chia nhóm UI / UX / truy cập được (a11y) / SEO: trạng thái tải / rỗng / lỗi, nhiều kích cỡ màn hình / trình duyệt / hệ điều hành, đa ngôn ngữ, những trang phải tự xem | ✅ | `Review code - quy trình.md` bước 8; `Untitled.md` (đa thiết bị, đa OS, SEO) |
| 4 | Review - Hạ tầng và cấu hình (2026-12-03 chuyển vào [[Review danh mục - Hạ tầng và triển khai]]) | Dockerfile, compose, workflow CI (quyền, secret, ghim phiên bản), IaC, cấu hình máy chủ, script triển khai | ✅ | `Review - Chọn kiểm tra theo rủi ro.md` (dòng container, CI) |
| 5 | `Review - Thiết kế và quy ước` (2026-12-03 chuyển vào [[Review mã nguồn]]) | Đúng lớp, trùng lặp, đặt tên, comment, hardcode, kiểu `any`, phạm vi public / private, độ dài; chỉ báo khi vi phạm quy ước có ghi hoặc rủi ro thật | ✅ | `Review - Thiết kế và quy ước.md`; `Untitled.md` (Review trong và sau khi coding) |
| 5 | `Review - Xoá, thêm và rác` (2026-12-03 chuyển vào [[Review mã nguồn]]) | Xoá hết tham chiếu, thêm đủ nơi đăng ký, rác, phạm vi commit | ✅ | `Review - Xoá, thêm và rác.md` |
| 5 | Review - Test (2026-12-03 chuyển vào [[Review danh mục - Test]]) | Test chứng minh thay đổi, ca biên / lỗi / không quyền, test độc lập, đã chạy thật | ✅ | `Review - Test.md` |
| 6 | Rà soát | Link gãy; chỗ lệch / trùng giữa các file | ✅ | — |

Khung mỗi file mặt: *Mô tả* (mở khi thay đổi chạm gì) → *Quy ước* (cách soi) → *Checklist* (dòng có nhãn FE / BE / DevOps khi chỉ hợp một loại) → *Bẫy* nếu có điều mới → *Công cụ* / *Nguồn* nếu có.

### Rà soát phần review (2026-12-03)

- Link: 39 file trong Playbook v2, không link gãy, không tiêu đề lệch.
- Bỏ trùng:
  - Dòng *Bẫy* chỉ nhắc lại *Checklist* / *Quy ước* → xoá. 7 file không còn mục Bẫy.
  - `Review - Quy trình` bỏ mục Checklist / Bẫy vì chỉ chép lại Quy ước.
  - Mỗi ý chỉ giữ ở một file:
    - Mã lỗi / khung phản hồi → Lỗi.
    - Bí mật trong code → máy + [[Git - Commit#Không được commit]].
    - "Có lý do" khi đổi thư viện → Hợp đồng.
    - Đăng ký cấu hình mới → Hợp đồng.
    - Tìm nơi dùng trong repo → bước 1 của Quy trình.
    - Seed chạy được → máy; Dữ liệu chỉ soi nội dung seed.
- Thêm quy tắc chống trùng giữa các mục vào [[Playbook common - Quy ước viết#Quy tắc viết]].
- Chưa kiểm được: lệnh `project-review`, `code -r` + SonarQube, ID extension (xem bảng *Chưa kiểm được* bên dưới).

Không viết trong phần này (để phần sau, link sang khi có):

| Nội dung | Thuộc phần |
|---|---|
| Quy ước viết code, phần dùng chung cần định nghĩa một lần | [[#Coding]] |
| Chiến lược kiểm thử, mức test | [[#Test]] |
| Định dạng lệnh review cho công cụ AI khác Claude Code | Công cụ AI |

## Phần deploy — [[Deploy]] (xong 2026-12-03)

Phạm vi: đưa một bản đã qua CI lên một môi trường. Gồm chuẩn bị, cấu hình, các bước, khoá, kiểu triển khai, quay lui, hạ tầng bằng IaC, sandbox.

Đã có ở nơi khác, ở đây chỉ link tới:
- Tag, phiên bản, hotfix, kiểm git trước triển khai: [[Git - Tag, phiên bản và release]].
- Environments, secrets, OIDC: [[Git - CI#Môi trường triển khai (Environments)]], [[Git - CI#Bảo mật của Actions]].
- `.env.example`, `terraform.tfvars.example`: [[Git - Khởi tạo repo#.env.example và file cấu hình có bí mật]].
- Soi diff hạ tầng: [[Review danh mục - Hạ tầng và triển khai]].
- Đổi cấu trúc dữ liệu theo hai bước: [[Review dữ liệu - Migration và seeder#Quy ước]].

Quyết định (người dùng xác nhận 2026-12-03):
1. **Chỉ triển khai qua CI** (GitHub Actions + Environments). Triển khai tay là ngoại lệ và vẫn chạy cùng script.
2. **Build một lần, dùng cho mọi môi trường.** Cùng một artifact / image đi từ stg lên production.
   - Lúc deploy không chạy lại lint / test, chỉ kiểm CI của commit đó đã xanh.
   - Khác ghi chú cũ ("lint → test → build" trong bước deploy).
3. **Bản đang chạy ghi bằng GitHub Deployments**, không dời tag `live`. Đã chốt ở [[Git - Tag, phiên bản và release#Bản đang chạy trên production]].
   - Ghi chú cũ muốn "gắn tag live". Quay lui vẫn là triển khai lại tag phiên bản trước.
4. **Khoá deploy:**
   - Qua CI: dùng `concurrency` của Actions. Một lượt chạy, một lượt chờ; lượt mới thay lượt chờ cũ, đúng ý "lock id mới nhất thắng".
   - Tay: dùng `flock` trên máy chủ. IaC: dùng state lock của Terraform.
5. **Kiểm cấu hình là bước chặn.** Thiếu / rỗng khoá so với file mẫu thì dừng. Khác hook `post-merge` chỉ cảnh báo.
6. Chưa tạo `Deploy common/`. Script deploy chạy trên runner / máy chủ Linux, nên khác biệt hệ điều hành chỉ nằm ở phần sandbox trên máy dev.

| Bước | File | Phạm vi | Trạng thái | Nguồn cũ để đối chiếu |
|---|---|---|---|---|
| 1 | [[Deploy]] (bản đồ) | Bảng link các file đã viết | ✅ | — |
| 1 | [[Deploy - Quy trình triển khai]] | Build một lần; 11 bước, mỗi bước lỗi thì dừng / quay lui / chỉ báo; khoá deploy; không lùi phiên bản; workflow `deploy.yml`; smoke test; deploy tay với `flock` | ✅ | `Phát hành và quay lui.md` (trước / trong / sau); [[#Ý từ ghi chú cũ đã dùng]] (khoá, các bước, thứ tự và xử lý lỗi) |
| 1 | [[Deploy - Cấu hình và bí mật]] | Nơi lưu theo loại; khoá `@optional`; thêm / đổi khoá; kiểm còn dùng được; Lambda + SSM; script `check-config.sh` (từ file, GitHub, SSM) | ✅ | [[#Ý từ ghi chú cũ đã dùng]] (kiểm cấu hình, Lambda); `Môi trường phát triển và dọn dẹp.md` #Cấu hình |
| 2 | [[Deploy - Kiểu triển khai và quay lui]] | Chọn kiểu theo hạ tầng (symlink, compose, rolling, Lambda alias) + blue-green / canary; quay lui theo loại thay đổi; không chạy migration down; cờ tính năng; diễn tập. Script `release.sh` / `rollback.sh` | ✅ | `Phát hành và quay lui.md` #Quay lui; [[#Ý từ ghi chú cũ đã dùng]] (4 kiểu triển khai) |
| 2 | [[Deploy - Môi trường và sandbox]] | Bảng môi trường; ẩn danh dữ liệu; sandbox Compose (target production, Mailpit, Moto thay LocalStack vì nay cần token); mục Deploy trong README; khác nhau theo hệ điều hành | ✅ | `Phát hành và quay lui.md` (dựng từ đầu); [[#Ý từ ghi chú cũ đã dùng]] (sandbox, tài liệu deploy) |
| 3 | [[Deploy - Hạ tầng bằng Terraform]] | Biến không `default` + `validation`, bật / tắt bằng `bool`; `plan -out` + chặn plan có xoá; `prevent_destroy` + chống xoá phía cloud; S3 `use_lockfile`; `-replace`, `import`, `moved`, `removed`; kiểm lệch mỗi ngày | ✅ | [[#Ý từ ghi chú cũ đã dùng]] (Terraform, thay thế hạ tầng) |
| 4 | Rà soát | Link gãy, trùng với Git / Review; thêm phần vào [[Playbook v2]] | ✅ | — |

Không viết trong phần này:

| Nội dung | Thuộc phần |
|---|---|
| Theo dõi lâu dài, cảnh báo, xử lý sự cố, báo cáo sự cố | Vận hành (chưa lên kế hoạch) |
| Code kiểm cấu hình khi khởi động, lớp đọc cấu hình | Coding; Deploy chỉ nêu yêu cầu |

### Rà soát phần deploy (2026-12-03)

- Link: 45 file, 588 link, không link gãy.
- Bỏ trùng: "mỗi môi trường bí mật riêng" chỉ còn ở [[Deploy - Môi trường và sandbox#Các môi trường]].
- Link về Deploy từ [[Git - Tag, phiên bản và release#Bản đang chạy trên production]] và [[Review danh mục - Hạ tầng và triển khai]].
- Đã chạy thử: `check-config.sh`, `check-version.sh`, `release.sh` / `rollback.sh`. Chưa chạy được (máy không có `jq`, `flock`, `aws`, `docker`, `terraform`): xem bảng *Chưa kiểm được*.

### Ý từ ghi chú cũ đã dùng

| Ý trong ghi chú | Đưa vào |
|---|---|
| Khoá deploy, lock id mới nhất thắng | [[Deploy - Quy trình triển khai#Khoá deploy]] (`concurrency`, `flock`) + bước "Không lùi phiên bản" ✅ |
| Kiểm cấu hình trước deploy, so env với env example, dừng và báo; nhận env qua kênh bảo mật | [[Deploy - Cấu hình và bí mật]] ✅ |
| Terraform không đọc `.env`, thiếu biến xoá mất dịch vụ | [[Deploy - Hạ tầng bằng Terraform#Biến]] ✅ |
| Lambda: bí mật ở SSM, đọc lúc cold start | [[Deploy - Cấu hình và bí mật#Lambda]] ✅ |
| Các bước deploy; thứ tự và xử lý lỗi | [[Deploy - Quy trình triển khai#Các bước]] ✅. Cài package, lint, test, build, bảo mật để ở CI; tag `live` thay bằng GitHub Deployments (quyết định 2, 3) |
| Thay thế hạ tầng / cấu hình; công cụ thấy đã tồn tại thì bỏ qua | [[Deploy - Hạ tầng bằng Terraform#Thay thế và đưa tài nguyên vào code]] ✅ |
| Sandbox; tài liệu deploy | [[Deploy - Môi trường và sandbox]] ✅ |
| 4 kiểu triển khai (blue-green, đè + tag, zip dự phòng, version alias) | [[Deploy - Kiểu triển khai và quay lui#Chọn kiểu triển khai]] ✅; đè + tag và zip gộp thành kiểu thư mục release + symlink |
| `Phát hành và quay lui.md` | Quy trình, Kiểu triển khai và quay lui ✅; dòng "debug tắt" do [[Review bảo mật - Bí mật, cấu hình và thư viện#Cấu hình]] soi; "đổi đường dẫn / cổng" thêm vào [[Review danh mục - Hạ tầng và triển khai#Script, máy chủ và môi trường]] ✅ |

## Làm lại phần review thành sách

Phần [[Review]] và `Playbook common - Các lớp kiểm tra` (đã xoá) viết xong nhưng thiếu, khó tra. Làm lại thành một cuốn sách: mục lục → chương → mục, có bảng thuật ngữ để tra, nội dung đi theo thứ tự hoặc gom nhóm, để người và AI xác định nhanh, đúng nội dung và thứ tự các bước.

Đã chốt (người dùng xác nhận 2026-12-03):
- Giữ tên phần `Review/` cho cả cuốn sách.
- Bản đồ của sách xếp theo thứ tự chương như mục lục; mỗi chương là một thư mục có bản đồ riêng (menu con). Sửa [[Playbook common - Quy ước viết]] cho khớp ở bước 1.
- Chỉ làm trong `Playbook v2/`.

### Yêu cầu của người dùng (không được bỏ sót)

Ghi lại từ trao đổi ngày 2026-12-03. Mỗi dòng phải có chỗ trong sách; làm xong đánh ✅.

| Yêu cầu | Đưa vào |
|---|---|
| Định nghĩa, phân loại, giải thích từng loại kiểm tra theo nhóm. Danh sách người dùng nhớ chỉ là gợi ý, chưa đúng và đủ: phải research để định nghĩa đầy đủ, chuẩn | Chương Danh mục ✅ 2026-12-03 (14 nhóm) |
| Ví dụ người dùng nêu: lint, type, test, build, migrate, seeder, quét bảo mật, quét chất lượng, format, chính tả, logic trùng, comment, commit message, quét env, lỗ hổng thư viện, import / export / khai báo / file / folder không dùng, cache, UI, UX, SEO, kiểu input / output / return, database, trình duyệt (reload, đóng tab, back / next, nhiều trình duyệt) | Chương Danh mục ✅ 2026-12-03 (mỗi ví dụ có dòng trong một nhóm) |
| Phạm vi áp dụng: front-end, back-end, API, service, dịch vụ bên thứ ba, DevOps, database, extension trình duyệt… Có một công nghệ → lướt như menu, chọn đúng loại kiểm tra | Chương Áp dụng (hồ sơ dự án) ✅ 2026-12-03 |
| Phân loại cách kiểm: tự động (extension IDE), bán tự động (Sonar), AI, thủ công; dùng thuật ngữ chuẩn thay cách gọi của người dùng | Chương Nền tảng ✅ 2026-12-03 |
| Lớp tích hợp: extension IDE, hook nào (pre-commit, pre-push…), CI / CD, lệnh review; mỗi lớp dùng khi nào, ở đâu, tác dụng gì | Chương Nền tảng ✅ 2026-12-03 |
| Vòng đời review: mỗi kiểm tra đặt vào bước phù hợp; không chạy trùng; không kiểm điều không cần; lấy ngữ cảnh đúng, nhanh, không tốn tài nguyên | Chương Nền tảng ✅ 2026-12-03 |
| Mức tin cậy: lint, type, chính tả… là chắc chắn → loại khỏi danh sách. Mỗi bước gạch bớt, chỉ chuyển phần chưa chắc sang bước sau; người review cuối ít việc nhất | Chương Nền tảng + Quy trình ✅ 2026-12-03 |
| Mỗi lần review lập checklist: đã kiểm gì, mức nào, bằng chứng, phạm vi, tác động, ca kiểm; không đoán, không đọc lướt; kiểm sâu phần chưa chắc (test, logic, so yêu cầu / tài liệu, hiệu năng) | Chương Quy trình ✅ 2026-12-03 |
| Dùng bảng cho định nghĩa, phân loại, phạm vi, trạng thái | Mọi chương ✅ |
| Viết rõ, gọn, đúng trọng tâm, dễ hiểu, chính xác | Mọi chương ✅ |
| Không tham chiếu kiểu `#4`, `#5`; link tới mục trong cùng file hoặc file khác | Mọi chương + quét toàn Playbook ✅ |
| Bảng thuật ngữ riêng để tra cứu | Review common - Thuật ngữ ✅ 2026-12-03 (cột "Chi tiết ở" làm ở bước 10) |
| Làm theo kế hoạch đã ghi, từng bước, không mất thông tin cũ | Bước kiểm kê + bảng bước ✅ |

### Cấu trúc đề xuất

Tên cụ thể chốt ở bước 1, theo [[Playbook common - Quy ước viết]].

```
Review/                         ← mục lục cuốn sách
├── Review common/              tra cứu: Thuật ngữ
├── Review nền tảng/            Chương 1 — hiểu: phân loại, mức tin cậy, vòng đời, lớp tích hợp
├── Review áp dụng/             Chương 2 — chọn: hồ sơ dự án (menu), khảo sát công nghệ, cấu hình review của dự án, lệnh AI
├── Review danh mục/            Chương 3 — tra: các nhóm kiểm tra; nhóm lớn tách thư mục, mỗi vấn đề một file
└── Review quy trình/           Chương 4 — làm: các bước review một thay đổi, checklist và báo cáo, thêm vấn đề mới
```

`Playbook common - Các lớp kiểm tra` chuyển hết vào chương 1, 2 rồi xoá file đó.

Mỗi kiểm tra trong danh mục là một dòng bảng: **Kiểm tra · Hồ sơ dự án · Cách kiểm · Mức tin cậy · Bước chính · Khi thay đổi chạm · Công cụ / ca kiểm**.

Nhóm dự kiến của chương 3. Chốt lại sau khi research ở bước 1:

| Nhóm | Vấn đề |
|---|---|
| Mã nguồn | Định dạng và chữ; lint, type; thiết kế và quy ước; code thừa (import, export, khai báo, file, folder, thư viện không dùng); xoá / thêm đủ; trùng lặp, độ phức tạp; comment; commit message |
| Đúng chức năng | So yêu cầu và tài liệu; nhập liệu và validate; trường hợp biên (danh sách rỗng / dài, URL có id, phân trang); bất đồng bộ, đồng thời (2 người / 2 tab); thao tác hàng loạt; import / export file |
| Dữ liệu | Migration; seeder; toàn vẹn, giao dịch, xoá; sao lưu và phục hồi |
| Bảo mật | Xác thực và phiên; phân quyền; đầu vào / đầu ra; file và upload; API; bí mật, dữ liệu nhạy cảm; chống lạm dụng; cấu hình; thư viện, image |
| Hợp đồng và tương thích | API, sự kiện; cấu hình, env; nâng thư viện; client cũ |
| Hiệu năng | Truy vấn, xử lý; cache ứng dụng; cache trình duyệt / CDN; tải trang (Core Web Vitals, bundle, ảnh, font); chịu tải |
| Tin cậy và vận hành | Xử lý lỗi; dịch vụ ngoài (timeout, thử lại, giả lập lỗi); việc nền; log và theo dõi |
| Trình duyệt và thiết bị | Reload, đóng tab, back / next, vào thẳng URL, nhiều tab, mất mạng; đa trình duyệt / hệ điều hành / màn hình |
| Giao diện | UI (trạng thái, form, bảng, dialog, chữ dài, bấm nhiều lần, kéo thả); UX; truy cập được; đa ngôn ngữ, full / half-width |
| SEO | |
| Extension trình duyệt | |
| Hạ tầng và triển khai | Container; workflow CI; IaC; script, máy chủ; smoke sau deploy |
| Test | Chất lượng test (test chứng minh được thay đổi) |
| Tài liệu | README, changelog, tài liệu API, tài liệu khớp code |

### Nguồn research

| Dùng cho | Nguồn |
|---|---|
| Khung nhóm chất lượng | ISO/IEC 25010 (đặc tính chất lượng sản phẩm) |
| Thuật ngữ kiểm thử, mức / loại test | ISTQB Glossary |
| Bảo mật | OWASP ASVS, OWASP API Security Top 10, OWASP Cheat Sheet Series |
| Truy cập được | WCAG 2.2 |
| Hiệu năng web, SEO | web.dev (Core Web Vitals), Google Search Central |
| Extension | Tài liệu Chrome Extensions (Manifest V3, review của store) |
| Review code | Google Engineering Practices |
| Công cụ | Tài liệu chính thức của từng công cụ, đối chiếu trước khi ghi |

### Nội dung phải kiểm kê

Chỉ làm trong `Playbook v2/`, không đọc hay sửa gì ngoài thư mục này. Người dùng sẽ tự đối chiếu với Playbook cũ sau để bổ sung.

Mỗi ý đang có phải có nơi nhận: chương nào của sách, hoặc phần khác (Coding, Test) nếu là cách viết code chứ không phải kiểm tra.

- `Playbook v2/Review/` (13 file), `Playbook common - Các lớp kiểm tra` (đã xoá).
- Mục [[#Phần tiếp theo]] của file này: ý Coding, Test có liên quan tới kiểm tra.

### Các bước

Mỗi bước chờ xác nhận rồi mới làm bước sau.

| Bước | Việc | Trạng thái |
|---|---|---|
| 0 | Kiểm kê: bảng mọi ý đang có trong Playbook v2 → nơi nhận. Để ở file tạm `Playbook common - Kiểm kê review`, đã xoá ở bước 10 | ✅ 2026-12-03: 374 ý, khoảng 85 thuật ngữ |
| 1 | Research khung nhóm. Viết Thuật ngữ + chương Nền tảng (phân loại, mức tin cậy, vòng đời, lớp tích hợp) | ✅ 2026-12-03 — xem ghi chú bước 1 bên dưới |
| 2 | Chương Áp dụng: hồ sơ dự án (menu), khảo sát công nghệ, cấu hình review của dự án, lệnh AI | ✅ 2026-12-03 — xem ghi chú bước 2 bên dưới |
| 3–8 | Chương Danh mục: mỗi bước 2–3 nhóm, research từng nhóm; đánh ✅ ở bảng kiểm kê. Xong ở bước 7, không cần bước 8 | ✅ bước 3 ✅ 2026-12-03: Mã nguồn, Trình duyệt và thiết bị (xem ghi chú bước 3). Bước 4 ✅ 2026-12-03: Đúng chức năng, Bảo mật (xem ghi chú bước 4). Bước 5 ✅ 2026-12-03: Dữ liệu, Hợp đồng và tương thích, Hiệu năng (xem ghi chú bước 5). Bước 6 ✅ 2026-12-03: Tin cậy và vận hành, Hạ tầng và triển khai, Test (xem ghi chú bước 6). Bước 7 ✅ 2026-12-03: Giao diện, SEO, Extension trình duyệt, Tài liệu (xem ghi chú bước 7). ✅ Đủ 14 nhóm |
| 9 | Chương Quy trình: các bước review, checklist và báo cáo (mức, bằng chứng, phạm vi, tác động, ca kiểm), thêm vấn đề mới | ✅ 2026-12-03 — xem ghi chú bước 9 bên dưới |
| 10 | Dọn: xoá `Playbook common - Kiểm kê review`; xoá file Review cũ đã chuyển hết; sửa link toàn Playbook; bỏ tham chiếu `#n`; cập nhật [[Playbook common - Quy ước viết]], [[Playbook v2]], bảng yêu cầu ở trên | ✅ |

### Ghi chú bước 1 (2026-12-03)

- Viết mới:
  - [[Review common]] + [[Review common - Thuật ngữ]].
  - [[Review nền tảng]] + 3 file: [[Review nền tảng - Phân loại kiểm tra]], [[Review nền tảng - Lớp tích hợp]], [[Review nền tảng - Vòng đời kiểm tra]].
- Bản đồ [[Review]] thành mục lục; file cũ ghi *(cũ, sẽ vào chương N)* cho tới khi chuyển xong.
- [[Playbook common - Quy ước viết]]: thêm "Phần viết như một cuốn sách" và quy tắc không tham chiếu `#n`.
- Mục đã chuyển trong file cũ chỉ còn một dòng "Đã chuyển: link", tiêu đề giữ nguyên để link cũ không gãy:
  - `Playbook common - Các lớp kiểm tra`: *Các lớp*, *Không chạy trùng*, *Quét editor*; bỏ *Bẫy*.
  - `Review - Quy trình` (cũ): *Phễu review*, *Việc AI hay làm sai*.
  - Bước 10 sửa link trỏ vào các tiêu đề này rồi xoá.
- Quyết định:
  - Nhãn hồ sơ dự án thay FE / BE / DevOps: Web, Extension, API, Service, DB, Bên thứ ba, Thư viện, Hạ tầng.
  - Cách kiểm có 5 loại: tự động, công cụ hỗ trợ, AI review, review thủ công, kiểm thử thủ công.
  - Mức tin cậy có 4 mức: Chắc chắn, Cần xem cảnh báo, Có căn cứ, Cần người.
  - Dòng Có căn cứ phải đủ 4 trường: căn cứ, phạm vi đã đọc, ca đã kiểm, tác động.
- Chưa đối chiếu được bản gốc:
  - Tên 9 đặc tính ISO/IEC 25010:2023: trang xem trước bị chặn, đang ghi theo hiểu biết chung.
  - Định nghĩa ISTQB CTFL v4.0: không đọc được PDF trên máy này.
  - Khi có bản đọc được thì kiểm lại [[Review nền tảng - Phân loại kiểm tra#Nhóm vấn đề]] và [[Review common - Thuật ngữ#Kiểm tra và kiểm thử]].
- Thuật ngữ chưa có cột link tới nơi chi tiết; thêm khi chương Danh mục viết xong.

### Ghi chú bước 2 (2026-12-03)

- Viết mới: [[Review áp dụng]] + [[Review áp dụng - Chọn kiểm tra cho dự án]] + [[Review áp dụng - Cấu hình review của dự án]].
  - File Chọn kiểm tra: dấu hiệu nhận ra hồ sơ từ repo; menu hồ sơ → nhóm (ma trận ✔); công nghệ → công cụ / extension; tuỳ chọn; 7 bước khảo sát; extension editor.
  - File Cấu hình review: `docs/review.md` đổi "loại dự án / mặt" thành "hồ sơ / nhóm", thêm mục *Môi trường cần xem tay*; skill `project-review` thêm gạch bớt dòng máy đã đạt, đủ 4 trường căn cứ, chuyển dòng luôn cần người, báo số dòng còn lại sau mỗi tầng.
- Chuyển khỏi file cũ:
  - `Playbook common - Các lớp kiểm tra`: bỏ hẳn *Tuỳ chọn áp dụng*, *Thiết lập* (đã sửa mọi link trỏ vào). File chỉ còn bảng *Danh mục kiểm tra*, chia vào chương Danh mục ở bước 3–8.
  - `Review - Quy trình` (cũ): *Tuỳ chọn áp dụng* còn 3 dòng thuộc chương Quy trình; *Thiết lập* 1–3 còn dòng "Đã chuyển".
- Link đã sửa sang chỗ mới: [[Review nền tảng - Lớp tích hợp]], [[Git - Review và duyệt]], mục *Công cụ AI* và bảng *Chưa kiểm được* của file này.
- Bảng tuỳ chọn mới không còn cột `#`.

### Ghi chú bước 3 (2026-12-03)

- Viết mới [[Review danh mục]] (bản đồ chương 3) và 2 nhóm:
  - [[Review mã nguồn]] (thư mục, 5 file): Định dạng và chính tả; Lint và kiểu; Thiết kế, đặt tên và comment; Code thừa, xoá và thêm đủ; Commit và phạm vi thay đổi.
  - [[Review danh mục - Trình duyệt và thiết bị]] (1 file): tải lại / đóng tab, back / forward / URL, nhiều tab / phiên, mạng chậm / mất, nhiều trình duyệt / hệ điều hành / điện thoại.
- Quyết định khung cho các nhóm sau:
  - Nhóm có từ 2 file trở lên → thư mục `Review danh mục/Review <nhóm>/` có bản đồ riêng. Nhóm 1 file → `Review danh mục/Review danh mục - <nhóm>.md`.
  - Mục *Checklist* chia theo vấn đề (cấp 3). Mỗi vấn đề một bảng 6 cột: Kiểm tra · Hồ sơ · Cách kiểm (kèm công cụ) · Mức · Bước chính · Khi thay đổi chạm.
  - Bước chính ghi theo tên bước của [[Review nền tảng - Vòng đời kiểm tra#Các bước]]: lúc gõ, commit, push, review máy, review AI, CI, review PR, sau deploy, định kỳ. Kiểm tra máy ghi "CI; sớm: …".
  - Dòng có thể làm bằng test đầu-cuối ghi "Chắc chắn khi có test; không thì Cần người".
  - File cũ chuyển hết thì xoá luôn và sửa link (không đợi bước 10): đã xoá `Review - Thiết kế và quy ước`, `Review - Xoá, thêm và rác`. Dòng chuyển lẻ khỏi file cũ còn dùng (Giao diện, Đúng nghiệp vụ, Lỗi log) → gỡ dòng, để một dòng link.
- Thêm ý mới sau research: EditorConfig + editorconfig-checker, thứ tự import, chỉ thị tắt luật (thừa / không lý do), kiểu tham số / trả về của hàm export, logic trùng khác chữ, ngưỡng độ phức tạp, kiểu đặt tên, mô tả hàm public, TODO, export / file / thư viện không dùng (knip, vulture, composer-unused), code bị comment, bfcache (`unload`, `beforeunload`, `pageshow`), URL sâu, đăng xuất rồi back, nhiều tab / phiên, mạng lỗi, browserslist / Baseline, Playwright nhiều trình duyệt, `dvh`.
- Cần kiểm tra khi áp dụng: từ điển tiếng Việt cho cspell; tên luật lint đối chiếu bản công cụ đang dùng.
- Bảng *Các mặt cần soi* của file `Review - Quy trình` cũ (nay là bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]]) đã trỏ dòng 9, 10 sang nhóm mới, thêm dòng Trình duyệt và thiết bị.

### Ghi chú bước 4 (2026-12-03)

- Viết mới 2 nhóm (thư mục, có bản đồ riêng):
  - [[Review đúng chức năng]] (4 file): Yêu cầu và luồng; Nhập liệu và trường hợp biên; Bất đồng bộ và đồng thời; Hàng loạt, nhập và xuất file.
  - [[Review bảo mật]] (6 file, theo chương của OWASP ASVS 5.0): Xác thực và phiên; Phân quyền; Đầu vào và đầu ra; File và upload; Chống lạm dụng; Bí mật, cấu hình và thư viện.
- Đã xoá `Review - Bảo mật`, `Review - Đúng nghiệp vụ và trường hợp biên`; link tới hai file đã trỏ sang nhóm mới.
- Mỗi ý chỉ ở một nơi, nơi khác để một dòng link:
  - Quyền (từng bản ghi trong lô, xuất / tải file, quyền bị thu hồi khi đang thao tác) ở Phân quyền.
  - Giới hạn số lần thử đăng nhập, cỡ trang tối đa ở Chống lạm dụng.
  - CSV injection ở Xuất file.
  - Bí mật trong commit ở Bí mật, cấu hình và thư viện.
  - Sửa cùng dữ liệu ở hai tab ở Đồng thời.
- Thêm ý mới sau research:
  - Bảo mật: CSV injection, zip slip / zip bomb, SVG chứa script, JWT không nhận `none`, cố định phiên, OAuth `state` / PKCE, SSRF thử với `127.0.0.1` / `169.254.169.254`, header / log injection, regex người dùng (ReDoS), quyền thu hồi có hiệu lực ngay, xoá metadata EXIF ảnh công khai, Semgrep, ZAP baseline.
  - Đúng chức năng: khoá lạc quan khi hai người sửa cùng bản ghi, escape `LIKE`, toàn khổ / bán khổ, phân vùng tương đương và giá trị biên, Excel cần UTF-8 có BOM, hành vi tìm kiếm (từ đồng nghĩa, trường ưu tiên, kết hợp lọc / sắp xếp / phân trang).
- Cần kiểm tra khi áp dụng: cách framework đang dùng tự đổi mã phiên sau đăng nhập; tên luật lint cấm `v-html` / `dangerouslySetInnerHTML` theo bản công cụ.
- Bảng *Các mặt cần soi* của file `Review - Quy trình` cũ (nay là bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]]) dòng 1, 2 đã trỏ sang nhóm mới.

### Ghi chú bước 5 (2026-12-03)

- Viết mới 3 nhóm:
  - [[Review dữ liệu]] (thư mục, 2 file): Migration và seeder; Toàn vẹn, xoá và sao lưu.
  - [[Review danh mục - Hợp đồng và tương thích]] (1 file): Khớp hai đầu; Bên đang dùng bản cũ; Cấu hình và biến môi trường; Nâng thư viện.
  - [[Review hiệu năng]] (thư mục, 3 file): Truy vấn, xử lý và chịu tải; Cache; Tải trang và hiển thị.
- Đã xoá `Review - Dữ liệu và migration`, `Review - Hợp đồng và tương thích`, `Review - Hiệu năng`; link tới chúng (cả ở Deploy) đã trỏ sang file mới.
- Mỗi ý chỉ ở một nơi:
  - Key đa ngôn ngữ đủ ở mọi ngôn ngữ để ở Hợp đồng (khớp code ↔ từ điển); nhóm Giao diện sau này chỉ link tới.
  - Danh sách không giới hạn / tải cả bảng để ở Hiệu năng; bỏ dòng trùng ở Chống lạm dụng.
  - Lockfile khớp khai báo để ở Bảo mật › Thư viện (CI `npm ci` báo lỗi khi lệch); Hợp đồng chỉ link.
  - Thời hạn lưu dữ liệu cá nhân để ở Bảo mật; Dữ liệu chỉ link.
- Thêm ý mới sau research:
  - Dữ liệu: CI chạy migrate → rollback → migrate và seed hai lần; kiểm thiếu migration (`makemigrations --check`, `prisma migrate diff`); script chặn sửa migration cũ; linter migration (squawk, strong_migrations); `NOT VALID` rồi `VALIDATE`, `lock_timeout`; kiểu cột (decimal, múi giờ, `utf8mb4`); seed thử không chạy ở production, không dữ liệu thật; việc ra ngoài sau khi giao dịch lưu (`afterCommit`, `on_commit`, outbox); dữ liệu dẫn xuất; xoá mềm + index duy nhất có điều kiện, khôi phục; phạm vi sao lưu, thử khôi phục (RPO, RTO).
  - Hợp đồng: sinh lại kiểu + `git diff --exit-code`; test hợp đồng (Pact); so đặc tả báo phá tương thích (oasdiff, graphql-inspector, buf); tab cũ tải chunk lỗi sau deploy; tolerant reader cho hàng đợi; header `Deprecation` / `Sunset`; kiểm biến môi trường lúc khởi động; runtime khai báo (`engines`).
  - Hiệu năng: chặn nạp lười trong test (`preventLazyLoading`, `strict_loading`); index thừa; keyset pagination; `COUNT` bảng lớn; `LIKE '%…%'`; stream file lớn; vòng lặp n²; test tải (k6); pool kết nối; bộ nhớ tăng mãi; khoá cache đủ tham số, không cache lỗi, đổi dạng dữ liệu cache khi deploy; `Cache-Control` (`immutable`, `private`, `no-store`), `Vary`, xoá cache CDN, service worker; ngân sách bundle (size-limit, Lighthouse CI); ảnh LCP không lazy + `fetchpriority`; font subset; long task; ngưỡng Core Web Vitals.
- Thuật ngữ: thêm nhóm Hợp đồng và tương thích; thêm từ mới ở Dữ liệu, Hiệu năng (có cả khoá lạc quan của bước 4).
- Cần kiểm tra khi áp dụng: lệnh kiểm thiếu migration và linter migration của framework đang dùng; tên RFC của header `Deprecation` (chỉ ghi nguồn RFC 8594 `Sunset`); `composer install` chỉ cảnh báo khi lockfile lệch, có thể cần thêm `composer validate`.
- Bảng *Các mặt cần soi* của file `Review - Quy trình` cũ (nay là bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]]) dòng 3, 4, 5 đã trỏ sang nhóm mới.

### Ghi chú bước 6 (2026-12-03)

- Viết mới 3 nhóm, mỗi nhóm 1 file:
  - [[Review danh mục - Tin cậy và vận hành]]: Xử lý lỗi; Dịch vụ ngoài; Việc nền và lịch chạy; Log và theo dõi.
  - [[Review danh mục - Hạ tầng và triển khai]]: Container; Workflow CI; IaC; Script, máy chủ và môi trường; Build và sau deploy. Quy định để ở Git / Deploy, file này chỉ liệt kê cách kiểm và link tới.
  - [[Review danh mục - Test]]: Test chạy và đủ; Test kiểm đúng; Test ổn định.
- Đã xoá `Review - Lỗi, log và vận hành`, `Review - Hạ tầng và cấu hình`, `Review - Test`; link tới chúng (cả ở Deploy) đã trỏ sang file mới.
- Mỗi ý chỉ ở một nơi:
  - Việc nền / thử lại không làm hai lần một việc giữ ở Đúng chức năng › Thao tác lặp; Tin cậy chỉ link.
  - Giá trị đổi theo môi trường đọc qua lớp cấu hình: thêm dòng vào Hợp đồng › Cấu hình và biến môi trường.
  - Mỗi môi trường dùng đúng tài nguyên: Hạ tầng › Script, máy chủ và môi trường.
  - Build chạy được: chốt ở Hạ tầng › Build và sau deploy.
- Thêm ý mới sau research:
  - Tin cậy: luật lint xử lý lỗi (`no-empty`, Ruff `E722` / `BLE001` / `S110` / `B904`), giữ lỗi gốc khi ném lại, Problem Details (RFC 9457), nơi xử lý lỗi chung / error boundary, thử lại có ngẫu nhiên và theo `Retry-After`, khoá chống lặp khi gọi API ghi của bên thứ ba, ngắt mạch, máy chủ giả (WireMock, MSW, Toxiproxy), webhook (chữ ký, chống phát lại, trả 2xx nhanh), thời hạn việc nền so với visibility timeout, lịch chạy không chồng lần / một máy, payload nhỏ, dừng worker an toàn (`SIGTERM`), log có cấu trúc và mã liên kết, theo dõi lỗi kèm phiên bản, nhật ký kiểm toán, số đo và cảnh báo (bốn tín hiệu của Google SRE).
  - Hạ tầng: `docker compose config`, hadolint `DL3007`, bí mật lúc build bằng `--mount=type=secret`, quét image (Trivy, Docker Scout), không mở cổng DB / cache, zizmor cho workflow, Checkov / Trivy config cho IaC, Infracost, drift định kỳ, thứ tự deploy, xem tỉ lệ lỗi sau deploy.
  - Test: độ phủ phần thay đổi (diff-cover, Codecov), mutation testing (Stryker, Infection, mutmut), cố định thời gian, web-first assertion và locator theo vai trò (Playwright), test chập chờn không che bằng `retries`, chặn `skip` / `only` (eslint-plugin-jest, `@vitest/eslint-plugin`, `--forbid-only`).
- Thuật ngữ: thêm độ phủ, mutation testing, mã liên kết, ngắt mạch, nhật ký kiểm toán, Problem Details, visibility timeout, ghim phiên bản, quyền tối thiểu.
- Cần kiểm tra khi áp dụng: mã luật Ruff / hadolint theo bản đang dùng; tên luật của `@vitest/eslint-plugin`; Checkov hay Trivy là công cụ chính (chọn một để không báo trùng).
- Bảng *Các mặt cần soi* của file `Review - Quy trình` cũ (nay là bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]]) dòng 6, 8, 11 đã trỏ sang nhóm mới.

### Ghi chú bước 7 (2026-12-03)

- Viết mới 4 nhóm, chương 3 đủ 14 nhóm:
  - [[Review giao diện]] (thư mục, 3 file): Hiển thị và thao tác; Truy cập được; Đa ngôn ngữ và văn bản.
  - [[Review danh mục - SEO]]: Thẻ và nội dung; Thu thập và lập chỉ mục.
  - [[Review danh mục - Extension trình duyệt]] (viết mới, không có nội dung cũ): Manifest và quyền; Service worker và vòng đời; Bảo mật; Content script; Store và phát hành.
  - [[Review danh mục - Tài liệu]]: một bảng.
- Đã xoá `Review - Giao diện`; link tới file này đã trỏ sang nhóm mới. Bảng *Các mặt cần soi* của file `Review - Quy trình` cũ (nay là bảng chọn nhóm ở [[Review quy trình - Các bước review#Bước 3. Lập checklist]]) dòng 7 trỏ sang Giao diện và SEO; thêm dòng 13 Extension, 14 Tài liệu.
- Mỗi ý chỉ ở một nơi:
  - Thẻ `a` có `href` (mở tab mới, công cụ tìm kiếm đi theo link), `title` trang, heading: ở Truy cập được; Trình duyệt và SEO chỉ link.
  - Đưa dữ liệu từ trang vào giao diện extension: ở Bảo mật › Đầu vào và đầu ra.
  - Tài liệu nhắc thứ đã xoá: ở Mã nguồn › Code thừa, xoá và thêm đủ.
- Thêm ý mới sau research:
  - Giao diện: test so ảnh chụp, dữ liệu khó (chữ dài không khoảng trắng), biến thiết kế (Stylelint), nút bị khoá phải nói lý do, kiểm thử khám phá; WCAG 2.2 AA (focus không bị che, vùng bấm 24 px, kéo thả có cách khác, đăng nhập cho dán mật khẩu, tương phản thành phần 3:1, phóng to 200% / 320 px, `prefers-reduced-motion`, `aria-live`); lint chữ viết cứng, không nối chuỗi / quy tắc số nhiều, `Intl`, `lang`, xuống dòng tiếng Nhật, bộ gõ IME (`isComposing`), `Intl.Collator`.
  - SEO: test HTML thô có nội dung, 404 thật, staging không bị lập chỉ mục và `noindex` không lọt lên production, dữ liệu có cấu trúc, Open Graph, `viewport`.
  - Extension: quyền tối thiểu / `optional_permissions` / `activeTab`, thêm quyền làm extension bị tắt khi cập nhật, service worker bị dừng sau khoảng 30 giây, listener cấp trên cùng, `chrome.alarms`, chuyển dữ liệu khi cập nhật, cấm code tải từ xa, kiểm người gửi tin nhắn, `externally_connectable`, Shadow DOM, SPA, chính sách single purpose và khai báo dữ liệu, `web-ext lint`, Playwright nạp extension.
  - Tài liệu: ADR, runbook, markdownlint, lychee, ví dụ code chạy như test, cập nhật cấu hình review của dự án.
- Thuật ngữ: thêm nhóm Extension trình duyệt, Tài liệu; thêm từ cho Giao diện và SEO, so ảnh chụp.
- Cần kiểm tra khi áp dụng: tên luật của eslint-plugin-i18next / `@intlify/eslint-plugin-vue-i18n` và luật Stylelint theo bản đang dùng; chính sách store đọc lại ở thời điểm phát hành (thay đổi thường xuyên).
- Kiểm kê còn 38 ý, đều thuộc chương 4 (Quy trình, Checklist và báo cáo) và mục lục.

### Ghi chú bước 9 (2026-12-03)

- Viết mới [[Review quy trình]] (chương 4, thư mục 3 file):
  - [[Review quy trình - Các bước review]]: khi nào review, sửa hay chỉ báo, thứ tự soi, 7 bước, bảng chọn nhóm theo thay đổi.
  - [[Review quy trình - Checklist và báo cáo]]: kết quả mỗi dòng, một phát hiện, quy tắc ghi, mẫu báo cáo, đưa lên PR.
  - [[Review quy trình - Thêm vấn đề mới]].
- Đã xoá `Review - Quy trình`, `Review - Checklist và báo cáo`; link tới hai file đã trỏ sang chương 4. Mục lục [[Review]] còn 4 chương + tra cứu, hết file cũ.
- Thay đổi so với nội dung cũ:
  - Bảng *Các mặt cần soi* (nhãn FE / BE / DevOps) thay bằng bảng chọn nhóm theo thay đổi ở bước 3; hồ sơ lấy từ cột *Hồ sơ* của từng dòng.
  - Chốt thứ tự soi theo rủi ro: Bảo mật, Đúng chức năng, Dữ liệu trước; Mã nguồn, Tài liệu sau cùng.
  - Kết quả mỗi dòng thêm 👤 Cần người; ✅ phải có đủ 4 trường căn cứ. Mã phát hiện đổi từ `#1` sang `P1` (tránh kiểu tham chiếu `#n`).
  - Mẫu báo cáo thêm cột *Mức* ở bảng tầng máy, bảng *Còn lại sau mỗi tầng*, bảng checklist 7 cột (kiểm tra, mức, kết quả, căn cứ, phạm vi, ca, tác động), trường *Tác động* cho phát hiện.
  - Thêm vấn đề mới: theo 6 thuộc tính; nhóm mới phải thêm ở 4 nơi (bản đồ Danh mục, bảng nhóm ở Nền tảng, menu hồ sơ ở Áp dụng, bảng chọn nhóm ở chương 4).
- Kiểm kê: 374 / 374 ✅.
- Thuật ngữ: thêm gạch bớt, nhãn góp ý, phiên mới (AI).

### Ghi chú bước 10 (2026-12-03)

- Đã xoá `Playbook common - Các lớp kiểm tra` và `Playbook common - Kiểm kê review`; bỏ hai dòng ở [[Playbook common]]. Link trỏ vào đã chuyển sang [[Review nền tảng - Lớp tích hợp#Các lớp]], [[Review nền tảng - Vòng đời kiểm tra#Không chạy trùng]], [[Review danh mục - Hạ tầng và triển khai#IaC]]. Cột *Thiết lập ở* của file cũ nằm ở cột *Thiết lập* trong bảng *Các lớp*.
- Không còn file `Review - …` cũ; mục lục [[Review]] còn 4 chương + tra cứu.
- Bỏ tham chiếu kiểu `#n` trong toàn Playbook v2 (Git, Deploy):
  - Cùng file: `tuỳ chọn *Tên*` (bảng ở ngay trong file, không cần link); file khác: `[[File#Tuỳ chọn áp dụng]]: *Tên*`; trong code: `Tuỳ chọn "Tên"`.
  - Bảng *Tuỳ chọn áp dụng* bỏ cột `#` (kể cả mẫu ở [[Playbook common - Quy ước viết#Mục Tuỳ chọn áp dụng]]). Bảng làm việc ở [[Playbook common - Áp dụng vào dự án]] giữ cột `#`; bản ghi thiết lập gọi theo tên.
  - Tiêu đề bỏ đuôi "(tuỳ chọn #n)", thay bằng dòng "Theo tuỳ chọn *Tên*." ngay dưới; đã sửa link trỏ vào: [[Git - AI và git#Chặn lệnh bằng cấu hình công cụ AI]], [[Git - CI#4. Bỏ job nặng khi chỉ đổi tài liệu]], [[Git - Commit#Mẫu commit message]], [[Git - Cập nhật dependency tự động#3. Tự merge]], [[Git - Tag, phiên bản và release#Release-please]].
  - Giữ nguyên: `Closes #12`, `#123` (số issue), "UAX #15" (tên chuẩn), lịch sử ở file này.
- [[Review common - Thuật ngữ]]: thêm cột *Chi tiết ở* cho mọi bảng (131 thuật ngữ); link cũ trong cột *Nghĩa* chuyển sang cột mới.
- [[Playbook common - Quy ước viết]]: thêm quy tắc nhóm từ hai file → thư mục con có bản đồ.
- Soát trùng (so từng dòng giữa các file Review, Playbook common), mỗi ý giữ một nơi gốc:
  - Lệnh `/code-review`, `/security-review` chỉ góp ý thêm → [[Review quy trình - Các bước review#Bước 4. Tầng AI]].
  - Chỉ báo lỗi khi vi phạm quy ước có ghi / có rủi ro thật → [[Review quy trình - Checklist và báo cáo#Quy tắc ghi]]; Mã nguồn, Hiệu năng chỉ link / giữ phần riêng.
  - Cách chọn dòng checklist → [[Review quy trình - Các bước review#Bước 3. Lập checklist]].
  - Type check không kiểm dữ liệu thật → dòng checklist ở [[Review mã nguồn - Lint và kiểu#Kiểu]]; bỏ câu trùng ở *Quy ước*.
  - Giữ có chủ đích: dòng link sang nơi gốc; "fail closed" ở Phân quyền và Xác thực (hai việc khác nhau); danh sách [[Review nền tảng - Phân loại kiểm tra#Luôn cần người]] (tóm tắt, dòng chi tiết ở nhóm).
  - Thuật ngữ: Idempotency chuyển sang nhóm Tin cậy và vận hành.

## Phần tiếp theo

Các phần chờ lên kế hoạch, kèm ý đã chép từ `Untitled.md` ngày 2026-12-03. Ý đã dùng ở phần Git / Review không chép lại. Sau bước này `Untitled.md` xoá được; cột "Nguồn cũ" ở các bảng trên chỉ còn là lịch sử.

### Công cụ AI

Nguồn khác: `Công cụ và hook của dự án.md` (kiểm lệch tài liệu, lệnh / kỹ năng). Đã có: khảo sát dự án, đề xuất extension ([[Review áp dụng - Chọn kiểm tra cho dự án#Công nghệ, công cụ và extension]]); quy trình áp dụng có xác nhận ([[Playbook common - Áp dụng vào dự án]]); lệnh review ([[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]]). [[Git - AI và git]] link sang khi có.

- **Tài liệu dự án cho AI**:
  - README + source tree làm bản đồ, link tới tài liệu theo từng việc (nạp ngữ cảnh, code, review, test, commit, cập nhật tài liệu, deploy).
  - AI theo link lấy vừa đủ, lập checklist, ghi kết quả, đánh dấu tiến độ, tổng hợp vấn đề.
- **Thu thập dự án**: gom logic, thông tin dự án thành tài liệu / rule / hook riêng. Xung đột với cái đang có → trình bày thay đổi để xác nhận; cho chọn bỏ, hoặc giữ bản tuỳ chỉnh riêng không commit.
- **Cách làm một việc**:
  1. Tạo plan bằng markdown.
  2. Đọc bản đồ, lấy đúng tài liệu và công cụ cần.
  3. Xác nhận rồi mới làm.
  4. Làm đến đâu đánh dấu tiến độ, ghi vấn đề và sửa đến đó.
  5. Xong thì tự review và dọn.
- Mỗi việc một phiên riêng, nạp đủ ngữ cảnh; chỉ làm trong phạm vi dự án đó.
- Thay đổi gì thì cập nhật thành phần liên quan: tài liệu, hook, test.
- Gặp điều hay → ghi lại để cập nhật Playbook.
- **Quy tắc cho AI**:
  - Kết luận có bằng chứng, không đoán; không hiểu thì hỏi.
  - Không đọc lướt, không bịa.
  - Nói đơn giản, trọng tâm, bằng tiếng Việt.
  - Không làm phức tạp, chọn giải pháp đơn giản nhất.
  - Báo cáo khách quan, đúng phạm vi, nêu nghi vấn và việc chưa làm.

### Coding

- **Quy ước viết code** (chuẩn ở phần này; [[Review mã nguồn - Thiết kế, đặt tên và comment]] chỉ soi):
  - Source tree: thứ tự import, khai báo, export; chia theo nhiệm vụ. Document tree.
  - Đặt tên file, folder, function, biến, hằng, class, interface, enum.
  - Comment ngắn; không mô tả điều code đã rõ hay điều framework / thư viện đã có; một số công nghệ cần comment input / output / return. TODO cho việc quan trọng.
  - Format, encoding, indent, dòng trống cuối file.
  - Phạm vi public / private / protected.
  - Kiểu an toàn, không `any` vô căn cứ.
  - Chia trách nhiệm và độ dài folder / file / class / hàm.
  - Không viết cứng chuỗi, số.
  - Mỗi công nghệ tìm chuẩn riêng, cài tool / extension để báo lỗi ngay khi gõ.
- **Phần dùng chung cần định nghĩa một lần**:
  - Gồm: validate, xử lý lỗi (trang lỗi, thông báo, nội dung, mã, status, log), exception, transaction, xác thực, phân quyền, message, hằng / enum, notification, log, bí mật, env, lưu trữ media, mail, API bên thứ ba, lịch sử thao tác, schema, response, slug.
  - FE và BE cùng công nghệ → dùng chung settings, validate, message, hằng, enum, ngôn ngữ.
- **Dùng thư viện có sẵn** cho auth, S3, mail, lịch sử thao tác / rollback… thay vì tự viết; hỏi trước xem có được dùng không.
- **Upload file**:
  - Validate format, tên, loại, kích thước, metadata.
  - Lưu với trạng thái chờ; quét virus (dịch vụ / cloud) xong mới cho dùng, không đạt thì khoá.
- **Dọn dữ liệu dở dang** khi mất mạng, đóng tab / trình duyệt, tắt máy:
  - Đặt trạng thái cho file / dữ liệu; job định kỳ kiểm, thử lại hoặc quay lui, dọn rác.
  - Mail cần tìm hiểu riêng.
- **Thao tác lâu ở FE**: có thanh tiến trình / trạng thái đang xử lý; cảnh báo khi reload, đóng tab giữa chừng.
- **Dialog dùng chung**:
  - Header cố định: tiêu đề theo chức năng, nút đóng.
  - Body đổi theo chức năng, cuộn khi dài.
  - Footer cố định, nút theo chức năng.
  - Click ra ngoài thì đóng; có thay đổi chưa lưu thì hỏi xác nhận khi đóng / huỷ.
- **Kiểm địa chỉ ngoài**:
  - Mail: đúng định dạng, tồn tại, còn nhận được; kiểm cả mail gửi lẫn mail nhận.
  - Slack webhook: hợp lệ, tồn tại.
- **Tìm kiếm**:
  - Ưu tiên tìm theo keyword, kèm danh sách từ đồng nghĩa.
  - Ưu tiên trường: title → mô tả ngắn → mô tả → nội dung.
  - Sắp xếp, lọc, giới hạn, phân trang.
- **Xoá mềm / trạng thái không hợp lệ**: truy vấn luôn lọc ra. Cân nhắc partial index chỉ chứa bản ghi hợp lệ để tìm nhanh hơn.
- **Slug URL**: đổi slug làm link đã chia sẻ chết. Các cách xử lý:
  - Lưu lịch sử slug → link cũ redirect sang slug mới. Slug phải duy nhất trên cả bảng hiện tại lẫn bảng lịch sử. Lịch sử phình dần, cần dọn.
  - Link theo id: đơn giản, luôn dùng được, nhưng URL kém thân thiện.
  - Slug + id ở vị trí cố định: lấy id từ URL để truy cập.
  - Slug + id + chữ ký (băm slug + id + khoá bí mật): kiểm chữ ký rồi lấy id. Đổi slug tự do, không cần lưu lịch sử; mỗi request tốn thêm bước kiểm.
- **Văn bản tiếng Nhật**:
  - Loại chữ: hiragana, katakana, kanji, romaji; full-width / half-width.
  - Chuẩn hoá ký tự bằng Unicode NFKC (thống nhất full / half-width, ký hiệu); NFKC không đổi loại chữ.
  - Chuẩn hoá cách viết (hiragana ↔ katakana) làm đổi dữ liệu gốc → chỉ dùng ở cột tìm kiếm.
  - Chuẩn hoá cách đọc kanji cần công cụ phân tích ngữ nghĩa.
  - Lưu nguyên văn người dùng nhập, thêm cột đã chuẩn hoá (thường hoá, bỏ dấu câu, khoảng trắng, icon), cập nhật mỗi khi dữ liệu đổi. Tìm trên cột chuẩn hoá bằng index phù hợp (trigram, GIN).
  - Tìm theo từ cần tách từ (morphological analysis). Tìm theo cách đọc / từ đồng nghĩa tốn công triển khai.
- **SEO, tốc độ trang**:
  - Tự host font, icon thay vì tải từ bên thứ ba (tránh CSS chặn render, phụ thuộc mạng ngoài).
  - Bỏ font, ảnh, code, tính năng thư viện không dùng. Giảm dung lượng media.
  - UI: màu sắc, bố cục dễ nhận biết, quen thuộc.
  - Đổi URL → giữ redirect từ URL cũ, đo lượt truy cập một thời gian rồi mới cân nhắc bỏ.

### Test

- Chiến lược, mức kiểm thử.
- Ca giao diện: reload, đóng tab / trình duyệt, mạng chậm / mất, back / next, vào thẳng URL.
- Giả lập lỗi bên thứ ba (AWS, mail, API): lỗi, chậm, trả dữ liệu bất thường.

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
| Cú pháp chặn lệnh trong cấu hình công cụ AI | [[Git - AI và git#Chặn lệnh bằng cấu hình công cụ AI]] |
| Giá Secret Protection / Code Security cho repo private | [[Git - Bảo mật và lộ bí mật#Tuỳ chọn áp dụng]] |
| Nút *Analyze Changed Files* của SonarQube for IDE (IDE Labs) đã ổn định chưa | [[Review nền tảng - Lớp tích hợp#Quét editor]] |
| Skill `project-review` chạy đúng các bước trên dự án thật (`$ARGUMENTS`, `argument-hint`) | [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]] |
| Mở file bằng `code -r <file>` có làm SonarQube for IDE quét không; chờ bao lâu thì Claude Code đọc được chẩn đoán | [[Review nền tảng - Lớp tích hợp#Quét editor]] |
| ID extension trong bảng khảo sát còn đúng (đặc biệt extension Docker / Container Tools) | [[Review áp dụng - Chọn kiểm tra cho dự án#Công nghệ, công cụ và extension]] |
| Workflow `deploy.yml` chạy trên GitHub thật: `toJSON(secrets)` + `jq`; lấy bản đang chạy từ Deployments API (lượt deploy lỗi cũng được tính) | [[Deploy - Quy trình triển khai#2. .github/workflows/deploy.yml]] |
| `manual.sh` với `flock` trên Ubuntu (máy viết tài liệu không có `flock`, `jq`) | [[Deploy - Quy trình triển khai#Deploy tay]] |
| `swaks --quit-after AUTH` đăng nhập SMTP mà không gửi mail | [[Deploy - Cấu hình và bí mật#Còn dùng được]] |
| Lệnh Lambda: `publish-version`, canary bằng `--routing-config`, xoá trọng số bằng `{}` | [[Deploy - Kiểu triển khai và quay lui#Lambda version và alias]] |
| `compose.sandbox.yaml` dựng được (Moto, Mailpit; ghim phiên bản image) | [[Deploy - Môi trường và sandbox#compose.sandbox.yaml]] |
| `tf-plan.sh` chạy với Terraform thật: lọc đúng hành động `delete` / tạo lại; `terraform_wrapper: false` | [[Deploy - Hạ tầng bằng Terraform#Script plan]] |

### Nội dung cũ không thuộc phần git, chuyển cho phần khác

| Nội dung cũ | Chuyển cho |
|---|---|
| `Phát hành và quay lui.md`: checklist trước / trong / sau phát hành, bảng quay lui theo loại thay đổi (migration…), cờ tính năng | [[Deploy]] ✅ |
| `Công cụ và hook của dự án.md`: quét extension editor | [[Review nền tảng - Lớp tích hợp#Quét editor]] ✅ |
| `Công cụ và hook của dự án.md`: kiểm tra lệch tài liệu, lệnh / kỹ năng của dự án | Phần công cụ AI |
| `Duy trì Playbook.md` #Lịch sử và commit: định dạng commit cho kho Obsidian | [[Playbook common - Quy ước viết#Lịch sử và commit kho]] ✅ |
