---
chu_de: coding-giai-phap-tim-kiem
cap_nhat: 2026-12-04
---
# Coding giải pháp - Tìm kiếm

## Mô tả

**Tác dụng:** một cách tìm dùng chung cho mọi ô tìm kiếm: gõ không dấu, gõ dở, gõ sai nhẹ vẫn ra; kết quả xếp đúng thứ tự và không bao giờ lộ dữ liệu người tìm không được xem.

**Dùng khi:** thêm ô tìm kiếm, trang kết quả, gợi ý khi gõ. Luật tham số ở [[Coding - Validate#Tham số danh sách]]. Review soi ở [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]], [[Review bảo mật - Phân quyền]].

## Quy ước

### Cách tìm

| Bước | Làm |
|---|---|
| Kiểm từ khoá | 2–100 ký tự, có ít nhất một chữ hoặc số (`!!` → 422; giao diện nhắc, không gọi API) |
| Chuẩn hoá | Như khi lưu: NFC / NFKC, chữ thường, **bỏ dấu cả hai phía** ([[Coding - Validate#Chuẩn hoá]]) |
| Mở rộng | Thêm từ đồng nghĩa từ bảng đồng nghĩa (`điện thoại` ↔ `smartphone`) |
| Chính xác | Tìm toàn văn theo từ khoá; từ cuối hiểu là đầu từ (gõ dở vẫn ra) |
| Gần đúng | Chỉ khi bước chính xác không ra gì: so độ giống chữ (trigram); nói rõ "Không có kết quả khớp, đang hiện kết quả gần giống" |
| Xếp hạng | Khớp tiêu đề / tên > tóm tắt > mô tả > nội dung; bằng điểm thì tên ngắn trước |
| Giới hạn | Số kết quả mỗi nhóm, độ dài đoạn trích; phân trang |

### Dữ liệu tìm

- Lưu **nguyên văn** người dùng nhập; thêm cột tìm kiếm đã chuẩn hoá (chữ thường, bỏ dấu, bỏ dấu câu, khoảng trắng thừa, emoji), cập nhật mỗi khi dữ liệu đổi.
- Index trên cột tìm kiếm (toàn văn, trigram), chỉ trên bản ghi còn hiệu lực ([[Coding - DB#Xoá mềm]]).
- Kết quả **qua cùng bộ lọc quyền** với danh sách: riêng tư, thùng rác, đang tải lên dở, thư mục khoá theo phòng ban, loại không có quyền xem → không bao giờ ra.

### Tiếng Nhật

- Có bốn loại chữ (hiragana, katakana, kanji, romaji) và full-width / half-width. NFKC thống nhất full / half-width và ký hiệu, không đổi loại chữ.
- Đổi hiragana ↔ katakana làm đổi dữ liệu gốc → chỉ áp dụng ở cột tìm kiếm.
- Không có khoảng trắng giữa từ → tìm theo từ cần tách từ (phân tích hình thái: MeCab, Sudachi, Kuromoji) hoặc dùng n-gram. Từ khoá 1–2 ký tự không tạo được trigram → cần bigram.
- Tìm theo cách đọc kanji, theo từ đồng nghĩa tốn công triển khai: chỉ làm khi nghiệp vụ cần.

### Ô tìm kiếm

- Tự tìm sau khi ngừng gõ ~0,35 s; gõ tiếp → **huỷ lần tìm cũ**, chỉ hiện kết quả mới nhất. `Enter` → trang kết quả; `Esc` / bấm ra ngoài → đóng.
- Gợi ý dưới ô và trang kết quả dùng **cùng một nguồn**.
- Từ khoá giữ trên URL. Tô đậm từ khớp bằng cùng cách chuẩn hoá như server.
- Bộ gõ tiếng Nhật / Telex: không tìm khi đang ghép chữ (`isComposing`).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Công cụ tìm | Tìm toàn văn của DB | Dữ liệu rất lớn, cần gợi ý / xếp hạng phức tạp → Meilisearch, OpenSearch (thêm việc đồng bộ, sao lưu, giám sát) | Hạ tầng |
| Tìm gần đúng | Bật, chỉ khi không có kết quả chính xác | Mã, số hiệu → tắt | Lớp tìm kiếm |
| Từ đồng nghĩa | Không | Người dùng tìm bằng nhiều cách gọi khác nhau | Bảng đồng nghĩa |
| Tiếng Nhật | n-gram / bigram | Cần tìm theo từ chính xác → tách từ bằng phân tích hình thái | Index |

## Thiết lập

| Việc | PostgreSQL | MySQL 8 |
|---|---|---|
| Bỏ dấu | Extension `unaccent` | Collation không phân biệt dấu (`utf8mb4_0900_ai_ci`) |
| Toàn văn | `tsvector` + index GIN | `FULLTEXT` index |
| Gần đúng | `pg_trgm` + index GIN `gin_trgm_ops` | Không có sẵn; dùng n-gram |
| CJK | `pg_bigm` hoặc n-gram tự tính | `FULLTEXT … WITH PARSER ngram` |

```sql
-- PostgreSQL: index trigram chỉ trên bản ghi chưa xoá
CREATE INDEX articles_search_trgm ON articles USING gin (search_text gin_trgm_ops)
  WHERE deleted_at IS NULL;
```

Cách dùng `pg_bigm`, parser `ngram` với tiếng Nhật **chưa chạy thử**.

## Bẫy

- Test tìm kiếm chỉ kiểm "có kết quả": cần hai dòng cạnh tranh và kiểm **đúng thứ tự** xếp hạng.
- Chạy tìm gần đúng song song với chính xác → kết quả rác lẫn vào kết quả đúng.
- Chuẩn hoá ở server nhưng tô đậm ở client không chuẩn hoá → khớp mà không tô.
- `unaccent` không được đánh dấu `IMMUTABLE` → không dùng trực tiếp trong index biểu thức; bọc bằng hàm riêng hoặc lưu cột đã bỏ dấu.
- `LIKE '%từ%'` trên bảng lớn không dùng được index B-tree → chậm dần theo dữ liệu.

## Nguồn

- [PostgreSQL — Full Text Search](https://www.postgresql.org/docs/current/textsearch.html), [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html), [unaccent](https://www.postgresql.org/docs/current/unaccent.html)
- [MySQL — ngram Full-Text Parser](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search-ngram.html)
- [pg_bigm](https://github.com/pgbigm/pg_bigm)
