# Xone Stakeholder Pitch Deck — «یک نسخه از حقیقت»

A stakeholder-facing version of the Xone pitch deck, built for the main construction/investment
company's board and partners. Practical, outcome-first, and illustrated with the real redesigned
product UI (Baran Warm) and real Baran Kish project data — not hand-drawn mockups.

The technical deck at `../Xone-Construction-Pitch-Deck/` is untouched.

## Open / present

- Double-click `index.html` (same file as `xone-stakeholder-pitch-deck.html`), or serve the folder.
- Keyboard: `→` next · `←` previous · `Space` / `PageDown` next · `Home` / `R` first · `End` last.
  Half-slide click also navigates (it is the original OD Deck Protocol v1 framework).
- Print / PDF: browser Print → Save as PDF produces 16 pages, 1920×1080, one slide per page
  (enable "Background graphics" so the dark slides keep their colour).
- Self-contained: one HTML file + ten WebP screenshots in `assets/ui/` (≈1.2 MB total).
  Fonts (Markazi Text, Vazirmatn, Material Symbols) load from Google Fonts; system fallbacks apply offline.

## Slide map (۱۶ اسلاید)

| # | Slide | Section |
|---|---|---|
| 01 | یک نسخه از حقیقت (cover) | Promise |
| 02 | هزینه پنهان امروز | Why — six recurring pains as business risk |
| 03 | منبع واحد حقیقت | The shift: one shared truth for every role & partner |
| 04 | فلسفه ما: فایل اصلی دست‌نخورده می‌ماند | Original files → specialist readers per file type → live, clickable numbers |
| 05 | کنترل، شفافیت و هماهنگی در یک سامانه | Five capabilities: single source, docs & change control, official/design letters, role dashboards, partner harmony |
| 06 | هر نقش، داشبورد خودش | Role-based workspaces (Design Manager, Construction Manager, Executive, roadmap roles) |
| 07 | کل سبد پروژه‌های هلدینگ در یک نگاه | Executive portfolio view (real Portfolio screenshot) |
| 08 | «امروز چه چیزی منتظر من است؟» | Design Manager dashboard (real screenshot) |
| 09 | «واقعیت» در برابر «برنامه مصوب» | Construction Manager dashboard + real approved MPP Gantt |
| 10 | هر سند، هر نسخه، هر تغییر | Document control, audit trail, preview of the original file |
| 11 | نامه‌های رسمی و مکاتبات طراحی در یک رشته | Correspondence & signed minutes with real Baran Kish letters and scanned minute preview |
| 12 | مشاوران و پیمانکاران، یک واقعیت مشترک | BIM coordination with the 4 real approved clashes |
| 13 | چه کسی تصمیم بگیرد، تا چه زمانی، پرداخت بر چه مبنایی | Approvals, SLA, financial assurance |
| 14 | شاخص‌های درست را با هم نهایی می‌کنیم | R&D phase for KPI co-design (5 steps, outputs, how the team can take part) |
| 15 | از یک پروژه پرچم‌دار تا کل سبد | Roadmap proposal: R&D → Baran Kish pilot → portfolio rollout → continuous improvement |
| 16 | جمع‌بندی و پرسش و پاسخ | Closing: «یک منبع واحد حقیقت» recap (وضوح، کنترل، همراهی، آرامش خاطر) + thank-you and open invitation to Q&A / live demo — deliberately no decision ask |

## Tone of the closing

The deck deliberately does **not** end by pushing the audience to approve or decide in the room.
Slide 15 frames the roadmap as a proposal («گام پیشنهادی», «پیشنهاد ما») and slide 14 asks for
participation («همراهی شما در این فاز»), while slide 16 closes with the shared-truth summary,
thanks the audience and leaves the door open for questions, a live product walkthrough or a
further conversation whenever they are ready.

## Design system

- **Palette — Baran Warm** (same as the redesigned product): forest teal `#0F5A4F` / `#0A4239` / `#07332D`,
  ivory `#F1EDE4`, paper `#FCFAF5`, bronze `#8A6533` / `#F1E5D1`, danger `#A63D33`, success `#2F6445`.
  Dark slides use a deep-forest gradient instead of navy.
- **Typography:** Markazi Text for display headings, numerals, KPI figures and card titles;
  Vazirmatn for body copy, labels and chips.
- **Layout:** 1920×1080 canvas, RTL, 54/104/34 px safe area, consistent `.kicker` + `.h1` + `.lead`
  header, `.take` takeaway strip, `.ft` footer with page number (۰۱ / ۱۶).
- **Components:** `.browser` screenshot frame (faux browser bar + URL), `.fchip` floating callouts,
  `.notes` 2×2 annotation cards, `.take` takeaways, `.body` vertical centring.

## Assets (`assets/ui/`)

Captured at 1440×900 @2x in Baran Warm from the standalone UI lab (`~/Xone-V0.6-ui-lab`, localhost:3002,
which runs the real Baran Kish project) with the lab pill, presentation bar and toasts hidden, then
resized to ≤2000 px and encoded to WebP:

- `role-selection.webp` — role picker (slide 06)
- `portfolio.webp` — portfolio page (slide 07)
- `kish-card.webp` — Baran Kish flagship project card (cover)
- `design-dashboard.webp` — Design Manager dashboard (cover, slide 08)
- `construction-dashboard.webp` — Construction Manager dashboard top (slide 09)
- `construction-gantt.webp` — full-width Gantt panel from the real approved MPP (slide 09)
- `cde-pmo.webp` — CDE repository, PMO branch with the 15 real documents (slide 10)
- `cde-minute-modal.webp` — dossier + scanned original of signed minutes 07422 (slide 11)
- `bim-clash.webp` — 3D clash explorer showing approved clash CL-002 (slide 12)
- `approvals-body.webp` — approvals KPI row, tabs and table, cropped without the page hero (slide 13)

## Data shown (real Baran Kish data vs. product demo figures)

Real: Baran Kish schedule 566 days / 49 tasks / Rev 0.1, approved MPP progress 30 % overall,
38 % Phase 1 (421 days, weight 73.88 %), 6 % Phase 2 (145 days, weight 26.12 %), 2 of 9 milestones
complete; 15 real PMO documents (9 correspondence files incl. 7 letters + 3 signed minutes
07422 / 07426 / 07442 + schedule PDF & MPP + milestones PDF); 4 approved clashes CL-002, CL-003,
CL-004, CL-014 on the lobby corridor ceiling; real letter subjects/dates/authors from `kishDocuments.ts`.

Other figures visible on screenshots (portfolio card stats, financial KPIs, clash counts on the BIM
page, approvals demo rows) are the current UI lab's prototype/demo content, kept as captured in the
product UI with no extra labels.

## Editing

- Both `index.html` and `xone-stakeholder-pitch-deck.html` are identical copies of the entry file.
- Slide markup lives in `<section class="slide" data-screen-label="…">` blocks inside
  `<div class="deck-stage" id="deck-stage">`.
- Deck styles are the second `<style>` block (marked `XONE Stakeholder Deck — Baran Warm`).
- The first `<style>` block and the `<script>` are the OD Deck Protocol v1 framework
  (scale-to-fit stage, keyboard/click navigation, `od:deck-ready` / `od:slide-state` messages,
  print-to-PDF); the framework's print rules were complemented in the deck styles so every slide
  prints, not only the active one.
- Headings are hierarchical per slide: `h1` (slide title) → `h2` (cards) → `h3` (box titles).
  All 16 slides pass axe-core (WCAG 2 A/AA + best-practice) with 0 violations.
