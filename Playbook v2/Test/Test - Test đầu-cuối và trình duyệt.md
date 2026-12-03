---
chu_de: test-dau-cuoi
cap_nhat: 2026-12-04
---
# Test - Test đầu-cuối và trình duyệt

## Mô tả

**Tác dụng:** luồng chính và hành vi trình duyệt (tải lại, back, nhiều tab, mất mạng) được kiểm tự động trên trình duyệt thật, chạy ổn định, fail thì có đủ dấu vết để biết vì sao.

**Dùng khi:** thiết lập Playwright cho dự án; viết test đầu-cuối cho luồng chính hoặc ca trình duyệt; test đầu-cuối chập chờn. Luồng nào cần test đầu-cuối: [[Test - Chiến lược và mức kiểm thử#Chọn mức theo việc của code]]. Ca trình duyệt cần thử: [[Review danh mục - Trình duyệt và thiết bị]].

## Quy ước

### Viết test

- Test đầu-cuối chỉ cho luồng chính và hành vi chỉ thấy được trên trình duyệt. Ca biên, ca validate để ở test tích hợp.
- Mỗi test **độc lập**: tự tạo dữ liệu (gọi API / factory trước khi mở trang), không dựa vào test chạy trước. Dọn DB giữa các test bằng truncate: [[Test - Dữ liệu test#DB cho test]].
- Tìm phần tử như người dùng thấy: `getByRole`, `getByLabel`, `getByText`; không có cách nào ổn định thì `getByTestId`. Không dùng CSS / XPath theo cấu trúc trang.
- Chờ theo điều kiện bằng assertion tự chờ (`await expect(locator).toBeVisible()`), không chờ cố định (`waitForTimeout`).
- Đăng nhập một lần trong project `setup`, lưu trạng thái (`storageState`), các test dùng lại. Test về chính luồng đăng nhập thì không dùng trạng thái đã lưu.
- Dịch vụ ngoài: app chạy ở tiến trình riêng nên giả lập bằng máy chủ giả ([[Test - Giả lập dịch vụ ngoài#Máy chủ giả WireMock]]); request từ trình duyệt ra ngoài chặn bằng `page.route`.
- Mỗi lần fail giữ lại trace, ảnh chụp, video của lần chạy lại để xem lỗi mà không phải chạy lại.

### Ca trình duyệt

| Ca | Cách viết trong Playwright |
|---|---|
| Tải lại trang giữa luồng | `await page.reload()` rồi kiểm trạng thái còn / mất đúng ý |
| Back / forward | `page.goBack()`, `page.goForward()` |
| Vào thẳng URL sâu, có bộ lọc / trang | `page.goto('/orders?status=paid&page=2')` |
| Rời trang khi có thay đổi chưa lưu | `page.once('dialog', d => …)` rồi `page.close({ runBeforeUnload: true })`, kiểm hộp thoại `beforeunload` có hiện; khi đã lưu thì không hiện |
| Nhiều tab cùng người dùng | `const tab2 = await context.newPage()` |
| Hai người dùng cùng lúc | Mỗi người một `browser.newContext({ storageState })` |
| Mất mạng | `context.setOffline(true)`, thao tác, kiểm thông báo; bật lại rồi kiểm tự phục hồi |
| Mạng chậm, API lỗi | `page.route('**/api/orders', r => r.fulfill({ status: 503 }))`; chậm: chờ trong handler rồi `route.continue()` |
| Bấm nút hai lần | `await button.dblclick()` hoặc hai lần `click()`, kiểm chỉ một bản ghi được tạo |
| Điện thoại | Project dùng `devices['iPhone 13']`; giả lập không thay được máy thật ([[Review danh mục - Trình duyệt và thiết bị#Nhiều trình duyệt, hệ điều hành, thiết bị]]) |

### So ảnh chụp

- Chỉ khi dự án chọn ([[Test - Chiến lược và mức kiểm thử#Tuỳ chọn áp dụng]]: *So ảnh chụp giao diện*).
- `await expect(page).toHaveScreenshot()`. Ảnh mẫu tạo và so **trong cùng môi trường** (image Docker của Playwright, cùng phiên bản) vì font và cách vẽ chữ khác nhau giữa hệ điều hành.
- Ẩn / cố định phần thay đổi mỗi lần (giờ, ảnh đại diện ngẫu nhiên, quảng cáo) bằng tuỳ chọn `mask`, dữ liệu cố định.
- Cập nhật ảnh mẫu (`--update-snapshots`) là một thay đổi phải review như code: người review xem ảnh mới trong PR.

### Smoke sau deploy

Một nhóm nhỏ test luồng chính gắn tag `@smoke`, chạy vào URL vừa deploy, không ghi dữ liệu thật (dùng tài khoản thử của môi trường, hoặc chỉ đọc). Gọi từ [[Deploy - Quy trình triển khai#3. Smoke test]] ở chỗ "Thêm lệnh kiểm luồng chính".

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]]. Có test đầu-cuối không, so ảnh chụp: [[Test - Chiến lược và mức kiểm thử#Tuỳ chọn áp dụng]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Trình duyệt | Chromium, chạy mỗi PR | Người dùng có nhiều Safari / Firefox → thêm project Firefox, WebKit, điện thoại; PR vẫn chạy Chromium, lượt hằng đêm chạy đủ | Repo, CI |
| Số lần chạy lại khi fail trên CI | 1 (để phát hiện test chập chờn, không để che lỗi) | — | Repo |
| Lưu trace / video | Lần chạy lại đầu tiên (`on-first-retry`); ảnh chụp khi fail | Lỗi khó tái hiện → `retain-on-failure` | Repo |
| Smoke sau deploy bằng Playwright | Có khi có giao diện | Chỉ có API → `smoke.sh` gọi endpoint là đủ | Repo, workflow deploy |
| Test extension trình duyệt | Playwright nạp extension vào Chromium ([[Review danh mục - Extension trình duyệt]]) | — | Repo |

## Thiết lập

### Cài

```bash
npm init playwright@latest          # tạo playwright.config.ts, thư mục tests/e2e
npx playwright install --with-deps chromium   # Linux / CI cần --with-deps để cài thư viện hệ thống
```

Windows, macOS, Linux đều chạy được. Máy chủ Ubuntu / CI: `--with-deps` cần quyền `sudo`.

### playwright.config.ts

```ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,            // test.only lọt vào CI → fail
  retries: process.env.CI ? 1 : 0,
  reporter: process.env.CI ? [['blob'], ['github']] : 'html',
  use: {
    baseURL: process.env.BASE_URL ?? 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  webServer: {
    command: 'npm run start:test',         // app trỏ DB test và máy chủ giả
    url: 'http://localhost:3000/health',
    reuseExistingServer: !process.env.CI,
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'], storageState: 'playwright/.auth/user.json' },
      dependencies: ['setup'],
    },
    // Dự án hỗ trợ nhiều trình duyệt: thêm firefox (Desktop Firefox), webkit (Desktop Safari), điện thoại (iPhone 13)
  ],
});
```

- Smoke sau deploy: `BASE_URL=https://stg.example.com npx playwright test --grep @smoke`. Khi có `BASE_URL` của môi trường thật, tắt `webServer` (bọc bằng `process.env.BASE_URL ? undefined : {...}`).
- Thêm `playwright/.auth/`, `test-results/`, `playwright-report/`, `blob-report/` vào `.gitignore`.

### Đăng nhập một lần

```ts
// tests/e2e/auth.setup.ts
import { test as setup, expect } from '@playwright/test';

const authFile = 'playwright/.auth/user.json';

setup('đăng nhập', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill(process.env.E2E_USER!);
  await page.getByLabel('Mật khẩu').fill(process.env.E2E_PASSWORD!);
  await page.getByRole('button', { name: 'Đăng nhập' }).click();
  await expect(page.getByRole('navigation')).toBeVisible();
  await page.context().storageState({ path: authFile });
});
```

Tài khoản thử tạo bằng seed của DB test; mật khẩu để ở biến môi trường, không viết trong code.

### Một test mẫu

```ts
import { test, expect } from '@playwright/test';

test('lọc đơn đã thanh toán, tải lại vẫn giữ bộ lọc', { tag: '@smoke' }, async ({ page }) => {
  await page.goto('/orders');
  await page.getByRole('combobox', { name: 'Trạng thái' }).selectOption('paid');
  await expect(page).toHaveURL(/status=paid/);
  await page.reload();
  await expect(page.getByRole('combobox', { name: 'Trạng thái' })).toHaveValue('paid');
});
```

## Cách dùng

```bash
npx playwright test                       # chạy cả bộ
npx playwright test --ui                  # chế độ giao diện: xem từng bước, chạy lại từng test
npx playwright test --headed -g "lọc đơn" # xem trình duyệt khi chạy một test
npx playwright codegen localhost:3000     # ghi thao tác thành code để bắt đầu một test
npx playwright show-trace test-results/<thư mục>/trace.zip   # xem trace của lần fail
```

Trace tải từ artifact của CI ([[Test - Chạy test ở máy và CI#Báo cáo và độ phủ trên CI]]) mở bằng `show-trace` hoặc trang trace.playwright.dev.

## Bẫy

- Ảnh mẫu tạo trên macOS, CI chạy Linux → so ảnh fail toàn bộ dù giao diện không đổi.
- Test dùng chung một tài khoản và sửa dữ liệu của nó khi chạy song song → test này làm hỏng test kia.
- `reuseExistingServer` bật trên CI → test chạy vào app cũ còn sót, không phải bản vừa build.
- Ca biên dồn lên đầu-cuối → bộ test chậm, chập chờn: [[Test - Chiến lược và mức kiểm thử#Bẫy]].

## Công cụ

- Playwright Test (Chromium, Firefox, WebKit; trace viewer, codegen, UI mode).
- eslint-plugin-playwright: bắt `waitForTimeout`, thiếu `await`, `test.only`.
- Image Docker `mcr.microsoft.com/playwright` (cùng phiên bản với gói) cho so ảnh chụp.

## Nguồn

- [Playwright — Configuration](https://playwright.dev/docs/test-configuration)
- [Playwright — Authentication](https://playwright.dev/docs/auth)
- [Playwright — Web server](https://playwright.dev/docs/test-webserver)
- [Playwright — Network](https://playwright.dev/docs/network)
- [Playwright — Visual comparisons](https://playwright.dev/docs/test-snapshots)
- [Playwright — Best Practices](https://playwright.dev/docs/best-practices)
