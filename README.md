<div align="center">

<a href="https://movago.odylytics.com"><img src="docs/images/banner.png" alt="Movago. Move smarter. Go safer. AI freight-invoice checking before you pay" width="100%"></a>

![Status](https://img.shields.io/badge/status-prototype%20%C2%B7%20simulated%20data-orange.svg)
![React](https://img.shields.io/badge/web-React%20%2B%20Vite-61DAFB.svg)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-green.svg)](LICENSE)

[Live demo](https://movago.odylytics.com) · [Demo README](web/README.md) · [Project brief](colio_ai_project_brief.md) · [Team](ODYLYTICS_TEAM.md)

</div>

**Movago** helps the accounts-payable team of a sea-freight forwarder check every charge before it is paid. It compares each invoice line with the shipment file and the approved rate card, and shows every discrepancy with its sources.

## How it works

<p align="center"><img src="docs/images/how-it-works.png" alt="The invoice, the shipment file and the approved rate card go into Movago. Each line comes out as Matched, Discrepancy or Missing basis, then a person verifies and decides" width="850"></p>

## Try it

Open the [live demo](https://movago.odylytics.com/#/demo) and run invoice `INV-095`: the document fee is 1,300,000 VND, but the approved rate is 500,000 VND.

| 1. Every line gets a result | 2. Every result shows its sources |
|:---:|:---:|
| <img src="docs/images/demo-result.png" alt="Line-by-line result: ocean freight matched, document fee 800,000 VND over the approved rate" width="420"> | <img src="docs/images/demo-evidence.png" alt="Evidence for the document fee: invoice page 1 beside line 12 of rate card RATE-V3, with the calculation" width="420"> |

Or run it on your machine:

```bash
cd web && npm install && npm run dev    # http://localhost:5173
npm test                                # 14 tests
```

## What is real today

| Live in the demo | Scripted | Not done yet |
|---|---|---|
| Matching, recalculation, resubmission check, CSV export | AI reading of the documents | Interviews and a pilot with real invoices |

All demo data is **simulated**. Effect, error rate and willingness to pay will be measured in the pilot.

## Repository map

| Need | Read |
|---|---|
| The idea in one page | [`tong_quan/`](tong_quan/Movago_Tom_tat_y_tuong.docx) |
| Customer, MVP scope, pilot plan, business model | [`colio_ai_project_brief.md`](colio_ai_project_brief.md) |
| Problem research, competition, market | [`nghien_cuu_tung_slide/`](nghien_cuu_tung_slide/) |
| Pitch deck and 10-minute script | [`AI4Biz_Odylytics_2026_Slide.pdf`](AI4Biz_Odylytics_2026_Slide.pdf) · [`kich_ban_thuyet_trinh_10_phut_EN.md`](kich_ban_thuyet_trinh_10_phut_EN.md) |
| Surveys, interviews, web-app evaluation | [`so_lieu_minh_chung/`](so_lieu_minh_chung/) |
| Competition submissions | [`rmit_hack_a_venture_2026/`](rmit_hack_a_venture_2026/README.md) |
| Name, slogan, design rules | [`DEMO_DESIGN_RULES.md`](DEMO_DESIGN_RULES.md) · [`DESIGN.md`](DESIGN.md) |

Most documents are in Vietnamese; the pitch script is in English.

## Licence

[MIT](LICENSE), © 2026 Odylytics. Photos are credited in [`web/public/img/CREDITS.md`](web/public/img/CREDITS.md); avatars are Notionists by Zoish (CC0).

<div align="center">

Powered by **Odylytics**

</div>
