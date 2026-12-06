---
title: "Recency Biased Causal Attention for Time-series Forecasting"
collection: publications
permalink: /publication/2026-05-01-powerformer
featured: true
order: 3
thumbnail: /images/publications/powerformer.png
excerpt: "Introduces a recency-biased causal attention mechanism that reweights Transformer attention with a smooth heavy-tailed decay — strengthens temporally local dependencies and achieves competitive or superior performance on time-series forecasting benchmarks."
date: 2026-05-01
venue: "<i>AISTATS</i> 2026"
journal: "AISTATS 2026"
authors: "K. Hegazy, M. W. Mahoney, N. B. Erichson"
citation: "K. Hegazy, M. W. Mahoney, N. B. Erichson. (2026). &quot;Recency Biased Causal Attention for Time-series Forecasting.&quot; <i>AISTATS</i>."
paperurl: "https://virtual.aistats.org/virtual/2026/poster/13795"
arxivurl: "https://arxiv.org/abs/2502.06151"
codeurl: ""
blogurl: ""
---
A simple mechanism that introduces recency bias into Transformer attention by reweighting scores with a smooth heavy-tailed decay.

- Strengthens local temporal dependencies without sacrificing longer-range flexibility.
- Aligns Transformer attention more closely with the read–ignore–write operations of RNNs.
- Achieves competitive or superior performance on challenging time-series forecasting benchmarks.
