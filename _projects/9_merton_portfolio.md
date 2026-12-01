---
layout: page
title: "Merton's Optimal Portfolio on Dow Jones Stocks"
description: "Merton's continuous-time optimal portfolio, Markowitz and Bayesian Merton on the 29 Dow Jones stocks of January 2010, tested 2010–2024. With hindsight it beat buy and hold on every stock; without it, on 11 of 29."
importance: 2
category: portfolio and risk
github: https://github.com/JATINDHURVE/merton-optimal-portfolio-dow-jones
---

Coursework for _Portfolio Optimization in Continuous Time_ at Frankfurt School, rebuilt to remove look-ahead and survivorship bias.

- With drift estimated **in hindsight**, Merton's portfolio beat buy and hold on 29 of 29 stocks.
- With drift estimated **out of sample** (2005–2009), it beat buy and hold on 11 of 29, with a median outcome equal to buy and hold.
- The daily hedge replicates Merton's formula only when volatility is right: a median gap of −1.3% with realised volatility vs +24% with crisis-era estimates.

**Methods:** likelihood-ratio (Merton) portfolio, discrete hedging, Bayesian Merton in closed form, Markowitz mean-variance weights.

[View the code on GitHub](https://github.com/JATINDHURVE/merton-optimal-portfolio-dow-jones)
