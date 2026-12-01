---
layout: page
title: "Forecasting Nifty's Weekly Range"
description: "Rolling GJR-GARCH forecasts of the Nifty 50 weekly range on 15 years of daily data. The forecast beat India VIX, but the price bands were miscalibrated, and the cause was diagnosed as a pure scale error."
importance: 2
category: trading research
github: https://github.com/JATINDHURVE/nifty-volatility-forecast
---

Can the weekly trading range of the Nifty 50 be forecast, and are the resulting price bands calibrated?

- The rolling GJR-GARCH forecast beat a naive baseline and India VIX (MAE 4.19 vs 4.67, with far less bias).
- A better forecast still gave **no ability to time the volatility premium** (lift −0.16 percentage points).
- The bands contained the weekly range 71.6% of the time against 78.9% expected. Standardised residuals showed a pure scale error: forecasts about 24% too small. Rescaling restores 79.6%.

**Methods:** GJR-GARCH, variance risk premium measurement, calibration diagnostics.

[View the code on GitHub](https://github.com/JATINDHURVE/nifty-volatility-forecast)
