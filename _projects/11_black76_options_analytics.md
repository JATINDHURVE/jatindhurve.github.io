---
layout: page
title: "Black-76 Options Analytics"
description: "A vectorised Black-76 engine that turns index option prices into a forward, implied volatility and Greeks for every strike, with a reliability flag on each value. Validated on 37M+ rows of 1-minute Nifty data."
importance: 1
category: derivatives and tools
github: https://github.com/JATINDHURVE/black76-options-analytics
---

The tested core of my option analytics pipeline: forward from put-call parity, implied volatility by Newton's method with a bisection safeguard, an out-of-the-money smile, and Greeks at the smile volatility.

- Validated on **37M+ rows** of 1-minute Nifty option data; ATM implied volatility tracks India VIX with **0.92** correlation.
- Flags stale, cheap, out-of-bounds and low-vega quotes so unreliable values are never used silently.
- Solves 200,000 options in about 0.3 seconds; 81 tests on synthetic chains.

**Methods:** Black-76, put-call parity, Newton-bisection solver, natural cubic spline smile.

[View the code on GitHub](https://github.com/JATINDHURVE/black76-options-analytics)
