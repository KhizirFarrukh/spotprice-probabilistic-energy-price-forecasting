# Plan: Spotprice (Probabilistic Energy Price Forecasting)

## Objective

**Given:** Load, generation and calendar forecasts.

**Produce:** day-ahead price quantiles for each hour.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a dashboard with fan charts and coverage history.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: ENTSO-E Transparency Platform (free account and token), EIA open data and a public electricity demand set.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Assemble

Align time zones and daylight saving, keeping only information known before the auction.

### Phase 2: Baselines

Same hour last week.

### Phase 3: Quantile models

Linear quantile and gradient boosting.

### Phase 4: Conformal calibration

Adaptive conformal intervals.

### Phase 5: Backtest

Rolling daily over more than a year.

### Phase 6: Package and write up

- Build the deliverable: a dashboard with fan charts and coverage history.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Seasonal naive, linear quantile regression, quantile LightGBM, conformalised variant.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Pinball loss, interval coverage and width.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Regime changes break coverage | Adaptive methods and coverage monitoring |
| Using actuals in place of forecasts | Enforce a publication-time cut-off |

## Tools

Python, entsoe-py, LightGBM, MAPIE, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Assemble
- [ ] Phase 2: Baselines
- [ ] Phase 3: Quantile models
- [ ] Phase 4: Conformal calibration
- [ ] Phase 5: Backtest
- [ ] Phase 6: Package and write up
