# ad-budget-optimizer

> ML-powered ad budget allocation engine using Random Forest & Monte Carlo simulation to optimize $200K spend across Google, Meta, and Microsoft Ads.

**Top 10 Finalist — NetElixir AIgnition National Hackathon 2024**

---

## The Problem

Digital marketing teams managing multi-channel ad spend face a specific, painful problem: how do you distribute a fixed budget across Google Ads, Meta Ads, and Microsoft Ads — each with multiple campaign types — when the standard answer is "split it equally" or "give more to the channel you trust most"?

Equal splits ignore performance data. Gut-feel allocation ignores channel influence on the actual customer journey. Both leave conversions on the table.

This project builds a data-driven allocation engine that answers the question properly: given historical performance data across channels and campaign types, what budget distribution maximizes estimated conversions within hard constraints?

---

## Approach

The engine runs in 4 stages:

**Stage 1 — Data Pipeline**
Ingests and merges 4 CSV datasets (Google Ads, Meta Ads, Microsoft Ads, Website Landings). Handles date normalization, numeric type coercion, missing value treatment, and channel labeling in a unified preprocessing step.

**Stage 2 — Feature Engineering & ML**
Computes per-channel KPIs: conversion rate, CPC, CPA, ROAS. Applies a Random Forest classifier to derive channel influence scores from historical performance patterns — capturing non-linear relationships between spend, impressions, and conversion outcomes that a simple regression misses.

Why Random Forest and not regression? A linear model can't enforce the budget floor constraints (minimum 10% per channel) without post-hoc normalization that distorts the predictions. Random Forest gives influence scores that feed cleanly into the constrained allocation step without that problem.

**Stage 3 — Constrained Budget Allocation**
Allocates the $200K total across channels using a two-pass algorithm:
- Pass 1: Reserve 10% minimum per channel (floor constraint)
- Pass 2: Distribute remaining budget proportionally by Random Forest influence scores
- Normalize final allocations to sum exactly to total budget
- Split each channel budget equally across its campaign types

**Stage 4 — Forecasting & Uncertainty Modeling**
Generates 30-day conversion projections using Facebook Prophet for trend-aware time series forecasting. Wraps projections in Monte Carlo simulations to surface confidence intervals rather than false-precision point estimates.

---

## Results

| Channel | Allocated Budget | % of Total | Est. Conversions | Conversion Rate | CPA |
|---|---|---|---|---|---|
| Google Ads | $145,709.57 | 72.85% | 2,384 | 1.64% | $61.11 |
| Meta Ads | $28,149.60 | 14.07% | 3,998 | 14.20% | $7.04 |
| Microsoft Ads | $26,140.83 | 13.07% | 447 | 1.71% | $58.43 |

**Overall projections across 30 days:**
- Total estimated conversions: 6,829
- Overall conversion rate: 3.41%
- Projected ROI: 215%
- Total estimated revenue: $630,000

The key finding: Meta Ads received only 14% of the budget but generated 58% of the estimated conversions. The Random Forest influence scoring correctly identified this efficiency gap — which the naive equal-split approach would have obscured entirely.

---

## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3.9+ |
| ML & Statistics | scikit-learn (Random Forest), scipy (Monte Carlo) |
| Time Series | Prophet (fbprophet) |
| Data Processing | pandas, NumPy |
| Visualization | matplotlib, seaborn |

---

## Project Structure

```
ad-budget-optimizer/
│
├── data/
│   ├── googleads-performance.csv
│   ├── metaads-performance.csv
│   ├── microsoftads-performance.csv
│   └── website-landings.csv
│
├── notebooks/
│   └── analysis.ipynb            # Full walkthrough with visualizations
│
├── src/
│   ├── preprocess.py             # Data cleaning and merging pipeline
│   ├── features.py               # KPI computation and feature engineering
│   ├── model.py                  # Random Forest influence scoring
│   ├── allocate.py               # Constrained budget allocation algorithm
│   ├── forecast.py               # Prophet + Monte Carlo projection engine
│   └── visualize.py              # Chart generation
│
├── outputs/
│   ├── channel_allocation.png
│   ├── campaign_allocation.png
│   ├── daily_projections.png
│   └── budget_vs_conversions.png
│
├── requirements.txt
└── README.md
```

---

## Setup & Usage

**1. Clone the repository**
```bash
git clone https://github.com/yourusername/ad-budget-optimizer.git
cd ad-budget-optimizer
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Add your data**

Place your CSV files in the `data/` directory. Expected columns:

| File | Required Columns |
|---|---|
| googleads-performance.csv | Date, Campaign, Impressions, Clicks, Cost, Conversions, Revenue |
| metaads-performance.csv | Date, Campaign, Impressions, Clicks, Cost, Conversions, Revenue |
| microsoftads-performance.csv | Date, Campaign, Impressions, Clicks, Cost, Conversions, Revenue |
| website-landings.csv | Date, User_ID, Channel, Is Converted |

**4. Set your budget and run**
```python
from src.allocate import allocate_budget
from src.preprocess import load_and_merge

# Load data
channel_data, campaign_data = load_and_merge('data/')

# Run allocation
total_budget = 200000  # modify as needed
channel_allocation, campaign_allocation = allocate_budget(
    total_budget=total_budget,
    channel_data=channel_data,
    campaign_data=campaign_data
)

print(channel_allocation)
```

Or run the full notebook:
```bash
jupyter notebook notebooks/analysis.ipynb
```

---

## Key Design Decisions

**Why Random Forest for influence scoring, not a simpler model?**
Linear regression maps spend → conversions assuming a straight-line relationship. In practice, channels have diminishing returns and the relationship isn't monotonic. Random Forest handles non-linearity without requiring feature transformations, and the feature importance scores give interpretable channel influence weights that feed directly into the allocation step.

**Why Monte Carlo simulation on top of Prophet?**
Prophet gives a single forecast line. In ad performance, that false precision is dangerous — actual daily performance varies significantly. Monte Carlo wraps the Prophet output in 1,000 simulated scenarios to give a realistic confidence band for the 30-day projection, making the output actually useful for planning rather than just impressive-looking.

**Why equal splits within each channel's campaign types?**
With limited historical data at the campaign level, performance-weighted splitting within channels risks overfitting to short-term variance. Equal splitting within channels is the conservative, defensible starting point — the recommendation in the analysis is to shift to performance-weighted splits after 2 weeks of live data accumulate.

---

## Assumptions & Limitations

- Conversion rates are assumed to scale linearly with budget changes — diminishing returns are not modeled
- Channels are treated as independent — cross-channel attribution and cannibalization effects are not accounted for
- Historical performance is assumed to be representative of the forecast period — seasonal shifts will affect accuracy
- Market stability is assumed — the model does not adjust for competitor activity or platform algorithm changes

---

## requirements.txt

```
pandas==1.3.3
numpy==1.21.2
matplotlib==3.4.3
seaborn==0.11.2
scipy==1.7.1
scikit-learn==0.24.2
statsmodels==0.12.2
fbprophet==0.7.1
jupyter==1.0.0
```

---

## Acknowledgements

Built as a submission for the **NetElixir AIgnition Hackathon 2024** — an national AI competition focused on applied machine learning for e-commerce and digital marketing problems. Placed **Top 10** out of all national submissions.
