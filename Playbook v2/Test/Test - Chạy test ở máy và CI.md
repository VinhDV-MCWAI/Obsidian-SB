---
chu_de: test-chay-test
cap_nhat: 2026-12-04
---
# Test - Chạy test ở máy và CI

## Mô tả

**Tác dụng:** test chạy cùng một cách ở máy dev, hook và CI; mỗi nơi chạy vừa đủ để nhanh; thứ tự ngẫu nhiên lộ test phụ thuộc nhau; độ phủ phần thay đổi và test chập chờn được báo, không bị che.

**Dùng khi:** thiết lập lệnh test, hook, job CI cho test; bộ test chậm; đo độ phủ; xử lý test chập chờn. Job `check` và cấu trúc CI: [[Git - CI#Nội dung CI]]. Hook: [[Git - Hook local]].

## Quy ước

### Lệnh định nghĩa một lần

Hook, CI, lệnh review cùng gọi script của dự án ([[Review nền tảng - Vòng đời kiểm tra#Không chạy trùng]]):

| Script | Chạy gì |
|---|---|
| `test` | Toàn bộ test đơn vị + tích hợp |
| `test:changed` | Chỉ test bị ảnh hưởng bởi thay đổi so với nhánh đích |
| `test:coverage` | Như `test`, kèm đo độ phủ |
| `test:e2e` | Test đầu-cuối |

### Nơi chạy

Theo các bước chung ở [[Review nền tảng - Vòng đời kiểm tra#Các bước]]; riêng cho test:

| Nơi | Chạy | Mục tiêu |
|---|---|---|
| Lúc viết | Chế độ theo dõi (watch) hoặc file đang sửa | Vài giây |
| `pre-push` | `test:changed` | Dưới 1–2 phút; dài hơn thì chỉ để CI ([[Git - Hook local#Tuỳ chọn áp dụng]]) |
| CI, mỗi PR | `test:coverage` thứ tự ngẫu nhiên; `test:e2e` trên Chromium; độ phủ phần thay đổi | Dưới 10–15 phút |
| CI, hằng đêm | `test:e2e` mọi trình duyệt; mutation testing | Không giới hạn chặt |

- Bỏ một bước khi push: [[Git - Hook local#Cách dùng]]. Kết quả CI là kết quả được tính.
- Công cụ không hỗ trợ chạy phần bị ảnh hưởng (PHPUnit, Pest) → `pre-push` chạy cả bộ nếu đủ nhanh, không thì bỏ, để CI.

### Thứ tự ngẫu nhiên

- CI chạy test theo **thứ tự ngẫu nhiên** và in seed. Fail chỉ ở một thứ tự → chạy lại với đúng seed đó ở máy để tái hiện, sửa test đang phụ thuộc nhau.
- Máy dev chạy thứ tự cố định, trừ khi đang điều tra.

### Chạy song song và chia máy

- Song song trong một máy: mặc định của Vitest, Playwright; Laravel `--parallel`, pytest-xdist khi bộ test chậm. DB riêng cho mỗi tiến trình: [[Test - Dữ liệu test#Chạy song song]].
- Chia nhiều máy (shard) khi test đầu-cuối trên CI quá 10 phút: `--shard=1/4`… mỗi máy một phần, gộp báo cáo sau.

### Test chập chờn

- CI chạy lại test fail **1 lần**: lần sau qua thì Playwright đánh dấu *flaky*, không fail job, nhưng phải được ghi nhận.
- Test chập chờn → mở issue (tên test, link lượt chạy, trace), sửa trong vòng một sprint. Trong lúc chờ, cách ly bằng `test.fixme()` kèm link issue, không tăng số lần chạy lại.
- Sửa theo nguyên nhân: phụ thuộc thứ tự / dữ liệu chung ([[Test - Dữ liệu test]]), chờ cố định thay vì chờ điều kiện ([[Test - Test đầu-cuối và trình duyệt#Viết test]]), thời gian thật, mạng ngoài.

### Báo cáo và độ phủ trên CI

- Test fail → CI giữ báo cáo HTML, trace, ảnh chụp làm artifact (30 ngày theo [[Git - CI#Tuỳ chọn áp dụng]]).
- Độ phủ phần thay đổi: diff-cover so với nhánh đích, ghi bảng vào tóm tắt của job (`$GITHUB_STEP_SUMMARY`). Chỉ báo, không chặn merge ([[Test - Chiến lược và mức kiểm thử#Độ phủ và mutation testing]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Ngưỡng độ phủ, mutation testing: [[Test - Chiến lược và mức kiểm thử#Tuỳ chọn áp dụng]]. Trình duyệt: [[Test - Test đầu-cuối và trình duyệt#Tuỳ chọn áp dụng]]. Test ở `pre-push`: [[Git - Hook local#Tuỳ chọn áp dụng]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Thứ tự ngẫu nhiên trên CI | Bật, in seed | — | Repo, CI |
| Song song trong một máy | Mặc định của công cụ; Laravel / pytest bật khi cả bộ quá 2 phút | — | Repo |
| Chia nhiều máy (shard) | Không | Test đầu-cuối trên CI quá 10 phút → 2–4 máy | CI |
| Lượt chạy hằng đêm | Có khi dự án có test đầu-cuối nhiều trình duyệt hoặc mutation testing | Không có hai thứ đó → bỏ | CI |
| Công cụ báo độ phủ phần thay đổi | diff-cover trong job (không cần dịch vụ ngoài) | Nhóm đã dùng Codecov → patch status với `informational: true` | CI / dịch vụ ngoài |
| Xử lý test chập chờn | Chạy lại 1 lần, issue + `test.fixme`, sửa trong một sprint | — | Quy ước nhóm |

## Thiết lập

### Script

Node (`package.json`):

```json
{
  "scripts": {
    "test": "vitest run",
    "test:changed": "vitest run --changed origin/main",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test"
  }
}
```

`origin/main` là nhánh đích của dự án; mô hình có `dev` thì đổi thành `origin/dev`.

Lệnh tương ứng ở ngôn ngữ khác (đặt trong `composer.json` scripts / `Makefile`):

| Script | PHP (PHPUnit / Pest) | Python (pytest) |
|---|---|---|
| `test` | `vendor/bin/phpunit` / `vendor/bin/pest` (Laravel: `php artisan test`) | `pytest` |
| `test:changed` | — (không có sẵn) | `pytest --testmon` (lần đầu chạy cả bộ để lập bản đồ) |
| `test:coverage` | `phpunit --coverage-cobertura coverage.xml` / `pest --coverage` | `pytest --cov --cov-report=xml` |

Python đo độ phủ nhánh trong `pyproject.toml`:

```toml
[tool.coverage.run]
branch = true
source = ["src"]
```

Vitest (`vitest.config.ts`): độ phủ ra `lcov` để diff-cover đọc.

```ts
export default defineConfig({
  test: {
    coverage: { provider: 'v8', reporter: ['text', 'lcov'], include: ['src/**'] },
  },
});
```

### Thứ tự ngẫu nhiên

| Công cụ | Bật trên CI | Chạy lại với seed |
|---|---|---|
| Vitest | `vitest run --sequence.shuffle.files --sequence.shuffle.tests` | thêm `--sequence.seed=<seed>` |
| pytest | Cài pytest-randomly (bật sẵn, in `Using --randomly-seed=…`); tắt ở máy: `-p no:randomly` | `pytest --randomly-seed=<seed>` |
| PHPUnit | `--order-by=random` | `--random-order-seed=<seed>` |

### Hook

`lefthook.yml` ([[Git - Hook local#2. lefthook.yml]]) gọi `npm run test:changed` ở bước `test` của `pre-push`.

### Job CI

Thêm vào job `check` của [[Git - CI#2. .github/workflows/ci.yml]], thay bước `npm test`:

```yaml
      - uses: actions/checkout@<sha>        # vX.Y.Z
        with:
          fetch-depth: 0                     # diff-cover cần lịch sử nhánh đích
      # … setup, npm ci, lint, typecheck như cũ
      - run: npm run test:coverage -- --sequence.shuffle.files --sequence.shuffle.tests
      - name: Độ phủ phần thay đổi (chỉ báo)
        if: github.event_name == 'pull_request'
        env:
          BASE: ${{ github.base_ref }}
        run: |
          pipx run diff-cover coverage/lcov.info --compare-branch="origin/$BASE" \
            --format markdown:diff-cover.md
          cat diff-cover.md >> "$GITHUB_STEP_SUMMARY"
```

Job `e2e` riêng, thêm vào `needs` của `ci-ok`:

```yaml
  e2e:
    if: github.event_name != 'pull_request' || github.event.pull_request.draft == false
    runs-on: ubuntu-latest
    timeout-minutes: 20
    # services: db giống job check (DB test cùng phiên bản production)
    steps:
      - uses: actions/checkout@<sha>        # vX.Y.Z
      - uses: actions/setup-node@<sha>      # vX.Y.Z
        with: { node-version-file: .nvmrc, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run build && npm run db:migrate && npm run db:seed
      - run: npm run test:e2e -- --project=chromium
      - uses: actions/upload-artifact@<sha> # vX.Y.Z
        if: failure()
        with:
          name: playwright-report
          path: |
            blob-report/
            test-results/
          retention-days: 30
```

Chia máy khi cần: thêm `strategy.matrix.shard: [1, 2, 3, 4]`, chạy `--shard=${{ matrix.shard }}/4`, rồi một job gộp chạy `npx playwright merge-reports --reporter html ./all-blob-reports`.

## Cách dùng

| Việc | Lệnh |
|---|---|
| Chạy lại đúng thứ tự CI đã fail | Lấy seed trong log CI → lệnh ở [[#Thứ tự ngẫu nhiên]] |
| Xem độ phủ phần thay đổi ở máy | `npm run test:coverage && pipx run diff-cover coverage/lcov.info --compare-branch=origin/main` |
| Xem test đầu-cuối fail trên CI | Tải artifact `playwright-report` → `npx playwright merge-reports --reporter html ./blob-report` rồi `npx playwright show-report`; trace trong `test-results/` mở bằng `npx playwright show-trace` |
| Chạy lại job lỗi | `gh run rerun <id> --failed` ([[Git - CI#Theo dõi]]); qua ở lần chạy lại → coi là chập chờn, mở issue |

## Bẫy

- `test:changed` dựa vào bản đồ phụ thuộc giữa file; thay đổi cấu hình, fixture, migration có thể không kéo theo test liên quan → CI chạy toàn bộ là chỗ chốt.
- Checkout nông (`fetch-depth: 1`) → diff-cover không tìm thấy nhánh đích, báo lỗi hoặc báo sai.
- Tăng số lần chạy lại để CI xanh → lỗi đồng thời thật bị che.
- Thứ tự ngẫu nhiên mà không in / lưu seed → fail một lần, không tái hiện được.

## Công cụ

- Vitest, Playwright, PHPUnit / Pest (Laravel `php artisan test`), pytest.
- Chạy phần bị ảnh hưởng: Vitest `--changed`, `vitest related`; Playwright `--only-changed`; pytest-testmon.
- Thứ tự ngẫu nhiên: Vitest `--sequence.shuffle.*`, pytest-randomly, PHPUnit `--order-by=random`.
- Song song: pytest-xdist, paratest.
- Độ phủ: `@vitest/coverage-v8`, pytest-cov, PCOV / Xdebug; diff-cover (đọc Cobertura, Clover, JaCoCo, lcov); Codecov.

## Nguồn

- [Vitest — CLI](https://vitest.dev/guide/cli)
- [Vitest — Coverage](https://vitest.dev/guide/coverage)
- [Playwright — Sharding](https://playwright.dev/docs/test-sharding)
- [Playwright — Retries](https://playwright.dev/docs/test-retries)
- [pytest-cov](https://pytest-cov.readthedocs.io/)
- [pytest-randomly](https://pypi.org/project/pytest-randomly/)
- [pytest-testmon](https://github.com/tarpas/pytest-testmon)
- [PHPUnit — Command-line runner](https://docs.phpunit.de/en/11.5/textui.html)
- [Pest — Test Coverage](https://pestphp.com/docs/test-coverage)
- [diff-cover](https://github.com/Bachmann1234/diff_cover)
