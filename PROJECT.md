# PROJECT.md — Anthropic Valuation & AI Bubble Stress-Test Case Study

## 1. Core Thesis
**Anthropic (ANT)** has built the strongest pure-play AI demand engine on the public markets—outclassing **SpaceX’s xAI / Superintelligence (SI)** unit on revenue scale and demand quality—but its **~44x trailing sales** (~20x run-rate) valuation prices in hyperscaler-grade margins that a compute-renting AI lab cannot easily achieve. Against vertically integrated incumbents like **Alphabet (Google Cloud)**, Anthropic faces severe downside equity compression if enterprise AI growth slows before it can outgrow its **$900B+ fixed compute commitments**.

## 2. Why Two Separate Head-to-Head Duels?
Rather than mashing three incompatible business models into a flat peer-comp table, this case study anchors on **Anthropic** and runs **two independent analytical duels** to build a single, defensible valuation verdict:

### Duel 1: Anthropic (ANT) vs. SpaceX — xAI / Superintelligence (SPCX)
* **Analytical Question:** Between the two 2026 AI mega-IPOs, who built the higher-quality pure-play AI revenue engine—and how durable is SpaceX's early AI operating profit?
* **Key Focus Areas:**
  * Pure AI revenue scale and YoY velocity ($17.0B Q3 for ANT vs. $7.6B Q3 for SpaceX SI).
  * Revenue quality: direct model/API enterprise demand (Claude) vs. neocloud GPU leasing (Colossus).
  * Capital structure & contagion: off-balance-sheet compute leases ($69.8B near-term for ANT) vs. on-balance-sheet capex ($48.1B 9M 2026 for SPCX), plus the early-2027 90-day lease cancellation windows.

### Duel 2: Anthropic (ANT) vs. Alphabet — Google Cloud (GOOGL)
* **Analytical Question:** Can a standalone AI lab ever match a vertically integrated hyperscaler's unit economics—and what happens to Anthropic's equity in an AI downturn?
* **Key Focus Areas:**
  * Apples-to-apples unit economics: **Anthropic vs. Google Cloud** (never consolidated Alphabet), highlighting the operating margin gap (-3% Q3 ANT vs. +35.6% Q2 Google Cloud).
  * Structural advantage: custom silicon (TPUs) and owned data centers vs. rented compute.
  * Balance-sheet durability: consolidated Alphabet's ~$157B TTM operating income and net cash shield vs. Anthropic's reliance on IPO proceeds and sustained hypergrowth.

## 3. Primary Data Sources (SEC EDGAR Only)
All historical actuals and contractual schedules must be traced directly to primary filings:
1. **Anthropic (Form S-1 / Final Prospectus, Nov 2026):** Income Statement, MD&A revenue disaggregation, non-cash convertible/SAFE revaluation adjustments, and *Commitments & Contingencies* compute schedules.
2. **SpaceX (Form S-1 & Q3 2026 Form 10-Q):** Superintelligence (SI) segment disclosures, 9M capex vs. operating cash flow, and customer concentration / lease-cancellation footnotes.
3. **Alphabet (Q2 & Q3 2026 Form 10-Q):** Google Cloud segment revenue and operating income, FY26 capex run-rate, consolidated cash flow cushion, and carrying value of the Anthropic equity stake.

## 4. Planned Workbook & Pipeline Architecture
Data ingestion and normalization can be automated via **Python / DuckDB**, feeding a deterministic **4-tab Excel model**:

| Tab | Purpose | Primary Output |
| :--- | :--- | :--- |
| **1. Control & Filing Inputs** | Single source of truth for quarterly actuals (Q1 2025–Q3 2026) and Bull/Base/Bear scenario toggles | Audited hardcoded inputs; zero hardcodes downstream |
| **2. Duel 1: Growth & Revenue Quality** | ANT vs. SpaceX (SI) revenue ramp, capital intensity, and counterparty lease exposure | Chart: Quarterly AI Revenue vs. Capital Committed |
| **3. Duel 2: Margin & Survival Stress Test** | ANT vs. Google Cloud margin bridge + ANT fixed compute overhang under 3 growth scenarios | Chart: Operating Margin Bridge & Bear-Case Compute % of Revenue |
| **4. Valuation & Final Scorecard** | Reverse DCF / EV-to-NTM Revenue sensitivity heatmap + unified 4-pillar verdict matrix | Implied Share Price Sensitivity Table & Executive Scorecard |

## 5. Analytical Guardrails
* **Normalize GAAP Net Income:** Strip out Anthropic's non-cash pre-IPO convertible note / SAFE revaluations; anchor profitability analysis on **Operating Margin** and **Free Cash Flow**.
* **Keep Segment Comparisons Clean:** Benchmark Anthropic's unit economics against **Google Cloud**, using consolidated Alphabet strictly for balance-sheet survival analysis.
* **Separate Fixed vs. Cancellable Compute:** Explicitly model Anthropic's non-cancelable commitment floor separately from its cancellable/conditional lease buffer (including early-2027 90-day cancellation clauses).

## 6. Target Deliverables
* [ ] Reproducible SEC filing extraction dataset (`data/`)
* [ ] Deterministic 4-tab Excel financial model (`model/`)
* [ ] 3–5 page Institutional Equity Research & Valuation Stress-Test Memo (`report/`)
