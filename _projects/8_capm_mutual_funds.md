---
layout: page
title: "CAPM Portfolio Optimisation of Indian Mutual Funds"
description: "CAPM-based vs historical mean-variance optimisation of eight Indian equity funds, Q1 2019–Q3 2025, with Sayali Patil. The best portfolio grew ₹10 lakh to ₹40.4 lakh (23.0% a year), but equal weighting came within 1.3 points."
importance: 1
category: portfolio and risk
github: https://github.com/JATINDHURVE/capm-mutual-fund-portfolio-optimization
---

Quarterly portfolio construction across eight Indian large-, mid- and small-cap funds, comparing CAPM-based mean-variance optimisation with historical means, risk parity, equal weighting and the Nifty indices. Fund selection by **Sayali Patil**; quantitative modelling, optimisation and backtesting by me.

- Best portfolio (CAPM, aggressive): **₹10 lakh → ₹40.4 lakh, 23.0% a year, Sharpe 0.84**.
- CAPM and historical-mean optimisation finished level; equal weighting returned 21.7% a year.
- Rebuilt on free public data (AMFI, Yahoo Finance, FRED). The rebuild reproduces the original results to the rupee and fixes six issues, including a units mismatch in the CAPM formula.

**Methods:** CAPM betas, mean-variance optimisation (SLSQP), equal risk contribution, 71-month rolling windows, quarterly rebalancing.

[View the code on GitHub](https://github.com/JATINDHURVE/capm-mutual-fund-portfolio-optimization)
