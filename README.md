# Earnings Sentiment Alpha Research - FinBERT Equity Signal Platform

## Research Question

Can FinBERT-derived sentiment from earnings call transcripts and earnings news predict cross-sectional stock returns around earnings events?

**Economic hypothesis:** Financial text sentiment contains tradable information around earnings announcements after controlling for market regime, sector, transaction costs, and holding period.

## Overview

This project is a buy-side-style equity alpha research pipeline that tests whether earnings-call and earnings-news sentiment can be used to generate tradable signals around earnings events. The workflow combines FinBERT sentiment scoring, event-study feature engineering, walk-forward backtesting, transaction-cost-aware evaluation, and robustness analysis across market regimes and holding periods.

## Methodology

- **Universe:** U.S. large-cap stocks with earnings events.
- **Data:** Earnings call transcripts, earnings news headlines, and price data.
- **Signal:** FinBERT sentiment, sentiment surprise, and sentiment dispersion.
- **Strategy:** Long top-decile sentiment names and short bottom-decile sentiment names around earnings.
- **Evaluation:** Walk-forward backtest with realistic transaction costs, benchmark comparisons, and robustness checks.
- **Output:** Interactive dashboard, research memo, and reproducible GitHub repo.

## Repository Structure

```text
earnings-sentiment-alpha-research/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── external/
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_transcript_cleaning_and_alignment.ipynb
│   ├── 03_finbert_sentiment_scoring.ipynb
│   ├── 04_event_study_feature_engineering.ipynb
│   ├── 05_alpha_signal_research.ipynb
│   ├── 06_walk_forward_backtest.ipynb
│   ├── 07_transaction_costs_and_risk.ipynb
│   ├── 08_robustness_and_failure_analysis.ipynb
│   ├── 09_dashboard_build.ipynb
│   └── 10_final_research_memo_figures.ipynb
├── src/
│   ├── data_loader.py
│   ├── transcript_cleaning.py
│   ├── sentiment.py
│   ├── features.py
│   ├── event_study.py
│   ├── backtest.py
│   ├── costs.py
│   ├── metrics.py
│   └── plots.py
├── dashboard/
│   └── streamlit_app.py
├── reports/
│   └── research_memo.pdf
├── figures/
├── results/
├── charts/
├── tables/
└── tests/
```

## Quick Start

```bash
pip install -r requirements.txt
python -m src.data_loader
python -m src.sentiment
python -m src.backtest
streamlit run dashboard/streamlit_app.py
```

## Key Features

- **Strict event timing:** avoids look-ahead bias in transcript and earnings alignment.
- **Out-of-sample testing:** uses walk-forward validation rather than a single static split.
- **Realistic costs:** includes slippage, spreads, and turnover penalties.
- **Failure analysis:** identifies where the signal breaks across regimes and holding periods.
- **Buy-side workflow:** structured like a systematic research project rather than a classroom notebook.

## Status

Active research project; core research pipeline under development.
