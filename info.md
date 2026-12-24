# Probabilistic Energy Price Forecasting

**Project name:** Spotprice
**Category:** Time Series
**Difficulty:** Expert

## Overview

Forecast day-ahead electricity prices as full predictive distributions, not point estimates, using quantile regression and conformal prediction. Evaluated with pinball loss and calibration coverage.

## Motivation

Electricity prices spike and even go negative, so traders and operators need ranges rather than one number.

## Problem definition

- **Input:** Load, generation and calendar forecasts
- **Output:** day-ahead price quantiles for each hour

## Data

ENTSO-E Transparency Platform (free account and token), EIA open data and a public electricity demand set.

- <https://transparency.entsoe.eu/>
- <https://www.eia.gov/opendata/>
- <https://huggingface.co/datasets/EDS-lab/electricity-demand>

## Approach

- **Assemble:** Align time zones and daylight saving, keeping only information known before the auction.
- **Baselines:** Same hour last week.
- **Quantile models:** Linear quantile and gradient boosting.
- **Conformal calibration:** Adaptive conformal intervals.
- **Backtest:** Rolling daily over more than a year.

**Models compared:** Seasonal naive, linear quantile regression, quantile LightGBM, conformalised variant.

## How success is measured

Pinball loss, interval coverage and width.

## Challenges

- Regime changes break coverage.
- Using actuals in place of forecasts.

## Deliverable

A dashboard with fan charts and coverage history.

## Technology

Python, entsoe-py, LightGBM, MAPIE, Streamlit

## Possible extensions

- Battery charge-discharge simulation using the forecasts.
