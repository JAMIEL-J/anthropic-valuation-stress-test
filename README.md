# Anthropic (ANT) Valuation & AI Bubble Stress-Test Case Study

An institutional equity valuation and financial stress-test analyzing **Anthropic's post-IPO valuation** ($1,610.0B reference market cap / $1,097.2B at $83.00 Form 424B4 IPO) through two targeted head-to-head matchups: **Anthropic vs. SpaceX (xAI / Superintelligence)** and **Anthropic vs. Alphabet (Google Cloud)**.

---

## Executive Findings
* **Pure-Play AI Velocity (Duel 1):** Anthropic leads pure-play AI monetization with **$16.96B Q3 2026 revenue** (+1,126.9% YoY, 79% consumption-based) and **$35.28B LTM revenue** vs. SpaceX Superintelligence's **$7.56B Q3 revenue** (+829.9% YoY, $11.86B LTM), while spending **56.6%** of 9M 2026 revenue on compute OpEx ($18.81B) vs. SpaceX SI's **365.6%** on-balance-sheet capex ($40.00B).
* **Unit Economics & SAFE Normalization (Duel 2):** Stripping **$94.32B** in 9M 2026 non-cash SAFE/convertible fair-value losses reveals Anthropic operating at **-3.3% Q3 operating margin** and **-3.8% revenue-weighted 9M operating margin**—still **39.5 percentage points** behind Google Cloud's **+36.2% Q3 operating margin** (+35.1% 9M) backed by custom TPUs and Alphabet's **$157.0B** TTM operating income and **+$140.0B** net cash shield.
* **Pro-Forma Capitalization & Compute Overhang ($451.6B Pre-2030):** Post-IPO net cash stands at **$236.65B** ($131.85B pre-IPO cash & ST investments + $104.80B net IPO proceeds, with $130.50B Sep 30 convertible notes 100% converted to equity and $0.00B residual debt). While cash covers the **$42.75B** non-cancelable floor (Q4'26–2030), adding **$408.85B** in analyst-estimated uncommenced lease phasing pushes pre-2030 commitments to **145.5% of 2030 revenue** under a decaying Bear slowdown (`20%/12%/8%/5%`).
* **DCF Valuation Verdict:** At **$121.79/sh** (**20.2x EV / Q3 Annualized Run-Rate**) vs. **$83.00 IPO** (**12.7x**), a live 2027–2030 DCF (10.0% WACC, 3.5% terminal growth, 28.0% terminal operating margin) implies **$53.95/sh** ($476.6B EV + $236.6B net cash)—while a **Reverse DCF** shows that justifying **$121.79/sh** at 28.0% terminal margin requires **$575.4B in 2030E revenue** (**70.7% 4-year CAGR**).

---

## Key Visuals

### Duel 1: Pure-Play AI Revenue vs. Capital Intensity
![Duel 1 Revenue vs Capital](report/charts/duel1_revenue_vs_capital.png)

### Duel 2: Operating Margin Trajectory & SAFE Fair-Value Bridge
![Duel 2 Margin Bridge](report/charts/duel2_margin_bridge.png)

### 2027–2030 Compute Overhang Stress Test (Decaying Growth)
![Compute Overhang Stress Test](report/charts/compute_overhang_stress_test.png)

---

## Deliverables & Repository Structure
* **[Financial Model (Excel)](model/anthropic_valuation_stress_test.xlsx)** — 4-tab, 299-formula relational workbook (`1_Control_Inputs`, `2_Duel_1_ANT_vs_SPCX`, `3_Duel_2_Stress_Test`, `4_Valuation_Scorecard`) with LibreOffice-cached values (`0` uncached `None`s, `0` errors), Pro-Forma Debt/Share Bridge, WACC-based 2027–2030 Forward & Reverse DCF, EV/NTM sensitivity, 4-Pillar Executive Scorecard, and 4/4 non-tautological SEC tie-out checks.
* **[Institutional Research Thesis (PDF)](report/anthropic_valuation_stress_test_memo.pdf)** — 5-page equity research memo with primary SEC EDGAR audit trail.
* **Notebooks (`notebooks/`):**
  * `01_sec_edgar_ingestion.ipynb` — SEC EDGAR HTML/XBRL ingestion for ANT, SPCX, and GOOGL.
  * `02_sec_footnote_extraction.ipynb` — Footnote parsing & DuckDB database construction (`data/processed/{ant,xai,google}.db`).
  * `03_duel_analysis_and_stress_test.ipynb` — Duel 1 & 2 metrics, decaying stress test, DCF sensitivity, and chart generation.
  * `04_excel_model_builder.ipynb` — Programmatic Excel model construction + LibreOffice recalculation.
  * `05_institutional_memo_pdf.ipynb` — ReportLab PDF thesis builder & page-render verification.
* **Data (`data/`):** Audited SEC footnote extracts (`data/raw/*.csv`), 7-quarter master panel (`data/processed/duel_master_quarterly.csv`), stress-test outputs (`data/processed/ant_compute_stress_test.csv`), and DuckDB databases (`data/processed/*.db`).

---

## Verification & Testing
Run the automated SEC reconciliation and Excel cached-value audit suite:
```bash
pytest -v
```
`tests/test_reconciliation.py` verifies:
1. Quarterly-to-9M and LTM revenue/operating-income sums (`duel_master_quarterly.csv`).
2. SAFE/convertible fair-value adjustment reconciliation against GAAP Net Income.
3. Exact **$451.600B** pre-2030 compute commitment tie-out (`$42.751B` non-cancelable floor + `$408.849B` analyst-estimated uncommenced phasing).
4. Zero `None` cached formula cells and zero `#REF!`/`#DIV/0!`/`#VALUE!`/`#NAME?` errors in `model/anthropic_valuation_stress_test.xlsx`.
5. Revenue-weighted 9M 2026 operating margins (`-3.79%` ANT, `-30.12%` SPCX SI) and 4/4 `PASS` SEC tie-out checks.

---

## Author
**Jamiel J** — [Portfolio](https://jamiel-j.me) · [GitHub](https://github.com/JAMIEL-J) · [LinkedIn](https://www.linkedin.com/in/jamiel-j-856ab9329)
