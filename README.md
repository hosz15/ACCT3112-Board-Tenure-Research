# Optimal Balance of Director Tenure and Board Refreshment

### ACCT3112 — Accounting Data Management and Analytics
The University of Hong Kong | 2026–2027 | Group 28

## Project Overview

This research examines the relationship between director tenure, board refreshment and subsequent firm performance, focusing on the balance between director experience and board independence.

## Research Questions

- **H1 — Firm Profitability:** Is there an inverted U-shaped relationship between average director tenure and future profitability?
- **H2 — Earnings Quality:** Is longer average director tenure associated with higher subsequent earnings quality?
- **H3 — Board Refreshment:** Does independent board refreshment moderate the relationship between prior director tenure and future market-adjusted stock returns?

## Data and Methodology

| Item | Description |
|---|---|
| Sample period | 2007–2025 |
| Firm-year observations | 25,036 |
| U.S. firms | 2,458 |
| Data sources | ISS, Compustat, CRSP and CCM |
| Programming language | R |
| Methodology | Panel regressions and fixed-effects models |

The analysis includes data extraction through WRDS, data cleaning, identifier matching, variable construction, descriptive statistics, data visualization, regression analysis and robustness tests.

## Key Findings

- **H1:** Insufficient evidence supports an inverted U-shaped relationship between director tenure and future profitability.
- **H2:** Longer director tenure is positively associated with earnings quality under industry and year fixed effects, but the relationship becomes statistically insignificant under firm and year fixed effects.
- **H3:** Independent board refreshment does not significantly moderate the relationship between prior director tenure and future market-adjusted stock returns.

Overall, the findings highlight the importance of firm-specific characteristics when evaluating board effectiveness.

## Project Files

- `board-tenure-report.Rmd` — R Markdown source code and empirical analysis.
- `board-tenure-report.html` — Complete rendered research report.

## Research Report

[View the full research report](https://hosz15.github.io/board-tenure-report.html)

## Reproducibility

The analysis requires R, RStudio and authorized access to WRDS. WRDS credentials are managed through environment variables. Proprietary raw datasets are not included in this repository.

## Authors

- Ho Sze Wai
- Li Yu Sheung
- Liu Hong Kiu Anna

This project was completed for academic purposes as part of ACCT3112 at the University of Hong Kong.
