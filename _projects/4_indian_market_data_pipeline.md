---
layout: page
title: Indian Market Data Pipeline (ICICI Breeze API)
description: "A data pipeline that downloads historical Indian market data (spot indices and stocks, index futures, and Nifty/Bank Nifty index options) from the ICICI Direct Breeze API at 1-minute resolution, stored as Parquet for research and backtesting. Downloaders resume after interruptions, respect API rate limits, and handle network failures so large multi-year datasets stay complete and uncorrupted. Contract details and expiry dates are verified against the API rather than assumed. Methods: Python, pandas, PyArrow, REST API integration."
importance: 4
category: derivatives and tools
github: https://github.com/JATINDHURVE/Indian-market-data-pipeline
---

A data pipeline that downloads historical Indian market data (spot indices and stocks, index futures, and Nifty/Bank Nifty index options) from the ICICI Direct Breeze API at 1-minute resolution, stored as Parquet for research and backtesting. Downloaders resume after interruptions, respect API rate limits, and handle network failures so large multi-year datasets stay complete and uncorrupted. Contract details and expiry dates are verified against the API rather than assumed.

**Methods:** Python, pandas, PyArrow, REST API integration.

[View the code on GitHub](https://github.com/JATINDHURVE/Indian-market-data-pipeline)
