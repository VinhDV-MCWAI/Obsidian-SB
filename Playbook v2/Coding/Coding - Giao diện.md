---
chu_de: coding-giao-dien
cap_nhat: 2026-12-04
---
# Coding - Giao diện

## Mô tả

**Tác dụng:** các mảnh giao diện lặp ở mọi màn hình (khung trang, vùng dữ liệu, form, bảng, thông báo, dialog, thao tác lâu) dựng **một lần** thành thành phần dùng chung; tính năng chỉ truyền nội dung. Người dùng gặp cùng một cách ở mọi nơi.

**Dùng khi:** bắt đầu phần giao diện của dự án; thêm màn hình, form, dialog. Dự án đã có hệ thống thiết kế thì theo dự án. Review soi ở [[Review giao diện - Hiển thị và thao tác]], [[Review giao diện - Truy cập được]], [[Review giao diện - Đa ngôn ngữ và văn bản]].

## Quy ước

### Khung trang và token

- Một khung trang chung: header, menu, vùng nội dung có breadcrumb + **tiêu đề trang + nút hành động chính ở cùng vị trí mọi trang**.
- Một nút chính nổi bật mỗi màn hình; nút nguy hiểm màu lỗi, không đặt sát nút chính.
- Màu, khoảng cách, cỡ chữ, bo góc qua **design token**; thành phần không viết thẳng mã màu / số. Màu đặt theo vai trò (chính, phụ, thành công, cảnh báo, lỗi, thông tin, chữ, nền, viền).
- Khoảng cách theo thang cố định (4 / 8 / 12 / 16 / 24 / 32). Bảng rộng cuộn ngang trong khung, không làm cả trang cuộn ngang.
- Thành phần dùng chung tự lo phần truy cập được (nhãn, focus, `aria-live`), để tính năng không phải nhớ.

### Vùng dữ liệu

Mọi vùng tải dữ liệu có đủ bốn trạng thái, dựng sẵn trong thành phần dùng chung:

| Trạng thái | Hiển thị |
|---|---|
| Đang tải | Khung xương (skeleton) giữ đúng bố cục, không nhảy trang |
| Rỗng | Câu giải thích + hành động ("Chưa có bài viết. [Tạo bài viết]"); rỗng do lọc → "Không có kết quả. [Xoá bộ lọc]" |
| Lỗi | Câu lỗi + mã tra cứu + "Thử lại", thay vùng dữ liệu |
| Có dữ liệu | Chữ quá dài cắt + tooltip hoặc xuống dòng, không vỡ bố cục |

Dữ liệu server đi qua một lớp cache truy vấn ([[Coding - Chia lớp và phần dùng chung#Lớp phía giao diện]]): request mới huỷ request cũ, kết quả cũ không đè kết quả mới.

### Form

- Một thư viện form + schema validate sinh từ đặc tả API ([[Coding - Dùng chung giữa FE và BE#Sinh từ đặc tả API]]); luật theo [[Coding - Validate]].
- Gợi ý giới hạn trước khi người dùng sai ("Tối đa 50 ký tự", bộ đếm). Kiểm khi rời ô và khi gửi, không báo lỗi khi đang gõ.
- Kiểu ô đúng (`type="email"`, `inputmode="numeric"`, `autocomplete`) để điện thoại hiện đúng bàn phím.
- Nút gửi khoá + hiện đang xử lý khi đang gửi; bấm nhiều lần chỉ gửi một lần.
- Lỗi bất kỳ → **giữ nguyên dữ liệu đã nhập**.
- Có thay đổi chưa lưu: so với dữ liệu lúc mở (trạng thái "dirty" của thư viện form), không phải "đã gõ phím"; hỏi lại khi bấm X, `Esc`, bấm ra ngoài, chuyển trang trong app, đóng tab (`beforeunload`). Lưu xong thì hết trạng thái chưa lưu.

### Bảng

- Một thành phần bảng dùng chung; phân trang, sắp xếp, lọc, tìm ở server ([[Coding - Validate#Tham số danh sách]]); trạng thái giữ trên URL để chia sẻ, quay lại được.
- Nút thao tác của hàng ở một vị trí (cuối hàng hoặc menu ba chấm).
- Thao tác hàng loạt: nói rõ "chọn tất cả" là trang này hay mọi trang; xác nhận kèm số lượng; lỗi một phần thì báo từng dòng.
- Kéo thả có cách làm khác không cần kéo (nút lên / xuống).
- Điện thoại: cuộn ngang hoặc chuyển thành thẻ.

### Thông báo và lỗi

Một cơ chế thông báo (toast), **một vị trí** cho cả ứng dụng:

| Loại | Tự tắt | Dùng khi |
|---|---|---|
| Thành công | 3–5 giây | Lưu, xoá, gửi xong |
| Thông tin | 5 giây | Việc nền đã bắt đầu, có cập nhật mới |
| Cảnh báo | ≥ 8 giây hoặc không | Thành công một phần, sắp hết hạn |
| Lỗi | **Không**, người dùng đóng | Thao tác thất bại |

- Luôn có biểu tượng + chữ, không chỉ màu. Tối đa 3 toast cùng lúc; trùng thì gộp.
- Lỗi ô nhập: chữ dưới ô. Form dài nhiều lỗi: thêm tóm tắt đầu form có link tới ô. Mất mạng / bảo trì / hết phiên: thanh cố định đầu trang.
- Câu thông báo từ khoá ngôn ngữ, có tên đối tượng ("Đã xoá danh mục 'Tin tức'"), nói chuyện gì + làm gì tiếp ([[Coding - Dùng chung giữa FE và BE#Thông báo và đa ngôn ngữ]]).

API client chung xử lý lỗi theo mã ([[Coding - Lỗi, log và phản hồi API#Mã HTTP và phân loại lỗi]]), theo thứ tự:

1. Kiểm ở giao diện có lỗi → hiện dưới ô, cuộn và focus ô lỗi đầu tiên, không gửi.
2. 422 có `fields` → gắn từng lỗi vào đúng ô, cùng cách như bước 1.
3. 409 / lỗi nghiệp vụ → toast lỗi hoặc thông báo đầu form. Bản ghi bị người khác sửa → nút tải lại bản mới.
4. 401 → báo hết phiên, chuyển trang đăng nhập, giữ đường dẫn quay lại.
5. 403 → "Bạn không có quyền …".
6. 5xx / mất mạng → toast lỗi + `trace_id` + thử lại.

### Dialog và xác nhận

Một thành phần dialog dùng chung; tính năng chỉ truyền tiêu đề, mô tả ngắn, nội dung, danh sách nút, cỡ.

```
┌──────────────────────────────────────────┐
│ Tiêu đề                              [X] │  header cố định
│ Mô tả ngắn (tuỳ chọn)                    │
├──────────────────────────────────────────┤
│ Nội dung theo tính năng                  │  body cuộn riêng
├──────────────────────────────────────────┤
│                 [Huỷ]  [Hành động chính] │  footer cố định
└──────────────────────────────────────────┘
```

- Tiêu đề nói việc gì ("Sửa quản trị viên"). Cao tối đa ~85% màn hình. Bốn cỡ: nhỏ (xác nhận), vừa (form ngắn), lớn (form dài, xem trước), toàn màn hình (điện thoại).
- Đang gửi: khoá nút chính, không đóng dialog. Lỗi: hiện trong body, không đóng, không mất dữ liệu.
- Mở thì focus ô đầu tiên, `Tab` không ra ngoài; đóng thì trả focus về nút đã mở. `Esc`, X, bấm ra ngoài đều đi qua kiểm thay đổi chưa lưu.
- Không chồng quá 2 lớp dialog; cần hơn thì chuyển thành trang riêng.

| Thao tác | Xác nhận |
|---|---|
| Xoá vĩnh viễn, không hoàn tác được | Bắt buộc; nói rõ mất gì; rất nguy hiểm → gõ tên để xác nhận |
| Xoá vào thùng rác | Không; thay bằng toast có nút "Hoàn tác" |
| Thao tác hàng loạt | Bắt buộc, nêu số lượng ("Xoá 23 bài viết?") |
| Ảnh hưởng người khác (khoá tài khoản, đổi quyền, gửi thư hàng loạt), thanh toán, gửi ra ngoài | Bắt buộc, nêu ai / gì bị ảnh hưởng |
| Lưu bình thường, đổi lọc, sắp xếp | Không |

Hộp xác nhận: tiêu đề là câu hỏi cụ thể ("Xoá danh mục 'Tin tức'?"), nêu hệ quả, nút ghi đúng hành động ("Xoá", không "OK"), focus mặc định ở nút an toàn với thao tác nguy hiểm.

### Thao tác lâu

| Thời gian | Làm |
|---|---|
| < 1 giây | Không cần chỉ báo |
| 1–10 giây | Chỉ báo đang xử lý tại chỗ (nút, vùng dữ liệu); khoá thao tác trùng |
| > 10 giây, upload, xuất / nhập file | Thanh tiến trình có phần trăm hoặc số bước; nút huỷ nếu huỷ được; server chạy nền và trả 202 ([[Coding giải pháp - Việc nền và dữ liệu dở dang]]) |

- Đang upload / gửi mà người dùng tải lại hoặc đóng tab → cảnh báo bằng `beforeunload`.
- Việc nền chạy tiếp khi rời trang: báo kết quả bằng thông báo khi xong, không bắt người dùng ngồi chờ.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Thiết kế trước cho | Máy tính (trang quản trị), không vỡ trên điện thoại | Người dùng chủ yếu dùng điện thoại → điện thoại trước | Khung trang |
| Điểm ngắt kiểm | ~360, ~768, ~1280 px | Hệ thống thiết kế có điểm ngắt riêng | Token |
| Mức truy cập được | WCAG 2.2 AA cho phần người dùng chính dùng | Trang nội bộ ít người → AA cho form và bảng | [[Review giao diện - Truy cập được]] |
| Chế độ tối | Không làm, nhưng màu vẫn qua token | Yêu cầu có | Token |
| Vị trí toast | Góc trên phải (máy tính), trên giữa (điện thoại) | Hệ thống thiết kế quy định khác | Thành phần thông báo |
| Thứ tự nút footer | Huỷ trái, nút chính phải | Hệ thống thiết kế / nền tảng quy định khác | Thành phần dialog |
| Bấm ra ngoài dialog | Đóng (qua kiểm thay đổi chưa lưu) | Dialog form dài → không đóng | Thành phần dialog |

## Thiết lập

Thư viện thường dùng; chọn một cho mỗi việc, ghi vào `AGENTS.md` mục dùng chung.

| Việc | React | Vue |
|---|---|---|
| Thành phần không kiểu dáng, lo sẵn focus và bàn phím | Radix UI, React Aria | Reka UI, Headless UI |
| Form + schema | React Hook Form + zod | VeeValidate + zod |
| Dữ liệu server, huỷ request cũ | TanStack Query | TanStack Query (Vue) |
| Bảng | TanStack Table | TanStack Table (Vue) |
| Toast | sonner | vue-sonner |

Dialog tự viết: dùng `<dialog>` + `showModal()` của trình duyệt (phần ngoài thành không bấm được, `Esc` phát sự kiện `cancel`); vẫn tự trả focus và kiểm thay đổi chưa lưu.

## Bẫy

- Mỗi màn hình tự viết dialog / toast / trạng thái tải → mỗi nơi một kiểu, sửa một lỗi phải sửa nhiều chỗ. AI hay làm vậy nếu `AGENTS.md` không ghi thành phần dùng chung.
- Tắt viền focus cho đẹp → người dùng bàn phím không biết đang ở đâu.
- Đóng dialog / reset form khi server trả lỗi → mất dữ liệu đã nhập.
- Chỉ dựng trạng thái "có dữ liệu" → rỗng hiện bảng trống không lời giải thích, lỗi hiện trang trắng.
- `beforeunload` bật thường trực → hỏi cả khi không có gì chưa lưu, người dùng quen bấm bỏ qua.
- `Enter` trong bộ gõ tiếng Nhật / Telex để chọn chữ lại gửi form → kiểm `isComposing` trước khi xử lý phím.

## Nguồn

- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [WAI-ARIA Authoring Practices — Dialog (Modal)](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- [MDN — `<dialog>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog)
- [Nielsen Norman Group — Response Time Limits](https://www.nngroup.com/articles/response-times-3-important-limits/)
