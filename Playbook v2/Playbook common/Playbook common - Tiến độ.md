---
loai: tien-do
cap_nhat: 2026-12-04
---
# Playbook common - Tiến độ

## Mô tả

Playbook mới, viết lại dần từ `Playbook/` cũ và ghi chú cá nhân. Bản cũ giữ nguyên để đối chiếu, dọn sau. Cách viết: [[Playbook common - Quy ước viết]]. Nhật ký từng bước của các phần đã xong nằm trong lịch sử git, không ghi ở đây.

Ký hiệu: ✅ xong · 🔄 đang làm · ⬜ chưa làm.

## Trạng thái các phần

| Phần | Trạng thái | Ghi chú |
|---|---|---|
| [[Git]] | ✅ 2026-12-02 | |
| [[Review]] | ✅ 2026-12-03 | Viết lại thành sách: nền tảng, áp dụng, danh mục (14 nhóm), quy trình, thuật ngữ |
| [[Deploy]] | ✅ 2026-12-03 | |
| [[Test]] | ✅ 2026-12-04 | Chiến lược và mức, ca kiểm, dữ liệu test, giả lập dịch vụ ngoài, đầu-cuối, chạy ở máy và CI; thuật ngữ kiểm thử ở [[Playbook common - Thuật ngữ kiểm thử]] |
| [[Công cụ AI]] | 🔄 bước 1 xong, chờ duyệt | [[#Phần công cụ AI]] |
| Coding | ⬜ | Ý ở [[#Coding]] |
| Vận hành | ⬜ | Theo dõi lâu dài, cảnh báo, xử lý và báo cáo sự cố. Chưa có ý |

## Phần công cụ AI

🔄 Kế hoạch đã duyệt 2026-12-04 (commit `a3216d7`). Bước 1 xong, chờ duyệt.

Phạm vi: **làm việc với công cụ AI viết code** (Claude Code là chính) trong một dự án: quy tắc AI phải theo, quy trình làm một việc, tài liệu dự án cho AI đọc, bảo mật khi dùng AI, lệnh / skill / hook của công cụ.

Đã có ở nơi khác, ở đây chỉ link tới:
- Mức quyền git, worktree cho phiên song song, chặn lệnh git nguy hiểm: [[Git - AI và git]].
- AI review trên PR, dịch vụ AI nào được nhận code: [[Git - Review và duyệt]].
- Quy trình mang Playbook vào dự án (bảng tuỳ chọn → xác nhận → làm → bản ghi): [[Playbook common - Áp dụng vào dự án]].
- Khảo sát công nghệ, đề xuất extension: [[Review áp dụng - Chọn kiểm tra cho dự án]].
- Skill `project-review`: [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]]. Sửa câu "phần Công cụ AI, viết sau" thành link.
- Kế hoạch test, ca cần xác nhận trước khi chạy: [[Test - Ca kiểm cho một việc]].

### Đã chốt

1. **Tên phần `Công cụ AI/`**, file `Công cụ AI - <chủ đề>.md`. Phần thường, khoảng 5 file, như [[Deploy]].
2. **Claude Code là công cụ chính**, có cấu hình mẫu đầy đủ. Công cụ khác (GitHub Copilot, Cursor, Codex) chỉ có bảng tương ứng: file hướng dẫn tên gì, đặt ở đâu, lệnh / quy tắc khai báo thế nào.
3. **File hướng dẫn trong repo: `AGENTS.md` là gốc** (nhiều công cụ cùng đọc); `CLAUDE.md` chỉ nạp `AGENTS.md` và thêm phần riêng của Claude Code. Một nội dung, không chép cho từng công cụ.
4. **Quy tắc cá nhân của tôi** (tiếng Việt, có bằng chứng, hỏi khi chưa rõ…) đặt ở tầng người dùng (`~/.claude/CLAUDE.md`), không commit vào repo công ty. Quy ước của dự án đặt ở tầng dự án. Theo [[Playbook common - Áp dụng vào dự án#Tầng ưu tiên]].
5. Không đọc `Công cụ và hook của dự án.md` của Playbook cũ; người dùng tự đối chiếu sau.

### Các bước

Mỗi bước 2–3 file, chờ xác nhận rồi mới làm bước sau. Research tài liệu chính thức của từng công cụ trước khi ghi cấu hình.

| Bước | File | Phạm vi | Trạng thái |
|---|---|---|---|
| 1 | [[Công cụ AI]] (bản đồ) | Bảng link các file; thêm dòng vào [[Playbook v2]] | ✅ chờ duyệt |
| 1 | [[Công cụ AI - Quy tắc cho AI]] | Kết luận có bằng chứng, không đoán, không bịa; hỏi khi chưa rõ; không đọc lướt; giải pháp đơn giản nhất; chỉ làm trong phạm vi việc / dự án; ngôn ngữ trả lời; báo cáo (đã làm, chưa làm, nghi vấn); việc phải hỏi trước. Đặt quy tắc ở tầng nào | ✅ chờ duyệt |
| 1 | [[Công cụ AI - Quy trình làm một việc]] | Câu giao việc; plan bằng markdown (mẫu); đọc bản đồ lấy đúng tài liệu; xác nhận rồi làm; đánh dấu tiến độ, ghi vấn đề; cập nhật thành phần liên quan (tài liệu, test, hook, `.env.example`); tự review, dọn; báo cáo; ghi bài học để cập nhật tài liệu / Playbook. Mỗi việc một phiên, quản lý ngữ cảnh; chọn model theo việc | ✅ chờ duyệt |
| 2 | `Công cụ AI - Tài liệu dự án cho AI` | `AGENTS.md` / `CLAUDE.md`: nội dung (bản đồ README + source tree, lệnh build / test / lint, quy ước, link tài liệu theo việc), giữ ngắn, các tầng (người dùng, dự án, local không commit). Thu thập dự án: AI khảo sát repo, soạn tài liệu, xung đột thì trình bày để xác nhận, cho giữ bản riêng không commit. Kiểm tài liệu lệch code | ⬜ |
| 2 | `Công cụ AI - Bảo mật và dữ liệu` | Không cho AI đọc bí mật (`.env`, khoá); không dán bí mật / dữ liệu khách vào prompt; nội dung ngoài (web, issue, comment PR, MCP) có thể chứa lệnh lừa AI (prompt injection); chế độ tự chạy và sandbox; quyền tối thiểu cho MCP | ⬜ |
| 3 | `Công cụ AI - Lệnh, skill và hook` | Claude Code: skill, hook (format sau khi sửa, chặn lệnh), quyền, MCP, subagent; bộ lệnh nên có của dự án (review đã có, plan, kế hoạch test, kiểm lệch tài liệu). Bảng tương ứng cho Copilot, Cursor, Codex, gồm định dạng lệnh review | ⬜ |
| 4 | Rà soát | Link gãy; trùng với Git / Review / Test / Playbook common; sửa link "viết sau" | ⬜ |

Ghi chú bước 1 (2026-12-04):
- Đối chiếu tài liệu Claude Code: các tầng `CLAUDE.md` / `CLAUDE.local.md`, import `@` (dấu cách viết `\ `, tối đa 4 tầng), `AGENTS.md` chỉ tự đọc khi không có `CLAUDE.md` → giữ cách `CLAUDE.md` chứa `@AGENTS.md`; plan mode, `/compact`, `/rewind` (không khôi phục thay đổi do shell), `/model`, `opusplan`, `/effort`.
- Claude Code không tự quyết tầng cá nhân hay dự án thắng khi mâu thuẫn → thêm quy tắc 12 "Tài liệu dự án thắng".
- Bỏ trùng: câu giao việc ở [[Git - AI và git]] trỏ về [[Công cụ AI - Quy trình làm một việc#Câu giao việc]]. Sửa đường dẫn cũ `Playbook v2/common/` trong câu giao việc của [[Playbook common - Áp dụng vào dự án]].
- Bước 2 thêm link: [[Công cụ AI - Quy tắc cho AI#Đặt quy tắc ở đâu]] và *Nạp ngữ cảnh* của Quy trình → file Tài liệu dự án cho AI.

Ý đã có từ ghi chú cũ → nơi nhận:

| Ý | File |
|---|---|
| Quy tắc cho AI (bằng chứng, không đọc lướt, tiếng Việt, đơn giản, báo cáo khách quan) | Quy tắc cho AI |
| Cách làm một việc (plan → bản đồ → xác nhận → tiến độ → tự review, dọn); mỗi việc một phiên; cập nhật thành phần liên quan; ghi điều hay để cập nhật Playbook | Quy trình làm một việc |
| Tài liệu dự án cho AI (README + source tree làm bản đồ, link theo việc); thu thập dự án, xung đột thì xác nhận, bản riêng không commit | Tài liệu dự án cho AI |
| Lệnh review cho công cụ AI khác Claude Code | Lệnh, skill và hook |
| Kiểm lệch tài liệu, lệnh / kỹ năng của dự án (nguồn cũ `Công cụ và hook của dự án.md`) | Tài liệu dự án cho AI; Lệnh, skill và hook |

## Phần tiếp theo

Ý chờ lên kế hoạch, chép từ ghi chú `Untitled.md` ngày 2026-12-03 và từ các phần đã viết.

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
- **Kiểm cấu hình khi khởi động**, lớp đọc cấu hình ([[Deploy - Cấu hình và bí mật]] chỉ nêu yêu cầu).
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

## Chưa kiểm được, phải thử khi áp dụng lần đầu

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
| Mở file bằng `code -r <file>` có làm SonarQube for IDE quét không; chờ bao lâu thì Claude Code đọc được chẩn đoán | [[Review nền tảng - Lớp tích hợp#Quét editor]] |
| Skill `project-review` chạy đúng các bước trên dự án thật (`$ARGUMENTS`, `argument-hint`) | [[Review áp dụng - Cấu hình review của dự án#Lệnh review cho công cụ AI]] |
| ID extension trong bảng khảo sát còn đúng (đặc biệt extension Docker / Container Tools) | [[Review áp dụng - Chọn kiểm tra cho dự án#Công nghệ, công cụ và extension]] |
| Tên 9 đặc tính ISO/IEC 25010:2023 (chưa đọc được bản gốc, đang ghi theo hiểu biết chung) | [[Review nền tảng - Phân loại kiểm tra#Nhóm vấn đề]] |
| Định nghĩa và tên kỹ thuật theo ISTQB CTFL v4.0 (chưa đọc được PDF; trang glossary trả về trống) | [[Playbook common - Thuật ngữ kiểm thử]], [[Test - Ca kiểm cho một việc#Kỹ thuật chọn ca]] |
| MSW: tên tuỳ chọn chặn request không khai báo (2.x `onUnhandledRequest`; tài liệu bản mới ghi `onUnhandledFrame`) và đường import `delay` | [[Test - Giả lập dịch vụ ngoài#Node (MSW + Vitest)]] |
| Đường dẫn API Mailpit (tìm theo người nhận, xoá hộp thư); cổng SMTP 1025 | [[Test - Giả lập dịch vụ ngoài#Mail, file, hàng đợi, AWS]] |
| pytest-django + pytest-xdist tạo DB riêng mỗi worker (trang tài liệu bị chặn) | [[Test - Dữ liệu test#Chạy song song]] |
| Job CI mẫu `e2e` và bước diff-cover chạy trên GitHub thật (`pipx run diff-cover`, `fetch-depth: 0`, `$GITHUB_STEP_SUMMARY`) | [[Test - Chạy test ở máy và CI#Job CI]] |
| Playwright: hộp thoại `beforeunload` bắt được bằng `page.close({ runBeforeUnload: true })`; tên thiết bị `Desktop Safari` | [[Test - Test đầu-cuối và trình duyệt#Ca trình duyệt]] |
| `pytest --cov-branch` / `branch = true` trong `pyproject.toml` | [[Test - Chạy test ở máy và CI#Script]] |
| `plansDirectory` của Claude Code: tên đúng, đặt ở file settings nào (chưa có ví dụ trong tài liệu) | [[Công cụ AI - Quy trình làm một việc#Tuỳ chọn áp dụng]] |
| Import `@~/…` có dấu cách và chữ có dấu tiếng Việt nạp được trên Windows | [[Công cụ AI - Quy tắc cho AI#Claude Code]] |
| Bài Fowler (test pyramid), Kent C. Dodds (testing trophy) chưa đọc được (bị chặn); file chỉ dẫn làm nguồn cho ý "không ép tỉ lệ" | [[Test - Chiến lược và mức kiểm thử#Chọn mức theo việc của code]] |
| Từ điển tiếng Việt cho cspell | [[Review mã nguồn - Định dạng và chính tả]] |
| Tên luật lint theo bản công cụ đang dùng: ESLint, Ruff, hadolint, `@vitest/eslint-plugin`, luật cấm `v-html` / `dangerouslySetInnerHTML`, eslint-plugin-i18next / `@intlify/eslint-plugin-vue-i18n`, Stylelint | [[Review mã nguồn - Lint và kiểu]], [[Review danh mục - Tin cậy và vận hành]], [[Review danh mục - Hạ tầng và triển khai]], [[Review danh mục - Test]], [[Review bảo mật - Đầu vào và đầu ra]], [[Review giao diện - Đa ngôn ngữ và văn bản]] |
| Framework đang dùng có tự đổi mã phiên sau đăng nhập không | [[Review bảo mật - Xác thực và phiên]] |
| Lệnh kiểm thiếu migration và linter migration của framework đang dùng | [[Review dữ liệu - Migration và seeder]] |
| Tên RFC của header `Deprecation` (đang chỉ ghi RFC 8594 `Sunset`) | [[Review danh mục - Hợp đồng và tương thích]] |
| `composer install` chỉ cảnh báo khi lockfile lệch → có cần thêm `composer validate` | [[Review bảo mật - Bí mật, cấu hình và thư viện]] |
| Checkov hay Trivy là công cụ quét IaC chính (chọn một để không báo trùng) | [[Review danh mục - Hạ tầng và triển khai#IaC]] |
| Chính sách store extension đọc lại ở thời điểm phát hành (thay đổi thường xuyên) | [[Review danh mục - Extension trình duyệt]] |
| Workflow `deploy.yml` chạy trên GitHub thật: `toJSON(secrets)` + `jq`; lấy bản đang chạy từ Deployments API (lượt deploy lỗi cũng được tính) | [[Deploy - Quy trình triển khai#2. .github/workflows/deploy.yml]] |
| `manual.sh` với `flock` trên Ubuntu (máy viết tài liệu không có `flock`, `jq`) | [[Deploy - Quy trình triển khai#Deploy tay]] |
| `swaks --quit-after AUTH` đăng nhập SMTP mà không gửi mail | [[Deploy - Cấu hình và bí mật#Còn dùng được]] |
| Lệnh Lambda: `publish-version`, canary bằng `--routing-config`, xoá trọng số bằng `{}` | [[Deploy - Kiểu triển khai và quay lui#Lambda version và alias]] |
| `compose.sandbox.yaml` dựng được (Moto, Mailpit; ghim phiên bản image) | [[Deploy - Môi trường và sandbox#compose.sandbox.yaml]] |
| `tf-plan.sh` chạy với Terraform thật: lọc đúng hành động `delete` / tạo lại; `terraform_wrapper: false` | [[Deploy - Hạ tầng bằng Terraform#Script plan]] |

## Đối chiếu Playbook cũ

Nơi nhận ý của từng file cũ, để người dùng đối chiếu rồi dọn `Playbook/`. Ý chưa dùng của `Untitled.md` nằm ở [[#Phần tiếp theo]].

| File cũ | Đưa vào |
|---|---|
| `Mục lục cho AI.md` | [[Playbook v2]] |
| `Playbook.md` (Năm nguyên tắc, Ba lớp tài liệu), `Khởi tạo dự án.md` | [[Playbook common - Áp dụng vào dự án]] |
| `Duy trì Playbook.md` | [[Git]], [[Git - Commit]], [[Playbook common - Quy ước viết#Lịch sử và commit kho]] |
| `Git và quy trình.md`, `Mẫu - Mô tả pull request.md` | Các file của [[Git]] |
| `Công cụ và hook của dự án.md` | [[Git - Hook local]], [[Review nền tảng - Lớp tích hợp#Quét editor]]; phần còn lại chờ [[#Phần công cụ AI]] |
| `Lệnh kiểm tra và thời điểm chạy.md` | [[Review nền tảng]] |
| `Review code - quy trình.md`, `Review - Chọn kiểm tra theo rủi ro.md`, `Review - Báo cáo phát hiện.md`, các file `Review - <mặt>.md` | [[Review]] |
| `Phát hành và quay lui.md` | [[Git - Tag, phiên bản và release]], [[Deploy]] |
| `Môi trường phát triển và dọn dẹp.md` (Cấu hình) | [[Deploy - Cấu hình và bí mật]] |
