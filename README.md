# Spotprice: Probabilistic Energy Price Forecasting

Forecast day-ahead electricity prices as full predictive distributions, not point estimates, using quantile regression and conformal prediction. Evaluated with pinball loss and calibration coverage.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Electricity prices spike and even go negative, so traders and operators need ranges rather than one number.

| | |
|---|---|
| **Input** | Load, generation and calendar forecasts |
| **Output** | day-ahead price quantiles for each hour |
| **Category** | Time Series |
| **Difficulty** | Expert |

## Planned work

1. **Assemble**
2. **Baselines**
3. **Quantile models**
4. **Conformal calibration**
5. **Backtest**

The end product: a dashboard with fan charts and coverage history.

## Data

ENTSO-E Transparency Platform (free account and token), EIA open data and a public electricity demand set.

- <https://transparency.entsoe.eu/>
- <https://www.eia.gov/opendata/>
- <https://huggingface.co/datasets/EDS-lab/electricity-demand>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd spotprice-probabilistic-energy-price-forecasting
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, entsoe-py, LightGBM, MAPIE, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
