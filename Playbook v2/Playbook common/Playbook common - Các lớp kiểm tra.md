---
chu_de: playbook-common-cac-lop-kiem-tra
cap_nhat: 2026-12-02
---
# Playbook common - Các lớp kiểm tra

## Mô tả

**Tác dụng:** bức tranh chung của mọi kiểm tra tự động (format, lint, type, test, build, migrate, quét bảo mật, quét chất lượng): kiểm tra nào hợp loại dự án nào, chạy ở lớp nào. Nhờ đó mỗi kiểm tra chạy đúng chỗ, không chạy trùng, không bỏ sót.

**Dùng khi:** bắt đầu với một dự án (khảo sát công nghệ, đề xuất công cụ / extension); chọn kiểm tra cho dự án; thiết kế hook, CI, lệnh review; quyết định một kiểm tra chạy ở đâu.

## Quy ước

### Các lớp

Lớp càng sớm càng nhanh nhưng càng dễ bị bỏ qua.

| Lớp | Chạy khi | Mục đích | Bỏ qua được? | Chi tiết |
|---|---|---|---|---|
| Editor / extension | Lúc gõ, lúc mở file | Báo lỗi sớm nhất; vài công cụ chỉ có ở lớp này | Có | [[#Extension editor]] |
| Hook local | Commit, push | Chặn lỗi trước khi rời máy; nhanh, chỉ file đổi | Có (`--no-verify`, `LEFTHOOK=0`) | [[Git - Hook local]] |
| Lệnh review | Trước commit / PR, khi review PR | Gọi lại các lớp trên cho đúng phạm vi, quét editor, rồi người / AI đọc theo checklist | Có | [[Review - Quy trình]] |
| CI | Push, PR | **Nguồn sự thật**: chạy đủ, trong môi trường sạch | Không (required check) | [[Git - CI]] |
| Luật repo | Merge | Chặn push thẳng, buộc review + CI xanh | Không | [[Git - Bảo vệ nhánh và quyền]] |
| Review trên PR | Trước merge | Người + AI duyệt trên GitHub | Không | [[Git - Review và duyệt]] |

- Hook là lớp phụ để báo sớm; **CI + luật repo là lớp bắt buộc**. Kiểm tra quan trọng phải có ở CI.
- Hook chỉ chạy trên file đã đổi, mục tiêu vài giây; CI chạy toàn bộ.

### Không chạy trùng

- Mỗi lệnh kiểm tra **định nghĩa một lần** trong script của dự án (`package.json` scripts, `Makefile`, `composer.json` scripts…). Hook, CI và lệnh review cùng gọi script đó, nên không lệch nhau.
- Lệnh review **không có lệnh kiểm riêng**. Nó gọi lại hook (`lefthook run pre-commit`, `lefthook run pre-push`) hoặc script `ci` ([[Git - CI#Chạy CI ở máy]]).
- Kết quả đã có cho **đúng nội dung đó** (cùng commit, hoặc cùng phần đã stage chưa sửa thêm) → dùng lại, ghi nguồn kết quả. Sửa file sau đó → chạy lại cho file đã sửa.
- Review PR người khác → đọc kết quả CI của commit cuối PR (`gh pr checks <số>`), không chạy lại ở máy. Chỉ chạy ở máy những kiểm tra CI không có (thường là quét editor).
- Kiểm tra có ở cả editor và CI (SonarQube) → trước commit dùng editor; khi review PR dùng kết quả CI.
- Người / AI đọc diff **không báo lại** điều máy đã kiểm (format, lint, type).

### Danh mục kiểm tra

Cột *Áp dụng*: **Mọi** · **FE** (front-end) · **BE** (back-end) · **DevOps** (container, CI, IaC, script máy chủ). Dự án lấy các dòng hợp loại của mình ([[#Tuỳ chọn áp dụng]] #1, #2).

| Kiểm tra | Áp dụng | Công cụ ví dụ | Editor | pre-commit | pre-push | CI | Thiết lập ở |
|---|---|---|---|---|---|---|---|
| Format | Mọi | Prettier, Ruff format, gofmt, Laravel Pint; EditorConfig | ✔ khi lưu | ✔ file đã stage, tự sửa | | ✔ chỉ kiểm | [[Git - Hook local#Tuỳ chọn áp dụng]] #4 |
| Lint code | FE, BE | ESLint, Ruff, golangci-lint, PHP_CodeSniffer | ✔ | ✔ file đã stage | | ✔ toàn bộ | Hook #5, [[Git - CI#Tuỳ chọn áp dụng]] #4 |
| Lint style | FE | Stylelint | ✔ | ✔ file đã stage | | ✔ | Như lint code |
| Lint hạ tầng | DevOps | actionlint (workflow), hadolint (Dockerfile), shellcheck (script shell), `terraform fmt -check` + `terraform validate` + tflint (Terraform), `docker compose config` | ✔ nếu có extension | ✔ file đã stage | | ✔ | Gộp vào script lint |
| Type check | FE, BE | `tsc --noEmit`, mypy / pyright, PHPStan | ✔ | | ✔ | ✔ | Hook #10, CI #4 |
| Chính tả | Mọi | cspell | ✔ | | | | [[#Tuỳ chọn áp dụng]] #3 |
| Commit message | Mọi | commitlint | | ✔ (`commit-msg`) | | ✔ title PR | [[Git - Commit#Tuỳ chọn áp dụng]] |
| Test đơn vị / tích hợp | FE, BE | Vitest / Jest, pytest, PHPUnit / Pest | | | ✔ phần bị ảnh hưởng | ✔ toàn bộ | Hook #11, CI #4 |
| Test đầu-cuối | FE | Playwright | | | | ✔ smoke | CI #4 |
| Build | Mọi | script build, `docker build` | | | | ✔ | CI #4 |
| Migrate từ đầu + seed | BE | lệnh migrate của framework | | | | ✔ | CI #4, #5 |
| Quét bí mật | Mọi | gitleaks | | ✔ file đã stage | | ✔ | [[Git - Bảo mật và lộ bí mật]] |
| Lỗ hổng thư viện | Mọi có dependency | Dependabot alerts; `npm audit`, `composer audit`, `pip-audit` | | | | GitHub | [[Git - Cập nhật dependency tự động]] |
| Lỗ hổng code | FE, BE | CodeQL | | | | GitHub | [[Git - Bảo mật và lộ bí mật#Tuỳ chọn áp dụng]] #7 |
| Chất lượng, code trùng, lỗi tiềm ẩn | FE, BE | SonarQube for IDE (editor), SonarQube Cloud (CI) | ✔ file đang mở | | | Tuỳ chọn | [[#Extension editor]], CI #12 |
| Biến môi trường | BE | so `.env` với `.env.example` | | `post-merge` | | | Hook #12 |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Kiểm tra chạy ở hook nào / CI bước nào → bảng tuỳ chọn của [[Git - Hook local#Tuỳ chọn áp dụng]] và [[Git - CI#Tuỳ chọn áp dụng]].

| # | Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|---|
| 1 | Loại dự án | Khảo sát repo, ghi FE / BE / DevOps hoặc kết hợp | — | Repo |
| 2 | Kiểm tra dùng trong dự án | Mọi dòng của [[#Danh mục kiểm tra]] hợp loại dự án | Dự án không có phần đó (không DB → bỏ migrate) | Repo |
| 3 | Chính tả (cspell) | Chỉ ở editor | Nhóm muốn chặn lỗi chính tả → thêm vào script lint | Máy / repo |
| 4 | SonarQube for IDE | Cài | Editor không hỗ trợ | Máy |
| 5 | Gợi ý extension cho cả nhóm (`.vscode/extensions.json`) | Có, nếu nhóm dùng VS Code | Là thành viên, nhóm không đồng ý → chỉ cài trên máy mình | Repo |
| 6 | Nối SonarQube for IDE với SonarQube Cloud / Server (connected mode) | Không | Nhóm có Sonar ở CI → bật để editor dùng cùng bộ luật | Máy |
| 7 | Công cụ cho từng công nghệ | Theo [[#Khảo sát dự án và đề xuất công cụ]] | Dự án đã có công cụ làm cùng việc → giữ công cụ đang có | Repo / máy |

## Thiết lập

### Khảo sát dự án và đề xuất công cụ

Bộ khởi đầu: làm khi bắt đầu với một dự án, hoặc khi dự án thêm công nghệ mới.

1. **Dò công nghệ** theo file dấu hiệu trong repo:

| File dấu hiệu | Công nghệ | Kiểm tra máy | Extension VS Code |
|---|---|---|---|
| Mọi dự án | — | EditorConfig, gitleaks, cspell, SonarQube for IDE | `EditorConfig.EditorConfig`, `streetsidesoftware.code-spell-checker`, `SonarSource.sonarlint-vscode` |
| `package.json`, `tsconfig.json` | JS / TS | ESLint, Prettier, `tsc --noEmit`, Vitest / Jest | `dbaeumer.vscode-eslint`, `esbenp.prettier-vscode` |
| `vue` trong `package.json` | Vue | plugin ESLint của Vue, `vue-tsc` | `Vue.volar` |
| File `.css` / `.scss` | Style | Stylelint | `stylelint.vscode-stylelint` |
| `composer.json` | PHP | Laravel Pint / PHP_CodeSniffer, PHPStan, PHPUnit / Pest | `bmewburn.vscode-intelephense-client` |
| `pyproject.toml`, `requirements.txt` | Python | Ruff, mypy / pyright, pytest | `ms-python.python`, `charliermarsh.ruff` |
| `go.mod` | Go | gofmt, golangci-lint, `go test` | `golang.go` |
| `Dockerfile`, `compose.yaml` | Container | hadolint, `docker compose config` | Extension Docker / Container Tools của Microsoft |
| `.github/workflows/*.yml` | GitHub Actions | actionlint | `github.vscode-github-actions` |
| `*.tf` | Terraform | `terraform fmt -check`, `terraform validate`, tflint | `hashicorp.terraform` |
| `*.sh` | Shell | shellcheck | `timonwong.shellcheck` |

2. **Ghi môi trường làm việc**:
   - Hệ điều hành của máy dev và máy chủ, editor đang dùng.
   - Phiên bản runtime (`.nvmrc`, `.tool-versions`, `engines` trong `package.json`, `require.php` trong `composer.json`).
   - Trình quản lý gói, xem theo lockfile nào có trong repo.
   Chọn bản công cụ tương thích với các thứ trên.
3. **Đối chiếu công cụ đang có**: dự án đã có công cụ làm cùng việc (ví dụ đã có Biome thay ESLint + Prettier) → giữ cái đang có, không thêm cái thứ hai.
4. **Lập bảng đề xuất** gồm loại dự án (FE / BE / DevOps), kiểm tra máy, extension, mỗi dòng có lý do. Mang vào dự án theo [[Playbook common - Áp dụng vào dự án]]: xác nhận → cài → ghi bản ghi thiết lập.

### Extension editor

VS Code: tạo `.vscode/extensions.json` (tuỳ chọn #5) với các extension đã chọn ở bước khảo sát. Ví dụ cho dự án JS / TS:

```json
{
  "recommendations": [
    "SonarSource.sonarlint-vscode",
    "EditorConfig.EditorConfig",
    "streetsidesoftware.code-spell-checker",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "stylelint.vscode-stylelint"
  ]
}
```

- `SonarSource.sonarlint-vscode` là SonarQube for IDE (tên cũ SonarLint).
- Cài từ dòng lệnh, giống nhau trên macOS / Linux / Windows: `code --install-extension SonarSource.sonarlint-vscode`.
- JetBrains: cài plugin *SonarQube for IDE* từ Marketplace; linter thường có sẵn trong IDE.
- Máy chủ không có editor → bỏ lớp này; mọi kiểm tra quan trọng đã có ở CI.

## Cách dùng

### Quét editor

- SonarQube for IDE trên VS Code chỉ quét **file đang mở** (khi mở, sửa, lưu). Muốn quét các file của một thay đổi thì phải mở **từng file**, chờ quét xong, đọc tab *Problems*.
- Mở file từ dòng lệnh vào cửa sổ VS Code đang chạy (macOS / Linux / Windows như nhau): `code -r <file>`. Lệnh `code` phải có trong PATH; macOS cài bằng *Shell Command: Install 'code' command in PATH*.
- AI đọc kết quả: Claude Code chạy trong VS Code đọc được chẩn đoán của editor (tab Problems). Công cụ AI khác không đọc được → người mở file và chép cảnh báo cho AI.
- Lệnh / quy tắc review viết cho AI phải ghi rõ bước "mở từng file → chờ → đọc chẩn đoán" ([[Review - Quy trình#3. Lệnh review cho công cụ AI]]). Không ghi thì AI bỏ qua và báo "0 cảnh báo".
- Nút *Analyze Changed Files* ở Source Control của SonarQube for IDE đang là tính năng thử nghiệm (IDE Labs). Cần kiểm tra lại trước khi dựa vào nó.

## Bẫy

- Hook và CI gọi lệnh khác nhau → máy qua, CI đỏ (hoặc ngược lại).
- Lệnh review tự chạy lint riêng rồi hook chạy lint lần nữa → tốn thời gian, hai kết quả có thể lệch.
- Dùng lại kết quả cũ sau khi đã sửa file → báo đạt sai.
- Extension chỉ quét file đang mở → không mở file thì không thấy cảnh báo.
- Kiểm tra chỉ có ở hook → `--no-verify` là lọt.

## Nguồn

- [lefthook — lefthook run](https://lefthook.dev/usage/commands/run)
- [SonarQube for VS Code — Running an analysis](https://docs.sonarsource.com/sonarqube-for-vs-code/getting-started/running-an-analysis)
- [SonarQube for VS Code — Scan my project](https://docs.sonarsource.com/sonarqube-for-vs-code/using/scan-my-project)
- [VS Code — Workspace recommended extensions](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions)
- [GitHub CLI — gh pr checks](https://cli.github.com/manual/gh_pr_checks)
