<div align="center">

# Movago

**Move smarter. Go safer.**
AI freight-invoice checking for logistics accounts payable.

![Status](https://img.shields.io/badge/status-prototype%20%C2%B7%20simulated%20data-orange.svg)
![React](https://img.shields.io/badge/web-React%20%2B%20Vite-61DAFB.svg)
![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-lightgrey.svg)

[Live demo](https://movago-odylytics.vercel.app) · [Demo README](web/README.md) · [Project brief](colio_ai_project_brief.md) · [Team](ODYLYTICS_TEAM.md)

</div>

Movago helps the accounts-payable team of a sea-freight forwarder check every charge before it is paid. It matches the **payment-request invoice**, the **shipment file** and the **approved rate card**, recalculates the lines it has evidence for, and shows each discrepancy with its sources so a person can verify it. It never approves a payment: that stays in the company's own process.

Each line ends in one of three results: **Matches within the checked scope**, **Discrepancy**, or **Missing basis**.

## Web demo

A runnable MVP in [`web/`](web/) (React, TypeScript, Vite, no backend). Try the main case `INV-095`: a document fee of 1,300,000 VND against an approved 500,000 VND, a **+800,000 VND** difference before tax, with both sources one click away.

```bash
cd web && npm install && npm run dev    # http://localhost:5173
npm test                                # 14 tests
```

Pages: landing, business case with cited figures, interactive demo, rate-card builder, and a guided story (about 98 s). All data is **simulated**; the demo says which parts are live (matching, recalculation, resubmission check, CSV export) and which are scripted (AI reading). Details: [`web/README.md`](web/README.md).

## Repository map

| Need | Read |
|---|---|
| The idea in one page | [`tong_quan/`](tong_quan/Movago_Tom_tat_y_tuong.docx) |
| Customer, MVP scope, pilot plan, business model | [`colio_ai_project_brief.md`](colio_ai_project_brief.md) |
| Problem research, competition, market | [`nghien_cuu_tung_slide/`](nghien_cuu_tung_slide/) |
| Pitch deck, 10-minute script, judge Q&A | [`AI4Biz_Odylytics_2026_Slide.pdf`](AI4Biz_Odylytics_2026_Slide.pdf) · [`kich_ban_thuyet_trinh_10_phut_EN.md`](kich_ban_thuyet_trinh_10_phut_EN.md) |
| Surveys, interviews, web-app evaluation | [`so_lieu_minh_chung/`](so_lieu_minh_chung/) |
| Competition submissions | [`rmit_hack_a_venture_2026/`](rmit_hack_a_venture_2026/README.md) |
| Name, slogan, design rules | [`DEMO_DESIGN_RULES.md`](DEMO_DESIGN_RULES.md) · [`DESIGN.md`](DESIGN.md) |

Most documents are written in Vietnamese; the pitch script and the demo are in English.

## Status and honesty

Interviews and a pilot with real invoices are still ahead. Figures in the demo are simulated or come from cited public sources; effect, error rate and willingness to pay are to be measured in the pilot.

## Licence

Copyright © 2026 Odylytics. All rights reserved: no open-source licence is granted yet. Photos are credited in [`web/public/img/CREDITS.md`](web/public/img/CREDITS.md); avatars are Notionists by Zoish (CC0).

<div align="center">

Powered by **Odylytics**

</div>
