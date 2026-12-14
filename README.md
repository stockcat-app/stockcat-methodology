# StockCat — Financial & ETF Analytics Methodology

[![Website](https://img.shields.io/badge/Website-stockcat.net-blue?style=flat-square)](https://stockcat.net/en/)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20KO%20%7C%20JA%20%7C%20ZH--TW%20%7C%20DE-green?style=flat-square)](https://stockcat.net/en/)

This repository documents the quantitative methodology, backtesting assumptions, and calculation models used by **[StockCat](https://stockcat.net/en/)** — a multilingual financial & ETF simulation platform supporting 5 locales (`en`, `ko`, `ja`, `zh-tw`, `de`).

> Official Platform: **[English](https://stockcat.net/en/)** | **[한국어](https://stockcat.net/)**  
> Methodology Page: **[English](https://stockcat.net/en/methodology/)** | **[한국어](https://stockcat.net/methodology/)**

---

## Core Platform Overview

StockCat combines historical market time-series data, dividend payout records, ETF constituent holdings, and local tax rules into interactive calculators and pre-rendered analytical reports.

- **Multi-Currency & FX Normalization:** Supports USD, KRW, JPY, TWD, and EUR with historical FX rate mapping and backward-fill (BFILL) handling for long-term asset simulations.
- **Locale-Aware Tax & Account Modeling:** Incorporates regional dividend withholding taxes and tax-advantaged account structures.
- **Data Integrity & Thin-Content Filtering:** Automatically excludes simulations with insufficient historical coverage or incomplete ETF constituent/sector data.

### Supported Locales
- 🇺🇸 English: [https://stockcat.net/en/](https://stockcat.net/en/)
- 🇰🇷 Korean (Default): [https://stockcat.net/](https://stockcat.net/)
- 🇯🇵 Japanese: [https://stockcat.net/ja/](https://stockcat.net/ja/)
- 🇹🇼 Traditional Chinese: [https://stockcat.net/zh-tw/](https://stockcat.net/zh-tw/)
- 🇩🇪 German: [https://stockcat.net/de/](https://stockcat.net/de/)

---

## 6 Core Analytical Clusters

### 1. 1:1 Stock & ETF Head-to-Head Backtest (`/compare/`)
Side-by-side historical performance comparison between rival stocks or same-sector ETFs (e.g., `VOO vs QQQ`, `SCHD vs JEPI`).
- **Metrics Computed:** Final Portfolio Value, CAGR, Standard Deviation, Best/Worst Year, Maximum Drawdown (MDD), Sharpe Ratio, Sortino Ratio, and Cumulative Dividends (with DRIP assumptions).
- **Explore:** [English (`/en/compare/`)](https://stockcat.net/en/compare/) | [한국어 (`/compare/`)](https://stockcat.net/compare/)

### 2. Monthly Dividend Goal Simulator (`/dividend-goal/`)
Calculates the required investment capital and share count needed to achieve a target monthly dividend income.
- **Metrics Computed:** TTM Dividend Yield, 5-year Dividend Growth Rate, After-Tax Net Cash Flow (reflecting locale-specific dividend tax rates), and a DRIP + Dollar-Cost Averaging (DCA) roadmap.
- **Explore:** [English (`/en/dividend-goal/`)](https://stockcat.net/en/dividend-goal/) | [한국어 (`/dividend-goal/`)](https://stockcat.net/dividend-goal/)

### 3. Direct Investment vs. Tax-Advantaged Account Comparison (`/tax-compare/`)
Compares long-term after-tax returns between direct overseas ETF investing and locally listed ETFs held inside tax-advantaged accounts (such as ISA, Pension Savings, or regional equivalents).
- **Metrics Computed:** After-tax compounding projection comparing capital gains tax, dividend withholding tax, and local tax-sheltered account benefits.
- **Explore:** [English (`/en/tax-compare/`)](https://stockcat.net/en/tax-compare/) | [한국어 (`/tax-compare/`)](https://stockcat.net/tax-compare/)

### 4. Two-Asset Portfolio Mix & Rebalancing Backtest (`/portfolio-mix/`)
Evaluates 7 allocation presets (from `100:0` to `0:100`) using overlapping monthly adjusted-close returns with annual rebalancing.
- **Metrics Computed:** Return correlation, annualized return vs. volatility frontier, MDD mitigation, and optimal Sharpe-ratio allocation.
- **Explore:** [English (`/en/portfolio-mix/`)](https://stockcat.net/en/portfolio-mix/) | [한국어 (`/portfolio-mix/`)](https://stockcat.net/portfolio-mix/)

### 5. Investment Time Machine: Lump-Sum vs. DCA (`/time-machine/`)
Simulates historical "what-if" scenarios comparing a lump-sum investment against monthly Dollar-Cost Averaging (DCA) over 3 to 20+ years.
- **Metrics Computed:** Local-currency vs. USD returns with historical FX effects, DRIP ON vs. DRIP OFF total value breakdown, Yield on Cost (YoC), and annual dividend payout history.
- **Explore:** [English (`/en/time-machine/`)](https://stockcat.net/en/time-machine/) | [한국어 (`/time-machine/`)](https://stockcat.net/time-machine/)

### 6. ETF Holdings Overlap & Weight Analysis (`/etf-overlap/`)
Analyzes constituent overlap and sector concentration between two ETFs before combining them in a portfolio.
- **Metrics Computed:** Weighted Overlap Ratio ($\sum \min(w_A, w_B)$), combined Top-5 concentration under a 50:50 mix, sector exposure comparison, and 3-year monthly return correlation.
- **Explore:** [English (`/en/etf-overlap/`)](https://stockcat.net/en/etf-overlap/) | [한국어 (`/etf-overlap/`)](https://stockcat.net/etf-overlap/)

---

## Disclaimer

All simulations and analytical outputs on StockCat are provided for informational and educational purposes only and do not constitute financial, investment, or tax advice.
