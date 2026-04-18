# Financial News Analysis \& Stock Price Prediction

[!\[Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://www.python.org/)
[!\[Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)](https://jupyter.org/)
[!\[License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An end-to-end data science project that analyses **32,715 Reuters financial news articles (2018–2020)**, extracts stock tickers using NLP, retrieves historical financial data, forecasts stock prices with three models, and evaluates the impact of news sentiment on stock price movements.

\---

## Table of Contents

* [Project Overview](#project-overview)
* [Dataset](#dataset)
* [Project Structure](#project-structure)
* [Pipeline](#pipeline)
* [Key Results](#key-results)
* [Installation](#installation)
* [Usage](#usage)
* [Methodology](#methodology)
* [Limitations and Future Work](#limitations-and-future-work)
* [Author](#author)

\---

## Project Overview

|||
|-|-|
|**Domain**|Financial NLP · Time-Series Forecasting · Market Microstructure|
|**Dataset**|Reuters Financial Headlines (32,715 articles, Mar 2018 – Jul 2020)|
|**Tickers modelled**|BA, TSLA, AMZN, AAPL, META (top 5 by news coverage)|
|**Models**|ARIMA · Facebook Prophet · MLP Neural Network · Weighted Ensemble|
|**Sentiment tool**|VADER (rule-based, finance-adapted)|
|**Key finding**|Boeing (BA) is the only ticker with a statistically significant news-sentiment signal (r=+0.074, p=0.009); all others consistent with the Efficient Market Hypothesis|

\---

## Dataset

|File|Description|Source|
|-|-|-|
|`reuters\_headlines.csv`|32,715 Reuters financial news articles with headline, date, description|[Kaggle](https://www.kaggle.com/datasets/notlucasp/financial-news-headlines)|
|`sp500\_companies.csv`|S\&P 500 company list with tickers and names|Public / Yahoo Finance|

> \*\*Note:\*\* Large intermediate files (`reuters\_cleaned.csv`, `articles\_with\_sentiment.csv`, the `ohlcv/` folder) are excluded from version control as they are fully reproducible by running the notebook from scratch.

\---

## Project Structure

```
financial-news-stock-prediction/
│
├── Financial News Analysis and Stock Price prediction.ipynb   ← Main notebook
├── reuters\_headlines.csv          ← Source dataset
├── sp500\_companies.csv            ← S\&P 500 reference
├── requirements.txt               ← Python dependencies
├── .gitignore
├── README.md
│
└── outputs/
    ├── task1/                     ← EDA figures (6 PNGs)
    ├── task2/                     ← Ticker extraction (4 PNGs + 2 CSVs)
    ├── task3/                     ← Financial data (6 PNGs + 3 CSVs)
    ├── task4/                     ← Forecasting (6 PNGs + 3 CSVs)
    └── task5/                     ← News impact (8 PNGs + 5 CSVs)
```

\---

## Pipeline

```
Task 1 ──► Task 2 ──► Task 3 ──► Task 4 ──► Task 5
  EDA       Ticker    Financial   Price       News
            Extract   Retrieval   Forecast    Impact
```

|Task|Description|Key Methods|
|-|-|-|
|**1. EDA**|Explore 32,715 articles for temporal trends, word frequencies, entity mentions|Descriptive stats, word clouds, TF-IDF|
|**2. Ticker Extraction**|Identify which companies each article discusses|spaCy NER + direct keyword matching + fuzzy matching|
|**3. Financial Data**|Retrieve historical OHLCV prices and financial metrics for 277 tickers|yfinance (2017–2020)|
|**4. Forecasting**|Predict 30-day forward prices for top 5 tickers|ARIMA(2,1,2), Facebook Prophet, MLP Neural Net, Adaptive Ensemble|
|**5. News Impact**|Correlate sentiment with price movements; event study|VADER, Pearson/Spearman correlation, CAR event study, Logistic Regression|

\---

## Key Results

### Task 1 — EDA

* Dataset spans **29 months** across three major news cycles: US-China Trade War, Boeing 737 MAX crisis, COVID-19 pandemic
* Article volume **peaked in March 2020** (+52% vs 3-month average) — WHO pandemic declaration
* Top corpus keywords: *china, trade, billion, deal, coronavirus, boeing*

### Task 2 — Ticker Extraction

* Extracted **306 unique valid tickers** covering 46.6% of all articles
* Dual-method NLP pipeline: direct keyword matching (99.3%) + spaCy NER fuzzy matching (0.7%)

### Task 3 — Financial Data

* **277 tickers × 1,006 trading days** of OHLCV data (97.9% retrieval success)
* Price return during news period: TSLA +383%, AAPL +127%, BA −46%

### Task 4 — Forecasting (30-day horizon)

|Ticker|Best Model|MAPE|Directional Accuracy|
|-|-|-|-|
|BA|MLP|17.2%|45%|
|TSLA|MLP|18.9%|49%|
|AMZN|MLP|12.4%|51%|
|AAPL|MLP|10.3%|46%|
|META|MLP|8.0%|56%|

MLP consistently outperforms ARIMA and Prophet. Prophet's high MAPE (43–63%) reflects the COVID-19 structural break. DA clustering near 50% is consistent with the Efficient Market Hypothesis.

### Task 5 — News Impact

|Finding|Detail|
|-|-|
|Corpus sentiment|47% positive / 42% negative / 11% neutral|
|COVID signal|March 2020 mean compound = −0.104 (dataset minimum)|
|Significant correlation|BA only: r=+0.074 at +1d lag (p=0.009)|
|Classification|AUC ≈ 0.50 for all tickers — VADER alone cannot predict direction|
|Most negative coverage|BA (47.7% negative — 737 MAX crisis)|
|Most positive coverage|AMZN (67.8% positive — AWS \& Prime dominance)|

\---

## Installation

**Requirements:** Python 3.10+, Jupyter Notebook or JupyterLab

### 1\. Clone the repository

```bash
git clone https://github.com/Shahbaz-Ahmed999/financial-news-stock-prediction.git
cd financial-news-stock-prediction
```

### 2\. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\\Scripts\\activate

# macOS / Linux
source venv/bin/activate
```

### 3\. Install dependencies

```bash
pip install -r requirements.txt
```

### 4\. Download the spaCy language model

```bash
python -m spacy download en\_core\_web\_lg
```

\---

## Usage

Open Jupyter and run all cells top to bottom:

```bash
jupyter notebook "Financial News Analysis and Stock Price prediction.ipynb"
```

Update `BASE\_DIR` at the top of each task section to your local path:

```python
BASE\_DIR = r"C:\\path\\to\\your\\project"
```

**Estimated runtimes:**

|Task|Time|
|-|-|
|Task 1 — EDA|\~2 min|
|Task 2 — Ticker extraction|\~15 min|
|Task 3 — Data retrieval|\~10 min|
|Task 4 — Forecasting|\~20 min|
|Task 5 — News analysis|\~5 min|

\---

## Methodology

### Ticker Extraction

* `clean\_name()` strips only pure legal suffixes (Inc, Corp, Ltd) while preserving brand words (Capital, Bancorp, Services)
* `is\_safe\_key()` blocks single generic words from the lookup table to prevent false positives
* yfinance validation applied only to non-S\&P-500 tickers (avoiding 500 unnecessary API calls)

### Forecasting

* Strict 80/20 temporal train-test split — no look-ahead leakage
* ADF test determines differencing order d for ARIMA
* MLP trained on 60-day rolling windows of 8 technical features: RSI, Bollinger Bands, MA crossovers, momentum
* Ensemble uses adaptive inverse-MAPE weights (computed from validation set per ticker)

### Sentiment Analysis

* VADER headlines double-weighted (concatenated twice) to emphasise the most concise signal
* Forward returns at +1d, +3d, +7d lags per article
* Event study: AR(t) = R\_stock(t) − \[α + β × R\_market(t)], β estimated by OLS

\---

## Limitations and Future Work

|Limitation|Potential improvement|
|-|-|
|VADER is domain-agnostic|Replace with FinBERT for finance-tuned accuracy|
|Market proxy = equal-weight 5 tickers|Use actual SPY/S\&P 500 index data|
|Price-only forecasting models|Add sentiment as exogenous feature (VAR, sentiment-LSTM)|
|Single source (Reuters)|Add Bloomberg, WSJ, Seeking Alpha|
|S\&P 500 ticker universe only|Extend to Russell 2000 and international indices|

\---

## Author

**Shahbaz Ahmed**
[GitHub: @Shahbaz-Ahmed999](https://github.com/Shahbaz-Ahmed999)

\---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.  
The Reuters headlines dataset is from [Kaggle](https://www.kaggle.com/datasets/notlucasp/financial-news-headlines) and subject to its own terms of use.

