# Market Bubble Factor Replication

An undergraduate replication study by Zhijie Chen at the SWUFE–UD Institute of Data Science. It applies the sector-crowding framework of Kinlaw, Kritzman, and Turkington to 27 Shenwan first-level industry indices in China using historical data from 2014 to 2021. The project uses industry centrality and relative price-to-book ratios to classify industry-days into bubble run-up, bubble sell-off, and other regimes, then compares their historical returns and risk.

[Course report (Chinese)](report.pdf) · [Archived return and risk summary](Data_Results/data_results.csv) · [Reference paper](https://globalmarkets.statestreet.com/research/portal/insights/article/d4256b36-2e9d-4cac-a844-66df0bb2063e)

## Run the analysis

Run scripts from this project folder. Install the core dependencies with `python -m pip install -r requirements.txt`. The historical spreadsheets are in `Raw_data/`, so the analysis can use the saved inputs directly.

Run steps 04–06 with the supplied factor tables to reproduce the archived return and risk summary. Steps 02–06 also run from the historical spreadsheets. Recomputing the factor tables on the listed dependencies yields different summary values.

| Stage | Script | Outputs |
| --- | --- | --- |
| Download source data | [01-download-data.py](01-download-data.py) | Excel files from the SWS Research endpoint. Optional with the saved inputs. Requires `akshare` and `requests`. |
| Prepare tables | [02-prepare-data.py](02-prepare-data.py) | Aligned daily return, market value, and price-to-book tables. |
| Compute factors | [03-compute-factors.py](03-compute-factors.py) | Industry centrality and relative price-to-book ratios. |
| Classify regimes | [04-classify-regimes.py](04-classify-regimes.py) | Industry-day indicators for the three regimes. |
| Evaluate returns | [05-evaluate-returns.py](05-evaluate-returns.py) | Daily returns and summary statistics by regime. |
| Visualize results | [06-visualize-results.py](06-visualize-results.py) | Descriptive summaries and plots. |
| Optimize weights | [07-optimize-portfolio.py](07-optimize-portfolio.py) | An optional portfolio optimization extension using `gurobipy`. |
