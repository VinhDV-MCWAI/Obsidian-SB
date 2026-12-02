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
| [[Playbook common - Các lớp kiểm tra]] | ✅ chuyển từ `Git common/` (2026-12-02), thêm danh mục theo loại dự án, không chạy trùng, extension editor | `Lệnh kiểm tra và thời điểm chạy.md`; `Untitled.md` (Kiểm tra tự động) |
| [[Playbook common - Áp dụng vào dự án]] | ✅ | `Playbook/Playbook.md` #Năm nguyên tắc, #Ba lớp tài liệu; `Khởi tạo dự án.md`; `Untitled.md` (Đồng bộ dữ liệu) |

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

Phạm vi: **soi gì, lập checklist, báo thế nào** khi review một thay đổi (trước commit, trước PR, review PR người khác). Thao tác trên GitHub (nhãn góp ý, approve, AI review trên PR) ở [[Git - Review và duyệt]]. Kiểm tra máy chạy ở lớp nào ở [[Playbook common - Các lớp kiểm tra]].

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
| 1 | [[Review - Quy trình]] | Phễu review, việc AI hay làm sai, khi nào review, các mặt cần soi, các bước, thêm vấn đề mới, cấu hình review của dự án, lệnh review cho AI | ✅ | `Review code - quy trình.md`; `Review - Chọn kiểm tra theo rủi ro.md`; `Untitled.md` (Compare document, Kiểm tra tự động); ghi chú `Untitled-1` (2026-12-02) |
| 1 | [[Review - Checklist và báo cáo]] | Lập checklist một lần review, trường của phát hiện, mẫu báo cáo, đưa lên PR | ✅ | `Review - Báo cáo phát hiện.md`; ghi chú `Untitled-1` |
| 2 | [[Review - Bảo mật]] | Quyền theo bản ghi, đầu vào, truy vấn, đầu ra, bí mật / log; chống lạm dụng: rate limit, spam, DoS, đường vào vòng qua proxy / gateway / middleware, gọi URL ra ngoài | ✅ | `Review - Bảo mật.md`; `Untitled.md` (Security & abuse prevention, Thủ công or tool) |
| 2 | [[Review - Đúng nghiệp vụ và trường hợp biên]] | Tiêu chí chấp nhận, giá trị biên, rỗng / null, bất đồng bộ, đồng thời, kiểu dữ liệu (không chỉ tin test / build) | ✅ | `Review - Đúng nghiệp vụ và trường hợp biên.md`; `Untitled.md` (Code quality & correctness) |
| 3 | [[Review - Hợp đồng và tương thích]] | Mapping trường suốt chuỗi, API, env, đa ngôn ngữ, client cũ; ảnh hưởng khi nâng thư viện, thư viện ngoài phạm vi việc | ✅ | `Review - Hợp đồng và tương thích.md`; `Untitled.md` (Dependency upgrade) |
| 3 | [[Review - Dữ liệu và migration]] | Migration quay lui được / chạy trên dữ liệu thật, đổi cấu trúc theo hai bước (expand / contract), ràng buộc, giao dịch, xoá | ✅ | `Review - Dữ liệu và migration.md` |
| 3 | [[Review - Hiệu năng]] *(mới)* | N+1, phân trang, index, tải cả bảng, gọi mạng trong vòng lặp, cache và làm mới cache | ✅ | `Review - Dữ liệu và migration.md`, `Review - Vận hành, log và lỗi.md` (các dòng hiệu năng); `Untitled.md` (cache id + updated_at, performance) |
| 4 | [[Review - Lỗi, log và vận hành]] | Không nuốt lỗi; tách lỗi client / server / dịch vụ ngoài; giả lập dịch vụ ngoài lỗi; log; timeout, thử lại; việc nền chạy lại an toàn; dùng sai tài nguyên môi trường | ✅ | `Review - Vận hành, log và lỗi.md`; `Untitled.md` (Code quality: lỗi upstream) |
| 4 | [[Review - Giao diện]] *(mới)* | Chia nhóm UI / UX / truy cập được (a11y) / SEO: trạng thái tải / rỗng / lỗi, nhiều kích cỡ màn hình / trình duyệt / hệ điều hành, đa ngôn ngữ, những trang phải tự xem | ✅ | `Review code - quy trình.md` bước 8; `Untitled.md` (đa thiết bị, đa OS, SEO) |
| 4 | [[Review - Hạ tầng và cấu hình]] *(mới)* | Dockerfile, compose, workflow CI (quyền, secret, ghim phiên bản), IaC, cấu hình máy chủ, script triển khai | ✅ | `Review - Chọn kiểm tra theo rủi ro.md` (dòng container, CI) |
| 5 | [[Review - Thiết kế và quy ước]] | Đúng lớp, trùng lặp, đặt tên, comment, hardcode, kiểu `any`, phạm vi public / private, độ dài; chỉ báo khi vi phạm quy ước có ghi hoặc rủi ro thật | ✅ | `Review - Thiết kế và quy ước.md`; `Untitled.md` (Review trong và sau khi coding) |
| 5 | [[Review - Xoá, thêm và rác]] | Xoá hết tham chiếu, thêm đủ nơi đăng ký, rác, phạm vi commit | ✅ | `Review - Xoá, thêm và rác.md` |
| 5 | [[Review - Test]] | Test chứng minh thay đổi, ca biên / lỗi / không quyền, test độc lập, đã chạy thật | ✅ | `Review - Test.md` |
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
- Soi diff hạ tầng: [[Review - Hạ tầng và cấu hình]].
- Đổi cấu trúc dữ liệu theo hai bước: [[Review - Dữ liệu và migration]].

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
- Link về Deploy từ [[Git - Tag, phiên bản và release#Bản đang chạy trên production]] và [[Review - Hạ tầng và cấu hình]].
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
| `Phát hành và quay lui.md` | Quy trình, Kiểu triển khai và quay lui ✅; dòng "debug tắt" do [[Review - Bảo mật]] soi; "đổi đường dẫn / cổng" thêm vào [[Review - Hạ tầng và cấu hình#Script triển khai và cấu hình máy chủ]] ✅ |

## Làm lại phần review thành sách (kế hoạch 2026-12-03, chờ chốt)

Phần [[Review]] và [[Playbook common - Các lớp kiểm tra]] viết xong nhưng thiếu, khó tra. Làm lại thành một cuốn sách: mục lục → chương → mục, có bảng thuật ngữ để tra, nội dung đi theo thứ tự hoặc gom nhóm, để người và AI xác định nhanh, đúng nội dung và thứ tự các bước.

### Yêu cầu của người dùng (không được bỏ sót)

Ghi lại từ trao đổi ngày 2026-12-03. Mỗi dòng phải có chỗ trong sách; làm xong đánh ✅.

| Yêu cầu | Đưa vào |
|---|---|
| Định nghĩa, phân loại, giải thích từng loại kiểm tra theo nhóm. Danh sách người dùng nhớ chỉ là gợi ý, chưa đúng và đủ: phải research để định nghĩa đầy đủ, chuẩn | Chương Danh mục ⬜ |
| Ví dụ người dùng nêu: lint, type, test, build, migrate, seeder, quét bảo mật, quét chất lượng, format, chính tả, logic trùng, comment, commit message, quét env, lỗ hổng thư viện, import / export / khai báo / file / folder không dùng, cache, UI, UX, SEO, kiểu input / output / return, database, trình duyệt (reload, đóng tab, back / next, nhiều trình duyệt) | Chương Danh mục ⬜ |
| Phạm vi áp dụng: front-end, back-end, API, service, dịch vụ bên thứ ba, DevOps, database, extension trình duyệt… Có một công nghệ → lướt như menu, chọn đúng loại kiểm tra | Chương Áp dụng (hồ sơ dự án) ⬜ |
| Phân loại cách kiểm: tự động (extension IDE), bán tự động (Sonar), AI, thủ công; dùng thuật ngữ chuẩn thay cách gọi của người dùng | Chương Nền tảng ⬜ |
| Lớp tích hợp: extension IDE, hook nào (pre-commit, pre-push…), CI / CD, lệnh review; mỗi lớp dùng khi nào, ở đâu, tác dụng gì | Chương Nền tảng ⬜ |
| Vòng đời review: mỗi kiểm tra đặt vào bước phù hợp; không chạy trùng; không kiểm điều không cần; lấy ngữ cảnh đúng, nhanh, không tốn tài nguyên | Chương Nền tảng ⬜ |
| Mức tin cậy: lint, type, chính tả… là chắc chắn → loại khỏi danh sách. Mỗi bước gạch bớt, chỉ chuyển phần chưa chắc sang bước sau; người review cuối ít việc nhất | Chương Nền tảng + Quy trình ⬜ |
| Mỗi lần review lập checklist: đã kiểm gì, mức nào, bằng chứng, phạm vi, tác động, ca kiểm; không đoán, không đọc lướt; kiểm sâu phần chưa chắc (test, logic, so yêu cầu / tài liệu, hiệu năng) | Chương Quy trình ⬜ |
| Dùng bảng cho định nghĩa, phân loại, phạm vi, trạng thái | Mọi chương ⬜ |
| Viết rõ, gọn, đúng trọng tâm, dễ hiểu, chính xác | Mọi chương ⬜ |
| Không tham chiếu kiểu `#4`, `#5`; link tới mục trong cùng file hoặc file khác | Mọi chương + quét toàn Playbook ⬜ |
| Bảng thuật ngữ riêng để tra cứu | Review common - Thuật ngữ ⬜ |
| Làm theo kế hoạch đã ghi, từng bước, không mất thông tin cũ | Bước kiểm kê + bảng bước ⬜ |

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

### Nguồn cũ phải kiểm kê

Mỗi ý cũ phải có nơi nhận: chương nào của sách, hoặc phần khác (Coding, Test) nếu là cách viết code chứ không phải kiểm tra.

- `Playbook v2/Review/` (13 file), [[Playbook common - Các lớp kiểm tra]].
- Mục [[#Phần tiếp theo]] của file này: ý Coding, Test có liên quan tới kiểm tra.
- `Playbook/03 Review code/`, `04 Chuẩn chung/`, `05 Validate/`, `06 Giao diện/`, `07 Giải pháp thường gặp/`.
- `Testing/Aggregates/Testing.md`: ca kiểm thử UI, input, quyền, đồng thời, file, export, phi chức năng.

### Các bước

Mỗi bước chờ xác nhận rồi mới làm bước sau.

| Bước | Việc | Trạng thái |
|---|---|---|
| 0 | Kiểm kê: bảng mọi ý trong nguồn cũ → nơi nhận. Để ở file tạm `Playbook common - Kiểm kê review`, xoá khi xong | ⬜ |
| 1 | Research khung nhóm. Viết Thuật ngữ + chương Nền tảng (phân loại, mức tin cậy, vòng đời, lớp tích hợp) | ⬜ |
| 2 | Chương Áp dụng: hồ sơ dự án (menu), khảo sát công nghệ, cấu hình review của dự án, lệnh AI | ⬜ |
| 3–8 | Chương Danh mục: mỗi bước 2–3 nhóm, research từng nhóm; đánh ✅ ở bảng kiểm kê | ⬜ |
| 9 | Chương Quy trình: các bước review, checklist và báo cáo (mức, bằng chứng, phạm vi, tác động, ca kiểm), thêm vấn đề mới | ⬜ |
| 10 | Dọn: xoá file Review cũ đã chuyển hết; sửa link toàn Playbook; bỏ tham chiếu `#n`; cập nhật [[Playbook common - Quy ước viết]], [[Playbook v2]], bảng yêu cầu ở trên | ⬜ |

## Phần tiếp theo

Các phần chờ lên kế hoạch, kèm ý đã chép từ `Untitled.md` ngày 2026-12-03. Ý đã dùng ở phần Git / Review không chép lại. Sau bước này `Untitled.md` xoá được; cột "Nguồn cũ" ở các bảng trên chỉ còn là lịch sử.

### Công cụ AI

Nguồn khác: `Công cụ và hook của dự án.md` (kiểm lệch tài liệu, lệnh / kỹ năng). Đã có: khảo sát dự án, đề xuất extension ([[Playbook common - Các lớp kiểm tra#Khảo sát dự án và đề xuất công cụ]]); quy trình áp dụng có xác nhận ([[Playbook common - Áp dụng vào dự án]]); lệnh review ([[Review - Quy trình#3. Lệnh review cho công cụ AI]]). [[Git - AI và git]] link sang khi có.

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

- **Quy ước viết code** (chuẩn ở phần này; [[Review - Thiết kế và quy ước]] chỉ soi):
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
| Cú pháp chặn lệnh trong cấu hình công cụ AI | [[Git - AI và git#Chặn lệnh bằng cấu hình công cụ AI (tuỳ chọn #2)]] |
| Giá Secret Protection / Code Security cho repo private | [[Git - Bảo mật và lộ bí mật#Tuỳ chọn áp dụng]] |
| Nút *Analyze Changed Files* của SonarQube for IDE (IDE Labs) đã ổn định chưa | [[Playbook common - Các lớp kiểm tra#Quét editor]] |
| Skill `project-review` chạy đúng các bước trên dự án thật (`$ARGUMENTS`, `argument-hint`) | [[Review - Quy trình#3. Lệnh review cho công cụ AI]] |
| Mở file bằng `code -r <file>` có làm SonarQube for IDE quét không; chờ bao lâu thì Claude Code đọc được chẩn đoán | [[Playbook common - Các lớp kiểm tra#Quét editor]] |
| ID extension trong bảng khảo sát còn đúng (đặc biệt extension Docker / Container Tools) | [[Playbook common - Các lớp kiểm tra#Khảo sát dự án và đề xuất công cụ]] |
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
| `Công cụ và hook của dự án.md`: quét extension editor | [[Playbook common - Các lớp kiểm tra#Quét editor]] ✅ |
| `Công cụ và hook của dự án.md`: kiểm tra lệch tài liệu, lệnh / kỹ năng của dự án | Phần công cụ AI |
| `Duy trì Playbook.md` #Lịch sử và commit: định dạng commit cho kho Obsidian | [[Playbook common - Quy ước viết#Lịch sử và commit kho]] ✅ |
