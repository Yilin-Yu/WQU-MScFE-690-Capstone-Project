# The Impact of Non-Synchronous Trading on Multi-Horizon Equity Market Correlations

**A Monte Carlo and Empirical Analysis**

WorldQuant University · MScFE 690 Capstone Project · Measuring Market Correlation

## Research overview

This study examines how differences in closing times affect estimates of equity market correlation across the United States, Canada, the United Kingdom and Japan. Canada’s regular trading hours largely coincide with US hours, the UK shares only part of the US session, and Japan closes before the US market opens. We will compare all six market pairs to see how correlations change as the return interval increases from one day to four weeks.

For example, news released after Tokyo closes on Monday may affect Monday’s US return and Tuesday’s Japanese return. Matching returns by date can therefore understate how closely the markets move together (Burns et al., 1998). Longer intervals shrink the timing gap relative to the return window but leave fewer non-overlapping observations. Monte Carlo simulations will test when the reduction in bias outweighs the loss of precision.

### Market coverage

The target sample spans January 2010 through December 2025.

| Market | Price index | Yahoo ticker | Role relative to the US | Data status |
|---|---|---|---|---|
| United States | S&P 500 | `^GSPC` | Reference market | Audited |
| Canada | S&P/TSX Composite | `^GSPTSE` | Substantial overlap | Planned |
| United Kingdom | FTSE 100 | `^FTSE` | Partial overlap | Planned |
| Japan | Nikkei 225 | `^N225` | No overlap | Audited |

The US–Japan pilot yielded 3,779 pairs of valid daily log returns matched by local date. The Canadian and UK tickers and historical coverage still require verification.

## Research questions

1. How much does a closing-time gap change estimated correlation when the synchronous correlation is known?
2. As return intervals lengthen, when does lower bias outweigh higher sampling variance?
3. How do the patterns vary across markets and historical periods, and how sensitive are portfolio risk and hedge ratios to the correlation estimate?

## Methodology

**Empirical analysis.** We calculate log returns on each market’s trading calendar before matching end dates. We plan to estimate Pearson correlations for all six market pairs over 1, 5, 10, 15 and 20 trading days, with two days as an additional check. The lead–lag analysis will focus on three comparisons: US–Canada, US–UK and US–Japan.

Following the timing questions raised by Schotman and Zalewska (2006) and Aityan et al. (2010), we will compare same-date pairs, shifted observations and the next market close in UTC. Wu et al. (2023) and Linton et al. (2025) provide context for interpreting information flows and common factors across time zones. Daily closes alone cannot identify the true synchronous correlation.

**Simulation and risk analysis.** We will sample correlated price paths at different closing times while holding the history length fixed. The known synchronous correlation provides a benchmark for bias, variance and mean squared error. We will then vary correlation while holding weights and volatilities fixed to assess portfolio risk and minimum-variance hedge ratios.

## Data sources for the US–Japan pilot

| Source | Series or calendar | Role |
|---|---|---|
| Yahoo Finance | [S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) and [Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) | Local price index closes, with automatic adjustment disabled |
| FRED | [NIKKEI225](https://fred.stlouisfed.org/series/NIKKEI225) | Independent retrieval of Nikkei closing levels for comparison and gap filling |
| [exchange_calendars](https://pypi.org/project/exchange-calendars/) | XNYS and XTKS | Scheduled sessions checked against [NYSE hours](https://www.nyse.com/markets/hours-calendars) and [JPX historical rules](https://www.jpx.co.jp/english/equities/trading/domestic/tvdivq0000006blj-att/tradinghours_eg.pdf) |

On 3,912 common Tokyo sessions, the maximum absolute difference between sources was 0.001875 index points, below the 0.01-point review threshold. FRED supplied two missing closes, restoring four daily returns. The processed data retain the Yahoo-only series for sensitivity analysis.

## Project structure

| Notebook | Focus | Status |
|---|---|---|
| [01 · Data Collection](01_Data_Collection.ipynb) | Collect and cache Yahoo Finance and FRED snapshots | Completed for US and Japan |
| [02 · Exploratory Data Analysis](02_Exploratory_Data_Analysis.ipynb) | Audit sessions, validate prices and calculate returns | Completed for US and Japan |
| 03 · Multi-Horizon Correlation | Compare return intervals across all six market pairs | Planned |
| 04 · Lead–Lag Analysis | Compare US returns with Canadian, UK and Japanese returns at different lags | Planned |
| 05 · Monte Carlo Simulation | Estimate bias, variance and mean squared error | Planned |
| 06 · Robustness Analysis | Compare subperiods and sampling choices | Planned |
| 07 · Portfolio Risk and Hedging | Assess sensitivity to correlation estimates | Planned |

## Getting started

Open the notebooks in Jupyter or VS Code with the repository root as the working directory. The recorded environment used Python 3.13.18. Install the dependencies in the selected kernel.

```python
%pip install pandas==3.1.2 numpy==2.5.5 matplotlib==3.11.2 yfinance==1.8.0 exchange-calendars==4.13.4 tzdata
```

If a proxy is necessary, put its URL on one line in a local `.yfinance-proxy` file at the repository root and restart the kernel. The FRED CSV download requires no API key.

1. **Notebook 01** — Run sections 1–3, inspect coverage, then run section 4 to save Yahoo snapshots and section 5 to retrieve FRED. If one Yahoo request fails, save the available market before retrying. With both Yahoo snapshots already available, sections 1 and 5 suffice to add FRED.
2. **Notebook 02** — Start a fresh kernel. Run sections 1–5 and review the exceptions in section 3.1 and the calendar checks in section 4. Audit tables and figures appear inline. Section 6 writes only `US_processed.csv`, `JP_processed.csv` and `dataset_manifest.json` to `data/processed/`.

## Reproducibility

Notebook 01 reuses matching snapshots in `data/raw/`. If several match on the first run of Notebook 02, set `SNAPSHOTS` for Yahoo and `FRED_SNAPSHOT` for FRED to the corresponding folder names. The first export records input paths, SHA-256 hashes, cleaning rules and package versions in `data/processed/dataset_manifest.json`.

Subsequent runs verify those inputs. Archive the processed directory before switching snapshots. Fresh downloads can differ from the audited sample if providers revise historical records.

## Data usage and licensing

Raw and processed market data stay local. Clear notebook outputs and review generated tables before sharing. Check the [Yahoo Finance redistribution terms](https://help.yahoo.com/kb/account/SLN2310.html) and [Nikkei copyright notice on FRED](https://fred.stlouisfed.org/series/NIKKEI225#notes) before distributing data or research reports.

## References

Aityan, S. K., Ivanov-Schitz, A. K., & Izotov, S. S. (2010). Time-shift asymmetric correlation analysis of global stock markets. *Journal of International Financial Markets, Institutions and Money, 20*(5), 590–605. [https://doi.org/10.1016/j.intfin.2010.07.006](https://doi.org/10.1016/j.intfin.2010.07.006)

Burns, P., Engle, R., & Mezrich, J. (1998). Correlations and volatilities of asynchronous data. *The Journal of Derivatives, 5*(4), 7–18. [https://doi.org/10.3905/jod.1998.408000](https://doi.org/10.3905/jod.1998.408000)

Linton, O. B., Tang, H., & Wu, J. (2025). A large confirmatory dynamic factor model for stock market returns in different time zones. *Journal of Econometrics, 249*(Part B), Article 105971. [https://doi.org/10.1016/j.jeconom.2025.105971](https://doi.org/10.1016/j.jeconom.2025.105971)

Schotman, P. C., & Zalewska, A. (2006). Non-synchronous trading and testing for market integration in Central European emerging markets. *Journal of Empirical Finance, 13*(4–5), 462–494. [https://doi.org/10.1016/j.jempfin.2006.04.002](https://doi.org/10.1016/j.jempfin.2006.04.002)

Wu, B., Huang, D., & Chen, M. (2023). Estimating contagion mechanism in global equity market with time-zone effect. *Financial Management, 52*(3), 543–572. [https://doi.org/10.1111/fima.12430](https://doi.org/10.1111/fima.12430)
