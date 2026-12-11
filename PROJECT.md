# PROJECT.md — Anthropic Valuation & AI Bubble Stress-Test Case Study

## 1. Core Thesis
**Anthropic (ANT)** has built the strongest pure-play AI demand engine on the public markets—outclassing **SpaceX’s xAI / Superintelligence (SI)** unit on revenue scale ($16.96B vs. $7.56B Q3 2026) and demand quality (79% consumption-based enterprise API)—but its **20.2x EV / Q3 annualized run-rate** ($1,610.0B reference market cap; **12.7x** at the $83.00 Form 424B4 IPO price) prices in hyperscaler-grade margins and sustained hypergrowth. Against vertically integrated incumbents like **Alphabet (Google Cloud)**, Anthropic faces severe equity compression if enterprise AI growth decelerates before it outgrows **$900.9B in aggregate compute commitments** ($451.6B pre-2030).

## 2. Two Separate Head-to-Head Duels

### Duel 1: Anthropic (ANT) vs. SpaceX — xAI / Superintelligence (SPCX)
* **Analytical Question:** Between the two 2026 AI mega-IPOs, who built the higher-quality pure-play AI revenue engine—and how durable is SpaceX's early AI operating profit?
* **Key Findings:**
  * Pure AI scale: **$16.96B** Q3 2026 for ANT (+1,126.9% YoY) vs. **$7.56B** Q3 for SpaceX SI (+829.9% YoY).
  * Capital intensity: ANT spent **$18.81B** (56.6% of 9M'26 revenue) on rented compute OpEx vs. SpaceX SI's **$40.00B** (365.6% of 9M'26 revenue) in on-balance-sheet capex.
  * 9M 2026 revenue-weighted operating margin: **-3.8%** (ANT) vs. **-30.1%** (SPCX SI).

### Duel 2: Anthropic (ANT) vs. Alphabet — Google Cloud (GOOGL)
* **Analytical Question:** Can a standalone AI lab match a vertically integrated hyperscaler's unit economics—and what happens to Anthropic's equity in an AI downturn?
* **Key Findings:**
  * Apples-to-apples unit economics: **-3.3% Q3 / -3.8% 9M** operating margin for ANT (ex-$94.32B non-cash SAFE fair-value noise) vs. **+36.2% Q3 / +35.1% 9M** for Google Cloud.
  * Structural advantage: Alphabet's custom TPU silicon and owned data centers vs. ANT's rented cloud infrastructure.
  * Balance-sheet durability: Alphabet's **$157.0B** TTM operating income and **+$140.0B** net cash shield vs. ANT's **$236.65B** pro-forma net cash (post-$130.50B convertible-note equity conversion) and **$451.60B** pre-2030 compute commitments.

## 3. Primary Data Sources (SEC EDGAR Only)
1. **Anthropic, PBC (Form 424B4, Nov 19, 2026):** Income Statement, MD&A revenue disaggregation, non-cash SAFE/convertible revaluation adjustments, Pro-Forma capitalization, and *Commitments & Contingencies* compute schedules.
2. **SpaceX (Form 424B4 & Q2/Q3 2026 Form 10-Q):** Superintelligence (SI) segment disclosures, 9M capex vs. operating cash flow, and lease-cancellation footnotes.
3. **Alphabet Inc. (FY25 Form 10-K & Q2/Q3 2026 Form 10-Q):** Google Cloud segment revenue and operating income, FY26 capex run-rate, and consolidated cash flow cushion.

## 4. Implemented Workbook & Pipeline Architecture
Data ingestion and normalization run via **Python / DuckDB** (`notebooks/01`–`03`), feeding a deterministic **4-tab Excel model** (`notebooks/04_excel_model_builder.ipynb` → `model/anthropic_valuation_stress_test.xlsx`) and a **5-page PDF thesis** (`notebooks/05_institutional_memo_pdf.ipynb` → `report/anthropic_valuation_stress_test_memo.pdf`):

| Tab | Purpose | Primary Output |
| :--- | :--- | :--- |
| **1_Control_Inputs** | Single source of truth for 7-quarter actuals, Pro-Forma Debt/Share Bridge, $451.6B Pre-2030 Compute Bridge, DCF parameters, and decaying Bull/Base/Bear paths | Audited hardcoded inputs & explicit analyst assumptions; zero downstream hardcodes |
| **2_Duel_1_ANT_vs_SPCX** | ANT vs. SpaceX (SI) revenue ramp, capital intensity, and revenue-weighted 9M'26 margins | 84 live formulas comparing pure-play AI velocity vs. capex intensity |
| **3_Duel_2_Stress_Test** | ANT vs. Google Cloud margin bridge + 2027–2030 P&L & Cash Burn Stress Test (Floor + Analyst-Est. Uncommenced Leases) | 126 live formulas testing solvency across decaying growth scenarios |
| **4_Valuation_Scorecard** | Consistent EV/Run-Rate multiples, live WACC-based 2027–2030 DCF ($53.95/sh Base), EV/NTM sensitivity matrix, and 4 non-tautological SEC tie-outs | 60 live formulas + 4/4 `PASS` SEC filing audit checks |

## 5. Deliverables (Completed & Verified)
* [x] Reproducible SEC filing extraction dataset & DuckDB databases (`data/raw/*.csv`, `data/processed/*.csv`, `data/processed/*.db`)
* [x] Deterministic, LibreOffice-cached 4-tab Excel financial model (`model/anthropic_valuation_stress_test.xlsx`)
* [x] 5-page Institutional Equity Research & Valuation Stress-Test Thesis (`report/anthropic_valuation_stress_test_memo.pdf`)
* [x] Automated reconciliation & Excel cached-value `pytest` suite (`tests/test_reconciliation.py`)
