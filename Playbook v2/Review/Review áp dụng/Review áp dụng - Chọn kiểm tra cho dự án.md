---
chu_de: review-ap-dung-chon-kiem-tra-cho-du-an
cap_nhat: 2026-12-03
---
# Review áp dụng - Chọn kiểm tra cho dự án

## Mô tả

**Tác dụng:** giống tra menu. Từ repo xác định dự án mang những hồ sơ nào (web, API, DB…). Từ hồ sơ lấy các nhóm kiểm tra cần dùng. Từ công nghệ chọn công cụ và extension. Kết quả là một bảng đề xuất để xác nhận rồi cài. Nhờ vậy dự án chỉ kiểm điều cần, không kiểm thừa.

**Dùng khi:** bắt đầu với một dự án; dự án thêm phần mới (thêm DB, thêm extension) hoặc thêm công nghệ mới. Nghĩa của hồ sơ, nhóm, cách kiểm: [[Review nền tảng - Phân loại kiểm tra]].

## Quy ước

### Nhận ra hồ sơ từ repo

Một repo thường có nhiều hồ sơ. Lấy mọi hồ sơ có dấu hiệu.

| Hồ sơ | Dấu hiệu trong repo |
|---|---|
| Web | Framework giao diện trong `package.json` (`react`, `vue`, `next`, `nuxt`, `svelte`…); thư mục `pages/`, `components/`, `resources/views/` |
| Extension | `manifest.json` có khoá `manifest_version` |
| API | Thư mục route / controller; file đặc tả `openapi.yaml`, `*.graphql` |
| Service | Thư mục `jobs/`, `workers/`, `queues/`; cấu hình hàng đợi, lịch chạy (cron, scheduler) |
| DB | Thư mục `migrations/`, `seeders/`; cấu hình kết nối DB |
| Bên thứ ba | SDK dịch vụ ngoài trong dependency (lưu trữ, mail, thanh toán); route nhận webhook; khoá API trong `.env.example` |
| Thư viện | `package.json` / `pyproject.toml` / `composer.json` khai báo để xuất bản; không có phần chạy ứng dụng |
| Hạ tầng | `Dockerfile`, `compose.yaml`, `.github/workflows/`, `*.tf`, script `*.sh` triển khai |

### Menu hồ sơ và nhóm kiểm tra

✔ = dự án mang hồ sơ đó thì dùng nhóm. Nhóm chỉ thật sự được mở trong một lần review khi thay đổi chạm tới nó ([[Review nền tảng - Phân loại kiểm tra#Sáu thuộc tính của một kiểm tra]], cột *Khi thay đổi chạm*). Danh sách nhóm chốt lại ở chương Danh mục.

| Nhóm | Web | Extension | API | Service | DB | Bên thứ ba | Thư viện | Hạ tầng |
|---|---|---|---|---|---|---|---|---|
| Mã nguồn | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Đúng chức năng | ✔ | ✔ | ✔ | ✔ | | ✔ | ✔ | |
| Dữ liệu | | | | | ✔ | | | |
| Bảo mật | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Hợp đồng và tương thích | ✔ | ✔ | ✔ | ✔ | | ✔ | ✔ | ✔ |
| Hiệu năng | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | | |
| Tin cậy và vận hành | ✔ | ✔ | ✔ | ✔ | | ✔ | ✔ | ✔ |
| Trình duyệt và thiết bị | ✔ | ✔ | | | | | | |
| Giao diện | ✔ | ✔ | | | | | | |
| SEO | ✔ trang công khai | | | | | | | |
| Extension trình duyệt | | ✔ | | | | | | |
| Hạ tầng và triển khai | | | | | | | | ✔ |
| Test | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | |
| Tài liệu | ✔ | ✔ | ✔ | ✔ | | ✔ | ✔ | ✔ |

### Công nghệ, công cụ và extension

Dò theo file dấu hiệu. Mỗi dòng cho biết công nghệ đó cần những kiểm tra máy nào và extension editor nào. Chọn bản công cụ tương thích với phiên bản runtime và trình quản lý gói của dự án.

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

- `SonarSource.sonarlint-vscode` là SonarQube for IDE (tên cũ SonarLint).
- Dự án đã có công cụ làm cùng việc (ví dụ Biome thay ESLint + Prettier) → giữ công cụ đang có, không thêm cái thứ hai.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Kiểm tra chạy ở hook nào, CI bước nào: tuỳ chọn của [[Git - Hook local#Tuỳ chọn áp dụng]] và [[Git - CI#Tuỳ chọn áp dụng]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Hồ sơ dự án | Mọi hồ sơ có dấu hiệu trong repo ([[#Nhận ra hồ sơ từ repo]]) | Người dùng nói phần nào không dùng nữa | Repo |
| Nhóm kiểm tra | Mọi nhóm có ✔ ở hồ sơ của dự án ([[#Menu hồ sơ và nhóm kiểm tra]]) | Dự án không có phần đó (không có trang công khai → bỏ SEO) | Repo |
| Công cụ cho từng công nghệ | Theo [[#Công nghệ, công cụ và extension]] | Dự án đã có công cụ cùng việc → giữ cái đang có | Repo / máy |
| Chính tả (cspell) | Chỉ ở editor | Nhóm muốn chặn lỗi chính tả → thêm vào script lint | Máy / repo |
| SonarQube for IDE | Cài | Editor không hỗ trợ | Máy |
| Nối SonarQube for IDE với SonarQube Cloud / Server (connected mode) | Không | Nhóm có Sonar ở CI → bật để editor dùng cùng bộ luật | Máy |
| Gợi ý extension cho cả nhóm (`.vscode/extensions.json`) | Có, nếu nhóm dùng VS Code | Là thành viên mà nhóm không đồng ý → chỉ cài trên máy mình | Repo |

## Thiết lập

### Khảo sát và đề xuất

Làm khi bắt đầu với một dự án, hoặc khi dự án thêm phần mới / công nghệ mới.

1. **Hồ sơ:** dò theo [[#Nhận ra hồ sơ từ repo]], ghi các hồ sơ tìm được.
2. **Nhóm kiểm tra:** lấy theo [[#Menu hồ sơ và nhóm kiểm tra]].
3. **Công nghệ:** dò theo [[#Công nghệ, công cụ và extension]].
4. **Mảng:** chia repo thành các mảng chức năng (UI, API, DB, mail, upload, SEO…) theo thư mục, mỗi mảng ghi đường dẫn, nhóm, lệnh thêm, việc xem tay; theo [[Review áp dụng - Cấu hình review của dự án#Mảng của dự án]].
5. **Môi trường làm việc:**
   - Hệ điều hành của máy dev và máy chủ; editor đang dùng.
   - Phiên bản runtime (`.nvmrc`, `.tool-versions`, `engines` trong `package.json`, `require.php` trong `composer.json`).
   - Trình quản lý gói: xem lockfile nào có trong repo.
6. **Đối chiếu công cụ đang có** trong repo và hook / CI hiện tại.
7. **Lập bảng đề xuất:** hồ sơ, nhóm, mảng, kiểm tra máy, extension; mỗi dòng có lý do. Mang vào dự án theo [[Playbook common - Áp dụng vào dự án]]: xác nhận → cài → ghi [[Playbook common - Áp dụng vào dự án#Bản ghi thiết lập]].
8. **Cấu hình review của dự án:** [[Review áp dụng - Cấu hình review của dự án]].

### Extension editor

VS Code: tạo `.vscode/extensions.json` với các extension đã chọn. Ví dụ cho dự án JS / TS:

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

- Cài từ dòng lệnh, giống nhau trên macOS / Linux / Windows: `code --install-extension SonarSource.sonarlint-vscode`.
- JetBrains: cài plugin *SonarQube for IDE* từ Marketplace; linter thường có sẵn trong IDE.
- Dùng kết quả của editor khi review: [[Review nền tảng - Lớp tích hợp#Quét editor]].

## Nguồn

- [VS Code — Workspace recommended extensions](https://code.visualstudio.com/docs/editor/extension-marketplace#_workspace-recommended-extensions)
- [Chrome Extensions — Manifest file format](https://developer.chrome.com/docs/extensions/reference/manifest)
