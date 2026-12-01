---
layout: page
title: "FX Dual Currency Deposit Pricer"
description: "Frankfurt School group project: pricing a 6-month EUR-USD dual currency deposit with Garman-Kohlhagen and a volatility smile, with strike, rate and margin solvers, delta hedge and early unwind."
importance: 2
category: derivatives and tools
github: https://github.com/JATINDHURVE/fx-dual-currency-deposit-pricer
---

Group project in _FX Options and Structured Products_ at Frankfurt School (2025), rebuilt and extended.

- A 10M EUR, 6-month deposit at strike 1.17 earns **4.69% a year** against −0.20% on a plain EUR deposit.
- Pricing every strike at ATM volatility overstates the client rate by up to 0.35 percentage points, because the negative risk reversal makes EUR calls cheaper.
- Includes solvers for strike, enhanced rate and sales margin, the bank's delta hedge, and the value of unwinding after 3 months.

**Methods:** Garman-Kohlhagen, delta-based smile from ATM, risk reversal and butterfly quotes, root finding.

[View the code on GitHub](https://github.com/JATINDHURVE/fx-dual-currency-deposit-pricer)
