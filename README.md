# WQU MScFE 690 Capstone Project

This project examines how differences in closing times affect equity return correlations across holding periods. The first notebook collects daily [S&P 500](https://finance.yahoo.com/quote/%5EGSPC/history/) and [Nikkei 225](https://finance.yahoo.com/quote/%5EN225/history/) index levels for 2010–2025.

## Run the data collection notebook

1. Open [01_Data_Collection.ipynb](01_Data_Collection.ipynb) in Jupyter or VS Code with the repository root as the working directory.
2. Select a Python kernel. In a temporary cell, run `%pip install pandas yfinance tzdata` if needed. The initial collection used Python 3.13.18, pandas 3.1.2 and yfinance 1.8.0.
3. If your network requires a proxy, put its URL on a single line in `.yfinance-proxy` at the repository root. Git ignores this file. Restart the kernel after changing proxy settings. Otherwise, skip this step.
4. Run sections 1–3 in order and review the coverage tables. Run section 4 to save newly downloaded data.

## Reuse local data

The notebook checks dated folders under `data/raw/` for each market, starting with the newest. It checks the request settings, ticker, time zone, SHA-256 checksum and row count against the snapshot manifest. Only markets without a usable local file require a download.

If one download fails, save the available market in section 4 before retrying from section 2. If Yahoo Finance reports a rate limit, wait before retrying. A fully cached run creates no new snapshot.

Use `prices["US"]` and `prices["JP"]` to inspect the loaded tables. Keep raw CSV files local and clear notebook outputs before sharing. See [Yahoo Finance data provider terms](https://help.yahoo.com/kb/account/SLN2310.html).
