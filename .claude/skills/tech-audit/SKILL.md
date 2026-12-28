---
name: tech-audit
description: "Audit kỹ thuật website theo 328 lỗi SEO/GEO (đủ bộ 324 lỗi của Screaming Frog + 4 lỗi cho AI Search): tự crawl site, kiểm từng trang, mở trình duyệt thật để soát JavaScript và accessibility, chấm điểm, xếp ưu tiên. Ra file bằng chứng + dòng cho tab Technical Baseline và Sheet Website Audit. Dùng khi cần audit website, tìm lỗi kỹ thuật, làm P04d/P05, hoặc đọc file export của Screaming Frog. Dùng /tech-audit <domain>."
---

# tech-audit  (P04d — Technical Baseline · P05 — Technical SEO)

Script tìm lỗi và đếm; Claude đọc bằng chứng, loại báo nhầm, gộp thành việc cần làm. **Không tự nhẩm hay
đoán con số:** mọi số lấy từ `audit.json`, export Screaming Frog hoặc connector (CLAUDE.md §2).

## Input
`/tech-audit [domain] [--max N]`. Không có domain thì lấy `project.domain` trong `project/config.yaml`.
- Khách là **một khách sạn trong site của chuỗi** → đưa URL trang riêng (`chain.com/hotels/hotel-x`), script
  đọc mọi trang của khách sạn đó dù nằm ở mục nào (`/rooms/hotel-x`, `/vi/hotels/hotel-x`…). Đưa domain gốc
  thì số liệu là của cả chuỗi.
- Có export Screaming Frog (*Bulk Export › Issues › Issues Overview*) thì xin luôn: bản đó đọc đủ site hơn.

## Bước 1 — Chạy audit
```bash
npm i --no-save axe-core          # một lần mỗi phiên; để soát đủ accessibility
node scripts/site_audit.mjs https://<domain> --max 300 --browser 12 --out audits/technical/<YYYY-MM-DD>
```
- Kết quả: `audit.json` (đủ bằng chứng), `issues.csv` (cột giống Screaming Frog), `report.md` (để đọc; lỗi P1, P2
  có sẵn lý do, các bước sửa và từng ảnh/link bị lỗi).
- Có `PAGESPEED_API_KEY` (key Google miễn phí) trong môi trường thì đo thêm tốc độ. Không có thì bỏ qua,
  **không** điền số tốc độ.
- Script tôn trọng `robots.txt` và tự chậm lại khi site quá tải. **Site chặn bot thì dừng**, không tìm cách
  vượt: nhờ khách mở cho user agent `HOPSiteAudit`, hoặc dùng export Screaming Frog.
- Chạy trên claude.ai/code mà báo "didn't answer": thêm domain khách vào Network access của environment,
  hoặc chạy trên máy cá nhân.

## Bước 2 — Lấp phần script không thấy
`report.md › Not checked` ghi rõ lỗi nào chưa kiểm và vì sao. Lấp bằng nguồn ở
`core/checklists/technical-audit.md` (Search Console, Analytics, kiểm tay). Không có nguồn thì ghi
"Audit needed", không ghi "Pass".

## Bước 3 — Soát lại trước khi tin
1. Mở 2–3 URL mẫu của **từng lỗi P1**. Đúng thì giữ, sai thì bỏ và ghi lý do.
2. Lỗi loại `warning` có thể là chủ ý (noindex trang cảm ơn, canonical về trang gốc): hỏi hoặc ghi
   "cần xác nhận", đừng gọi là lỗi.
3. Có export Screaming Frog: khớp theo tên `Nhóm: Tên lỗi`. Số của Screaming Frog **thắng** khi hai bên
   lệch, vì nó đọc cả site.
4. `complete: false` nghĩa là chưa đọc hết site: ghi "x / y trang đã đọc", không ghi "toàn site".

Site lớn hoặc có source trong `website/` → giao subagent `tech-auditor` đọc `audit.json` + source, trả về
danh sách đã phân layer.

## Bước 4 — Biến lỗi thành việc
Khách không đọc 100 dòng lỗi. Gộp lỗi cùng nguyên nhân thành **một việc** (ví dụ title trùng + title thiếu +
title quá dài = "Viết lại title cho 24 trang"). Mỗi việc: bằng chứng có số + URL mẫu, vì sao quan trọng, các bước sửa, ưu tiên. Nội dung đầy đủ của từng lỗi
(vì sao, khi nào tính là lỗi, ví dụ, các bước, tài liệu) ở `core/checklists/technical-issues.md`: tìm theo id,
ví dụ `### canonicals/canonicalised`, đừng đọc cả file.

| Script | Technical Baseline | Khi nào làm |
| --- | --- | --- |
| P1 | High | Tháng 1, chặn index hoặc làm hỏng trang |
| P2 | Medium | Tháng 1–2 |
| P3 | Low | Làm kèm khi sửa template |

Trang ra tiền (booking, dịch vụ, liên hệ) bị lỗi thì nâng một bậc và ghi lý do. Nhóm lỗi thuộc layer nào: xem
bảng trong `core/checklists/technical-audit.md`.

## Output
1. `audits/technical/<YYYY-MM-DD>/`: 3 file của script + `fix-list.md` (việc đã gộp, theo thứ tự làm).
2. Tab **Technical Baseline** (đúng cột ở `core/sheet-schemas/plan.md`):
   `Layer | Item | Status | Finding (evidence) | Action | Priority`.
   Status: `Pass` khi mọi lỗi của mục nằm trong `passed`; `Partial` khi còn lỗi; `Audit needed` khi chưa kiểm.
3. **Sheet Website Audit** (P05): mỗi tab một nhóm lỗi, lấy URL từ `findings[].hits` trong `audit.json`
   (tối đa 100 URL mỗi lỗi; `count` là tổng thật).
4. Ghi một dòng vào `project/decisions.md`: ngày, số trang đã đọc, điểm, 3 việc đầu tiên.

Điểm 0–100 là thang riêng của script để so các lần chạy với nhau. **Không** gọi là điểm của Google hay
Screaming Frog.

## Duyệt & nối tiếp
PIC → **SEN** duyệt fix list → AM/PM gửi khách. Claude không sửa production, không gửi khách.
Tiếp theo: `/quick-win` (việc kỹ thuật trên trang doanh thu) · `/task-plan` (giao việc). Chạy lại sau khi sửa
và so `findings` hai lần để xác nhận đã hết lỗi.
