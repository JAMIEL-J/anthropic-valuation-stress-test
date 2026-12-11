# Anthropic (ANT) Valuation & AI Bubble Stress-Test Case Study

An institutional equity valuation and financial stress-test analyzing **Anthropic's (~$1.6T) post-IPO valuation** through two targeted head-to-head matchups: **Anthropic vs. SpaceX (xAI / Superintelligence)** and **Anthropic vs. Alphabet (Google Cloud)**.

---

## Executive Thesis
Anthropic has built the strongest pure-play AI demand engine on the public markets—outclassing SpaceX's AI unit on revenue scale and demand quality—but its **~44x trailing sales** (~20x annualized run-rate) valuation prices in hyperscaler-level margins that it cannot reach while renting compute. If enterprise AI growth decelerates, **fixed compute operating leverage** ($900B+ in contractual purchase commitments and leases) creates severe equity downside relative to vertically integrated incumbents like Alphabet.

---

## Analytical Structure (Two Separate Duels, One Verdict)

| Matchup | Core Question Tested | Key Metric Focus |
| :--- | :--- | :--- |
| **Duel 1: Anthropic vs. SpaceX (xAI / SI)** | Who built the higher-quality pure-play AI revenue engine among the 2026 mega-IPOs? | AI revenue scale ($17.0B vs. $7.6B Q3), direct model demand vs. neocloud GPU leasing, and 2027 90-day lease cancellation exposure |
| **Duel 2: Anthropic vs. Alphabet (Google Cloud)** | Can a standalone AI lab match a full-stack hyperscaler's unit economics and survive an AI downturn? | Operating margin gap (-3% ANT vs. +35.6% Google Cloud), custom silicon/infra ownership, and balance-sheet durability |

---

## Repository Blueprint
* `PROJECT.md` — Full project specification, SEC EDGAR data sources, 4-tab financial model architecture, and analytical guardrails.
* `data/` *(planned)* — Audited SEC filing extracts (Anthropic S-1, SpaceX S-1/10-Q, Alphabet 10-Q) and DuckDB/Python ingestion scripts.
* `model/` *(planned)* — Deterministic 4-tab Excel workbook (Control Inputs, Duel 1, Duel 2 Margin/Compute Stress Test, Reverse DCF & Sensitivity Heatmap).
* `report/` *(planned)* — 3–5 page Institutional Equity Research Memo (PDF).

---

## Methodology & Stack
* **Data Sources:** Primary SEC EDGAR filings only (Form S-1, Form 10-Q footnotes).
* **Pipeline & Modeling:** Python, DuckDB (SQL-first ingestion and reconciliation), and Excel (deterministic financial modeling & scenario sensitivity).

---

## Author
**Jamiel J** — [Portfolio](https://jamiel-j.me) · [GitHub](https://github.com/JAMIEL-J) · [LinkedIn](https://www.linkedin.com/in/jamiel-j-856ab9329)
