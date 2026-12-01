---
title: "🎉 SP500Vol-Bench accepted at AAAI 2027"
summary: "Our paper examines how much the text of an SEC filing adds to volatility forecasts once the model already knows which firm filed it."
date: 2026-12-01
authors: ["Chunwei Xia"]
tags: [Publication, AAAI, Volatility Forecasting]
---

Our paper **SP500Vol-Bench: A Point-in-Time Benchmark and Identity-Controlled Audit of Disclosure-Based Volatility Forecasting** has been accepted at the AAAI Conference on Artificial Intelligence (AAAI 2027).

## Paper details

**Authors** — Kun Zhang and Chunwei Xia

## About the work

We linked 144,129 SEC filings from S&P 500 companies to subsequent realised volatility over 2010–2025. The benchmark uses the index membership at the time of each filing, so companies that later left the index are included.

How much does the wording of a filing add once the model knows which firm filed it? A reference model using firm identity alone reproduced the apparent gain from text in four of six comparisons across disclosure channels and forecast horizons. None of the challengers beat the standalone price-based HAR-RV model in 180 comparisons. For 8-K filings, a prompted language model did retain a small advantage over the firm-identity reference, reducing forecast loss by **0.2–0.5%**.

[Paper on OpenReview](https://openreview.net/forum?id=EqNv9o6AYY) · [Download PDF](https://openreview.net/pdf?id=EqNv9o6AYY)
