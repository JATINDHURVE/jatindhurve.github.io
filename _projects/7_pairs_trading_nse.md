---
layout: page
title: "Statistical Pairs Trading on NSE Equities"
description: "A walk-forward Johansen cointegration study of NSE banking, energy and FMCG stocks, 2016–2026, tested against a bootstrap null. Result: −22.5% net of costs, and no selection survived multiple-testing correction."
importance: 3
category: trading research
github: https://github.com/JATINDHURVE/pairs-trading-nse
---

A walk-forward cointegration study across Indian banking, energy and FMCG stocks, with a block-bootstrap null that destroys cointegration by construction. **The result is negative.**

- 3,233 pair-windows tested, 140 pairs selected, 296 trades: +0.90% before costs, **−22.5% after costs**.
- Synthetic pairs with no cointegration passed the Johansen test _more_ often than real data (13.1% vs 11.2%), so the selection step was finding noise.
- No selection survived Benjamini-Hochberg multiple-testing correction.
- Rebuilding my first version uncovered and fixed an inverted hedge ratio, a double log transform and a stationarity filter that never ran.

**Methods:** Johansen trace test, Engle-Granger ADF, AR(1) half-life, block bootstrap, Benjamini-Hochberg/Yekutieli, 30 unit tests.

[View the code on GitHub](https://github.com/JATINDHURVE/pairs-trading-nse)
