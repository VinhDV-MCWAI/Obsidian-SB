---
chu_de: test-du-lieu
cap_nhat: 2026-12-04
---
# Test - Dữ liệu test

## Mô tả

**Tác dụng:** mỗi test tự tạo đúng dữ liệu nó cần, chạy độc lập, chạy song song được và lần nào cũng cho cùng kết quả.

**Dùng khi:** viết test cần dữ liệu / DB; thiết lập DB cho test; test lúc qua lúc fail vì thứ tự chạy, ngày giờ, dữ liệu ngẫu nhiên. Seed của dự án (dữ liệu danh mục, dữ liệu thử): [[Review dữ liệu - Migration và seeder#Seeder]].

## Quy ước

### Dữ liệu của mỗi test

- Mỗi test **tự tạo dữ liệu nó cần** bằng factory, ngay trong phần chuẩn bị của test. Không dựa vào dữ liệu do test khác tạo, không dựa vào seed dữ liệu thử.
- Factory mặc định tạo bản ghi **hợp lệ với ít trường nhất**; test chỉ ghi rõ trường liên quan tới ca (`role: 'admin'`). Trạng thái hay dùng đặt thành state có tên (đã khoá, đã xoá mềm, hết hạn).
- Seed danh mục (vai trò, quốc gia… cần ở mọi môi trường) nạp một lần cho DB test. Seed dữ liệu thử dùng để dev xem tay, không dùng trong test tự động.
- File mẫu (JSON phản hồi, file upload) để ở `tests/fixtures/`, nhỏ, không chứa dữ liệu thật / cá nhân / bí mật.
- Không dùng dữ liệu production trong test tự động, kể cả bản đã ẩn danh.
- Dữ liệu ngẫu nhiên (Faker) phải tái lập được: cố định seed của Faker. Giá trị mà assert dựa vào thì ghi rõ trong test, không để ngẫu nhiên.
- Dữ liệu khó (chuỗi dài không khoảng trắng, emoji, toàn khổ, số 0 / âm) làm thành state của factory để dùng lại. Danh sách giá trị lạ: [[Review đúng chức năng - Nhập liệu và trường hợp biên#Giá trị biên và dữ liệu rỗng]].

### DB cho test

- DB thật cùng loại và phiên bản production ([[Test - Chiến lược và mức kiểm thử#Tuỳ chọn áp dụng]]).
- **Tách khỏi DB dev**: DB riêng có `_test` trong tên. Test kiểm tên DB lúc khởi động và dừng nếu sai, để không bao giờ xoá nhầm DB dev / dùng chung.
- Dựng cấu trúc bằng **chính migration của dự án**, không dùng file schema riêng.
- Dọn giữa các test:
  - Mặc định: bọc mỗi test trong giao dịch rồi rollback. Nhanh nhất.
  - Xoá dữ liệu các bảng (truncate) sau mỗi test khi: test đầu-cuối (app chạy ở tiến trình khác, không thấy giao dịch của test); code dùng nhiều kết nối; cần kiểm việc chạy sau khi giao dịch lưu (`afterCommit`, `on_commit`).
- DB ở máy dev: service trong compose của dự án, hoặc Testcontainers. Ở CI: service của job ([[Git - CI#2. .github/workflows/ci.yml]]).

### Chạy song song

- Mỗi tiến trình test dùng **DB riêng**:
  - Laravel `php artisan test --parallel` tự tạo `<db>_test_1`, `<db>_test_2`… (cần `brianium/paratest`).
  - pytest-django + pytest-xdist tự tạo DB riêng cho mỗi worker.
  - Vitest chạy các file song song nhưng không tự tách DB → tắt song song cho bộ test tích hợp (`fileParallelism: false`), hoặc mỗi file một container Testcontainers.
- Tài nguyên dùng chung khác (file, cổng, key Redis, bucket) thêm tiền tố theo tiến trình, hoặc dùng bản giả.
- Không assert theo id cố định hay thứ tự bản ghi khi truy vấn không có `ORDER BY`.

### Thời gian và ngẫu nhiên

- Code lấy "bây giờ" qua nguồn thời gian của framework (Carbon, `timezone.now()`, một hàm `now()` của dự án), để test cố định được.
- Test có ngày giờ thì cố định thời điểm:
  - Vitest: `vi.useFakeTimers()` rồi `vi.setSystemTime(new Date('2026-02-28T23:59:00Z'))`.
  - Laravel: `$this->travelTo(...)` hoặc `Carbon::setTestNow(...)`.
  - Python: `freezegun` hoặc `time-machine`.
- Ca quanh mốc thời gian (cuối ngày / tháng / năm, 29/2, múi giờ người dùng): [[Review đúng chức năng - Nhập liệu và trường hợp biên#Giá trị biên và dữ liệu rỗng]].
- UUID, mã ngẫu nhiên mà assert cần biết → truyền vào hoặc giả lập, không đoán.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Dọn DB giữa các test | Giao dịch + rollback | Test đầu-cuối, nhiều kết nối, cần kiểm `afterCommit` → truncate | Repo |
| DB test ở máy dev | Service trong compose của dự án | Không muốn chạy DB nền → Testcontainers | Repo |
| Chạy song song | Bật cho test đơn vị; test tích hợp bật khi framework tách DB theo tiến trình (Laravel, pytest-django) | Cả bộ test chạy dưới 1 phút → không cần | Repo |
| Múi giờ khi chạy test | Máy dev UTC; CI chạy thêm một lượt với múi giờ khác UTC (ví dụ `TZ=Asia/Tokyo`) | Dự án chỉ có một múi giờ và lưu UTC → bỏ lượt thêm | CI |

## Thiết lập

### Tách DB test

Laravel: `phpunit.xml` đặt DB test; test dùng trait `RefreshDatabase` (migrate một lần, mỗi test một giao dịch) hoặc `DatabaseTruncation`.

```xml
<php>
  <env name="APP_ENV" value="testing"/>
  <env name="DB_DATABASE" value="app_test"/>
</php>
```

```php
// tests/TestCase.php — dừng nếu không phải DB test
protected function setUp(): void
{
    parent::setUp();
    if (! str_contains(DB::connection()->getDatabaseName(), '_test')) {
        throw new RuntimeException('Test phải chạy trên DB có _test trong tên');
    }
}
```

pytest-django tự tạo DB `test_<tên DB>`, mặc định mỗi test một giao dịch:

```python
import pytest

@pytest.mark.django_db                    # rollback sau test
def test_tao_don(): ...

@pytest.mark.django_db(transaction=True)  # xoá dữ liệu sau test; dùng khi cần on_commit
def test_gui_mail_sau_khi_luu(): ...
```

Node: đọc `DATABASE_URL` từ `.env.test`; file setup của Vitest dừng khi tên DB không có `_test`:

```ts
// tests/setup/guard-db.ts — khai báo trong setupFiles của vitest.config
const dbName = new URL(process.env.DATABASE_URL ?? '').pathname;
if (!dbName.includes('_test')) throw new Error(`Không phải DB test: ${dbName}`);
```

### Factory

```php
// Laravel: state có tên
User::factory()->suspended()->create(['email' => 'a@example.test']);
```

```ts
// TS không cần thư viện: hàm tạo với giá trị mặc định hợp lệ
export const buildUser = (over: Partial<User> = {}): User => ({
  id: crypto.randomUUID(), name: 'Người dùng', role: 'member', ...over,
});
```

Python: factory_boy (`factory.django.DjangoModelFactory`).

## Bẫy

- Rollback giao dịch che lỗi chỉ xảy ra khi lưu thật: ràng buộc kiểm lúc commit, việc chạy sau commit không bao giờ chạy trong test.
- Factory tạo kèm quá nhiều bản ghi liên quan → test chậm, không rõ ca đang kiểm dựa vào dữ liệu nào.
- Test qua ở máy dev nhưng fail ở CI vào lúc nửa đêm UTC → test dùng giờ máy, chưa cố định thời gian.
- Sửa seed dữ liệu thử làm test fail → test đang dựa vào seed thay vì tự tạo dữ liệu.

## Công cụ

- Factory: Laravel model factories; factory_boy (Python); hàm tạo tự viết hoặc fishery (TS). Dữ liệu giả: Faker (PHP, Python), `@faker-js/faker`.
- DB trong container: Testcontainers (Node, Python, Java…).
- Chạy song song: paratest (Laravel `--parallel`), pytest-xdist.
- Cố định thời gian: Vitest fake timers, Carbon / `travelTo`, freezegun, time-machine.

## Nguồn

- [Laravel — Database Testing](https://laravel.com/docs/12.x/database-testing)
- [Laravel — Testing: Running Tests in Parallel](https://laravel.com/docs/12.x/testing#running-tests-in-parallel)
- [pytest-django — Database access](https://pytest-django.readthedocs.io/en/latest/database.html)
- [Testcontainers for Node — PostgreSQL](https://node.testcontainers.org/modules/postgresql/)
- [Vitest — vi.setSystemTime](https://vitest.dev/api/vi.html#vi-setsystemtime)
