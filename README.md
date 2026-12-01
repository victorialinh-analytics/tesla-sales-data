# tesla-sales-data
tesla sales
# How Have Tesla’s Vehicle Deliveries Changed Since 2015?

## The question
Did Tesla maintain its rapid 2015–2023 delivery expansion through 2025 and 2026, or has annual delivery volume plateaued? Auto analysts, investors, and supply-chain planners track quarterly deliveries to separate seasonal Q1 dips from structural shifts in EV demand.

## The data
- Source: [Tesla Investor Relations – Quarterly Updates](https://ir.tesla.com/#quarterly-disclosure) (cross-checked against the [Tesla Q3 2026 Update Deck](https://assets-ir.tesla.com/tesla-contents/IR/TSLA-Q3-2026-Update.pdf), [DataHub Tesla Deliveries](https://datahub.io/core/tesla-deliveries), and [StatRec](https://statrec.com/sr/entities/uscotsla/production-delivery))
- License or terms: Public investor-relations disclosures and compiled SEC filing data (check latest IR filings before reuse or publication)
- Size: 47 quarterly rows and 7 columns covering 2015 Q1 through 2026 Q3 (2026 includes Q1–Q3 only)
<img width="1229" height="611" alt="image" src="https://github.com/user-attachments/assets/d0d3f665-8792-4603-8ee9-9322e439594e" />

https://spuonline-my.sharepoint.com/:x:/g/personal/nguyenv28_spu_edu/cQpcS-dWypRiQaK5ikfZU0UKEgUCFX3ssWcWvA4K7zLkLufioA

## Tools
Excel (summary tables using `SUMIF`, `COUNTIF`, `AVERAGEIF`, and `MAX`, quarter-over-quarter formulas, and column/line charts)

## What I did
1. Compiled quarterly vehicle deliveries from 2015 Q1 through 2026 Q3 and classified each quarter into three growth phases (`Early Ramp`, `Hyper-Growth Peak`, and `Plateau & Rebound`).
2. Built summary tables on a separate tab to calculate annual totals, average quarterly deliveries, and year-over-year percentage growth while flagging `2026` as incomplete (`Q1–Q3`).
3. Checked whether the 2024–2025 slowdown continued in 2026 by comparing Q1–Q3 2026 deliveries directly against Q1–Q3 2025.

## What I found
- Annual deliveries scaled from **50,652 in 2015** to a full-year peak of **1,808,581 in 2023**, before dipping **1.1% in 2024 (1,789,226)** and **8.6% in 2025 (1,636,129)**.
- Despite the 2025 full-year dip, Tesla recorded an all-time quarterly high of **497,099 deliveries in Q3 2025**, and **Q1–Q3 2026 deliveries reached 1,324,681 vehicles**—up **8.8% (+106,779 vehicles)** compared to Q1–Q3 2025 (**1,217,902**).

![Tesla Global Vehicle Deliveries by Quarter (2015 Q1 – 2026 Q3)](chart.png)

## Limits and next steps
Annual totals sum the quarterly observations in this workbook, and `2026` is incomplete (`Q1–Q3 only`), so full-year 2026 cannot be compared directly to completed full years until Q4 2026 is reported. In addition, total vehicle deliveries combine Model 3/Y with higher-priced models and do not reflect revenue, profit margins, or regional demand mix. With more time, I would break out deliveries by model line and region and verify against Tesla’s latest SEC 10-K/10-Q filings before publication.

## Files in this repository
- `tesla_sales_analysis.xlsx`: the workbook (`Summary_Analysis`, `Quarterly_Data`, and `Sources_and_Notes` tabs)
- `chart.png`: the main chart
