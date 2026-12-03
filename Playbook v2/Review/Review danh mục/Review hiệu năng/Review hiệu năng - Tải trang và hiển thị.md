---
chu_de: review-hieu-nang-tai-trang-hien-thi
cap_nhat: 2026-12-03
---
# Review hiệu năng - Tải trang và hiển thị

## Mô tả

**Tác dụng:** trang tải nhanh, không nhảy bố cục, phản hồi thao tác ngay, kể cả trên điện thoại và mạng chậm. Đo bằng Core Web Vitals; Google cũng dùng các chỉ số này khi xếp hạng tìm kiếm.

**Dùng khi:** thay đổi chạm tới thư viện phía trình duyệt, cách tách / tải code, ảnh, font, icon, script bên thứ ba, component danh sách / bảng lớn, xử lý sự kiện cuộn / gõ, hiệu ứng chuyển động.

## Quy ước

- Ngưỡng tốt của Core Web Vitals (tính ở 75% lượt xem): **LCP ≤ 2,5 giây**, **INP ≤ 200 mili giây**, **CLS ≤ 0,1**.
- Đặt ngân sách (budget) cho kích thước bundle và điểm Lighthouse của trang chính, để máy đo thay người đoán. Vượt ngân sách thì PR phải ghi lý do.
- Số đo trong phòng thử (Lighthouse) khác số đo người dùng thật (CrUX, RUM); thay đổi lớn thì xem cả hai.

## Checklist

### Bundle và tài nguyên

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Bundle không vượt ngân sách kích thước | Web, Extension | Tự động: size-limit hoặc ngân sách của Lighthouse CI | Chắc chắn khi có ngân sách | CI | Thêm / nâng thư viện, import mới |
| Thư viện mới có lý do, không có thứ nhỏ hơn / có sẵn của trình duyệt; import từng phần thay vì cả thư viện | Web, Extension | Công cụ hỗ trợ: phân tích bundle (rollup-plugin-visualizer, webpack-bundle-analyzer); AI review | Cần xem cảnh báo | Review AI | Thêm thư viện, import |
| Trang / component nặng, ít dùng được tải khi cần (lazy load, `import()` động) | Web | AI review | Có căn cứ | Review AI | Route mới, component nặng |
| Script bên thứ ba (phân tích, chat, quảng cáo) tải không chặn trang (`async` / `defer`, tải sau) | Web | Lighthouse; AI review | Cần xem cảnh báo | CI; Review AI | Thêm script ngoài |
| Server nén phản hồi (gzip / brotli) cho file chữ (HTML, JS, CSS, JSON) | Web, Hạ tầng | Lighthouse; AI review cấu hình server | Cần xem cảnh báo | Định kỳ | Cấu hình server / CDN |

### Ảnh, font, icon

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Ảnh có `width` / `height` (hoặc `aspect-ratio`) để không nhảy bố cục | Web | Lighthouse; AI review | Cần xem cảnh báo | CI; Review AI | Ảnh, video, khung nhúng |
| Ảnh đúng kích thước hiển thị (`srcset`, `sizes`), nén, định dạng hiện đại (AVIF / WebP) | Web | Lighthouse; component ảnh của framework | Cần xem cảnh báo | CI | Ảnh mới |
| Ảnh ngoài màn hình đầu tải khi cần (`loading="lazy"`); ảnh chính màn hình đầu (ảnh LCP) **không** lazy, có `fetchpriority="high"` | Web | AI review; Lighthouse | Cần xem cảnh báo | Review AI | Ảnh đầu trang, danh sách ảnh |
| Font tự host, chỉ tải kiểu / độ đậm dùng tới, có `font-display`; font tiếng Nhật / tiếng Việt cắt bộ ký tự (subset) hoặc dùng font hệ thống | Web | AI review; tab Network | Có căn cứ | Review AI | Font mới |
| Icon dùng bộ SVG chỉ gồm icon cần, không tải cả bộ font icon | Web | AI review; phân tích bundle | Có căn cứ | Review AI | Icon |

### Hiển thị và phản hồi thao tác

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không render lại liên tục (vòng lặp cập nhật state, tính toán nặng mỗi lần render, prop là đối tượng tạo mới mỗi lần) | Web, Extension | AI review; công cụ profiler của framework (React DevTools Profiler, Vue DevTools) | Có căn cứ | Review AI | Component, state |
| Ô tìm kiếm / sự kiện cuộn / đổi cỡ cửa sổ có debounce / throttle | Web, Extension | AI review | Có căn cứ | Review AI | Xử lý sự kiện gõ, cuộn |
| Danh sách / bảng rất dài có phân trang hoặc ảo hoá (virtualization) | Web, Extension | AI review; kiểm thử thủ công với dữ liệu lớn | Có căn cứ | Review AI | Danh sách, bảng |
| Việc nặng ở luồng chính không kéo dài quá 50 mili giây (long task): chia nhỏ, chuyển sang Web Worker | Web, Extension | Tab Performance của DevTools | Cần người | Review PR | Xử lý dữ liệu ở trình duyệt |
| Hiệu ứng chuyển động dùng `transform` / `opacity`, không đổi kích thước / vị trí bố cục mỗi khung hình | Web | AI review | Có căn cứ | Review AI | CSS animation, transition |
| Trang chính không xấu đi về Core Web Vitals (LCP, INP, CLS) so với trước | Web | Lighthouse CI so với ngưỡng; dữ liệu người dùng thật sau deploy | Chắc chắn khi có ngưỡng trong CI | CI; Sau deploy | Trang chính |

## Thiết lập

Ngân sách kích thước bundle với size-limit, trong `package.json`:

```json
{
  "size-limit": [
    { "path": "dist/assets/*.js", "limit": "200 kB" }
  ],
  "scripts": { "size": "size-limit" }
}
```

## Bẫy

- Thêm `loading="lazy"` cho mọi ảnh, kể cả ảnh đầu trang → LCP chậm hơn.
- Đo Lighthouse trên máy dev mạnh, mạng nhanh → số đẹp hơn người dùng thật trên điện thoại.
- Import một hàm từ thư viện lớn theo cách kéo cả thư viện (ví dụ `import _ from 'lodash'`) → bundle tăng mà không ai thấy nếu không có ngân sách.

## Công cụ

- Lighthouse, Lighthouse CI (`@lhci/cli`), PageSpeed Insights (có dữ liệu người dùng thật từ CrUX).
- size-limit; rollup-plugin-visualizer / webpack-bundle-analyzer.
- Tab Performance của DevTools; thư viện `web-vitals` để đo ở người dùng thật.

## Nguồn

- [web.dev — Core Web Vitals](https://web.dev/articles/vitals)
- [web.dev — Optimize Largest Contentful Paint](https://web.dev/articles/optimize-lcp)
- [web.dev — Browser-level image lazy loading](https://web.dev/articles/browser-level-image-lazy-loading)
- [web.dev — Optimize long tasks](https://web.dev/articles/optimize-long-tasks)
- [size-limit](https://github.com/ai/size-limit)
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci)
