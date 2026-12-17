# King's Investment Fund: portfolio performance evaluation

**£40,000 in UK and European shares, 2 March – 2 June 2026**
King's Investment Fund competition, King's College London (2026) · Shlok Rohamare · Excel

**[Read the team's full report (PDF, 58 pages)](CashCraft_Report_KIF_2026.pdf)**

An Excel model that tracks a buy-and-hold portfolio of eight UK and European shares against the FTSE 100 and measures its risk-adjusted performance: Sharpe ratio, Treynor ratio, Jensen's alpha, information ratio, M² and T². The portfolio was our team's (CashCraft) entry in the King's Investment Fund competition, where it placed 10th of 47 teams.

![Portfolio value against the FTSE 100](images/portfolio_vs_ftse.png)

## Results (63 trading days)

| | Portfolio | FTSE 100 |
|---|---|---|
| Value of £40,000 on 2 June 2026 | £39,993 | £38,491 |
| Return over the period | −0.02% | −3.77% |
| Largest fall from a peak (max drawdown)* | −5.7% | −8.2% |
| Volatility (annualised) | 16.3% | 16.4% |
| Beta against the FTSE 100 | 0.79 | 1.00 |
| Sharpe ratio | −0.16 | −1.03 |
| Treynor ratio | −3.3% | −16.9% |

Against the FTSE 100: Jensen's alpha 10.8% a year, information ratio 1.08, M² 14.4%, T² 13.7%, R² 0.63.

\*Max drawdown is worked out from the workbook's daily values (sheet 04); the workbook itself doesn't report it.

**What this says.** The portfolio held its value while the FTSE 100 fell 3.8%, ending £1,502 ahead. Both moved about as much day to day, but the portfolio's beta of 0.79 means it was less exposed to the market's fall. Its Sharpe ratio is negative because it earned less than the 3.84% risk-free rate, but it lost far less per unit of risk than the index did.

**A caution.** These are 63 trading days. Annualised figures scale three months of data up to a year, which magnifies noise: the FTSE 100's −3.8% over the period becomes −13.1% annualised. The ratios describe this period; they are not evidence of lasting skill.

## Holdings

| Company | Ticker | Country | Sector | Weight | Return in £ |
|---|---|---|---|---|---|
| BP | BP.L | UK | Energy | 18% | +13.5% |
| Diageo | DGE.L | UK | Consumer Staples | 17% | −8.1% |
| Airbus | AIR.PA | France | Industrials | 15% | −5.7% |
| ASML | ASML.AS | Netherlands | Technology | 13% | +18.9% |
| Rolls-Royce | RR.L | UK | Industrials | 12% | −5.4% |
| SAP | SAP.DE | Germany | Technology | 10% | −4.1% |
| AstraZeneca | AZN.L | UK | Healthcare | 8% | −13.4% |
| Nordex | NDX1.F | Germany | Energy (wind turbines) | 7% | −7.7% |

55% UK, 45% euro-area. Euro holdings are converted to pounds at each day's EUR/GBP rate, so their returns include currency moves. Weights are at purchase on 2 March; the portfolio was not rebalanced.

## How the workbook works

| Sheet | What it does |
|---|---|
| `README` | Overview, colour legend and change log |
| `01_Inputs` | Weights, shares bought, purchase prices, FX rate and the risk-free rate |
| `02_Prices_GBP` | Daily closing prices, all converted to pounds |
| `03_Daily_Returns` | Daily returns for each share, the FTSE 100 and the portfolio |
| `04_Portfolio_Value` | Daily value of each holding and of the whole portfolio |
| `05_Summary_Stats` | Mean, volatility, annualised and cumulative return for each asset |
| `06_Risk_Metrics` | CAPM regression (beta, R²) and the risk-adjusted ratios |
| `07_Attribution_Setup` | Sector weights against the FTSE 100, set up for return attribution |

Blue text marks inputs, black marks formulas, and green marks links from other sheets. Every result is a live formula, so changing an input updates the whole workbook.

| Inputs | Risk metrics |
|---|---|
| ![Inputs sheet](images/inputs_sheet.png) | ![Risk metrics sheet](images/risk_metrics_sheet.png) |

![Summary statistics sheet](images/summary_stats_sheet.png)

## Correction in this version (v3)

Version 2 of the workbook, used during the competition, calculated the portfolio's daily return as each share's daily return multiplied by its **starting** weight. That assumes the portfolio was rebalanced back to its starting weights every day. It was buy-and-hold, so the weights drifted as prices moved. Compounded over the period, the rebalanced version returns +1.16%, while the real portfolio returned −0.02%.

Version 3 takes the daily return from the change in the portfolio's total value (sheet 04), so every risk measure now describes the portfolio actually held:

| Measure | v2 (rebalanced daily) | v3 (buy-and-hold, correct) |
|---|---|---|
| Annualised return | 6.29% | 1.26% |
| Annualised volatility | 17.5% | 16.3% |
| Beta | 0.85 | 0.79 |
| Sharpe ratio | 0.14 | −0.16 |
| Treynor ratio | 2.9% | −3.3% |
| Jensen's alpha | 16.9% | 10.8% |
| Information ratio | 1.61 | 1.08 |
| M² | 19.2% | 14.4% |
| T² | 19.8% | 13.7% |

The conclusion doesn't change: the portfolio beat the FTSE 100 on every risk-adjusted measure. The team's report was written with v2, so it quotes the v2 figures. The README sheet's trading-day count was also corrected from 57 to 63.

The correction was made in December 2026, after the competition, with help from an AI assistant (Claude). Every v3 figure was checked by recalculating it independently in Python.

## Limits

- **The attribution sheet is a template.** Sheet 07 sets up a split of active return into allocation, selection and interaction effects, but the FTSE 100 sector returns (column E) were never filled in, so its allocation effects show as zero.
- **No trading costs, and dividends are not modelled separately.**
- **Short window:** 63 trading days, one market period.

## Data

Daily closing prices for the eight shares and the FTSE 100 from Yahoo Finance, and the daily EUR/GBP rate, from 2 March to 2 June 2026 (sheet `02_Prices_GBP`). The risk-free rate is the UK 3-month Treasury bill yield from the Bank of England, 3.84% a year.

## Files

- `Portfolio_Master_v3.xlsx`: the workbook. GitHub can't preview Excel files, so download it to open it.
- `CashCraft_Report_KIF_2026.pdf`: the team's 58-page report, covering strategy, stock selection, performance, risk (VaR, drawdown, Monte Carlo), ESG and lessons learned. It uses the v2 figures.
- `images/`: the chart and the sheet screenshots above.
