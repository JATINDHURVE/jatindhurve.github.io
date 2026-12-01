---
layout: page
title: "Indian F&O Paper Trading Engine"
description: "A deterministic paper-trading engine for Indian index options and futures that fills at the bid/ask and charges what a contract note would: STT, exchange, SEBI, stamp duty and GST, dated by trade date."
importance: 3
category: derivatives and tools
github: https://github.com/JATINDHURVE/india-fno-paper-trading
---

Paper results that fill at the last price and ignore charges look much better than real trading. This engine fills where a real order would and charges what a contract note would on that date.

- Bid/ask fills, stale-quote guard, one fill per order, MIS square-off, expiry settlement with exercise STT.
- Dated charge tables for every STT change, NSE and BSE exchange charges, SEBI fee, stamp duty and GST.
- On the days I reconciled, charges matched my broker's contract notes to within Rs 1. 35 tests; standard library only.

**Methods:** event-driven order handling, average-cost positions, deterministic replay.

[View the code on GitHub](https://github.com/JATINDHURVE/india-fno-paper-trading)
