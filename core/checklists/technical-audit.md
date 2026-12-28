# Checklist — Audit kỹ thuật (P04d, P05)

Dùng với `/tech-audit`. Toàn bộ 328 lỗi, cách phát hiện và cách sửa ở `technical-issues.md`; tên, loại và mức ưu
tiên theo [thư viện lỗi của Screaming Frog](https://www.screamingfrog.co.uk/seo-spider/issues/) nên khớp với file
export. Muốn đọc sâu một lỗi: ghép id của nó vào sau địa chỉ trên.

## Nhóm lỗi → layer của tab Technical Baseline

| Layer | Nhóm lỗi | Mục (Item) gợi ý |
| --- | --- | --- |
| ACCESS | Response Codes · Security · Directives · Canonicals · Sitemaps · AI Search · PageSpeed · Mobile | Trang lỗi & redirect · HTTPS · Indexability · Canonical · XML sitemap · robots.txt & AI crawler · Core Web Vitals · Mobile |
| LEGIBILITY | Page Titles · Meta Description · H1 · H2 · Content · Images · JavaScript · Validation · Structured Data · AMP · Accessibility | Title & meta · Heading · Nội dung trùng/mỏng · Ảnh & alt · Server-render · HTML hợp lệ · Schema |
| ENTITY | Structured Data (loại Organization, LocalBusiness, Hotel) · Social | Org schema & sameAs · NAP · Open Graph. Wikidata và Knowledge Graph kiểm tay |
| ARCHITECTURE | Links · URL · Pagination · Hreflang | Internal link · Độ sâu trang · Cấu trúc URL · Đa ngôn ngữ |
| TAG TRACKING | Analytics · Search Console | GA4, GTM, GSC, GBP. Event chuyển đổi: `gtm-tracking.md` |

## Ai tìm được lỗi nào

| Nguồn | Số lỗi | Cần gì |
| --- | --- | --- |
| Script, chỉ crawl | 173 + 39 lỗi accessibility thấy được trong HTML | Không cần key |
| Script, mở trình duyệt (`--browser`) | 20 | Playwright (có sẵn trên claude.ai/code) |
| Script + axe-core | 53 lỗi accessibility còn lại | `npm i --no-save axe-core` |
| Script + PageSpeed | 20 | `PAGESPEED_API_KEY`, miễn phí |
| Search Console | 10 | Connector SEO Data / Agency Analytics, hoặc export từ GSC |
| Google Analytics | 4 | Agency Analytics hoặc GA4 |
| Người hoặc công cụ khác | 9 | Bảng dưới |

## Kiểm tay 9 lỗi còn lại

| Lỗi | Cách kiểm |
| --- | --- |
| Spelling Errors, Grammar Errors | Claude đọc 5–10 trang ra tiền, trích nguyên câu sai |
| Semantically Similar, Low Relevance Content | So title, H1 và query GSC: hai trang cùng trả lời một ý định thì đánh dấu |
| Structured Data: Validation Errors, Validation Warnings | validator.schema.org |
| Structured Data: Rich Result Validation Warnings | Rich Results Test của Google |
| AMP: Contains Disallowed HTML, Other Validation Errors | validator.ampproject.org, chỉ khi site còn dùng AMP |

## Đọc kết quả cho đúng
- **Orphan, unlinked, inlinks only**: chỉ kết luận khi `complete: true`. Script tự bỏ qua khi chưa đọc hết site.
- **403 ở link ngoài** không phải link hỏng: nhiều site chặn bot. Script không tính các mã này.
- **Alt rỗng** (`alt=""`) đúng với ảnh trang trí. Chỉ là lỗi khi ảnh mang nội dung.
- **Nhiều H2** là bình thường. Chỉ xem khi dàn ý lộn xộn.
- **Title theo pixel** là ước tính theo font Arial, lệch vài pixel so với Google.
- **`noindex`, `canonicalised`, `blocked by robots.txt`** là cảnh báo: xác nhận chủ ý trước khi đề xuất gỡ.
- **llms.txt** chưa có trợ lý AI nào cam kết dùng. Xếp Low, đừng hứa hiệu quả.
- **robots.txt chặn GPTBot, ClaudeBot, CCBot** là chặn lấy dữ liệu huấn luyện, có thể là chủ ý. Script chỉ báo bot
  đọc trang để trả lời (OAI-SearchBot, Claude-SearchBot, PerplexityBot…).
