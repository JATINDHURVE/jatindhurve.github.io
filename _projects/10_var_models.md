---
layout: page
title: "Market Risk: Multi-Method Value at Risk"
description: "Frankfurt School group project: one-day 95% VaR for a multi-currency portfolio of stocks, bonds and options, six ways, with binomial, Kupiec and Christoffersen backtests. Rebuilt as a tested Python package."
importance: 3
category: portfolio and risk
github: https://github.com/JATINDHURVE/market-risk-var-models
---

Group project in _Market Risk Modelling_ at Frankfurt School (spring 2024), rebuilt as a tested Python package on synthetic data.

- Portfolio: 55 risk factors across equities, zero-coupon bonds and options in 8 currencies, valued at EUR 917,320.
- One-day 95% VaR by historical simulation, delta-normal, Monte Carlo with a Student-t copula, ARMA-GARCH and ARMA-GARCH-EVT.
- Over 1,500 days, historical simulation (92 exceedances) and the copula Monte Carlo (91) passed the 59–92 band; delta-normal was too conservative (50) and ARMA-GARCH far too aggressive (198), much improved by EVT (98).

**Methods:** full revaluation, AIC-selected marginals, t copula, PCA bucketing, Cramér-von Mises tests, peaks-over-threshold EVT.

[View the code on GitHub](https://github.com/JATINDHURVE/market-risk-var-models)
