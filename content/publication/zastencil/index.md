---
title: "ZAStencil: Cost-Guided Stencil Mapping on Arm SME2"
authors:
  - Fan Zhang
  - Chunwei Xia
  - Vasilios Kelefouras
  - Chenxi Wang
  - Zheng Wang
author_notes: ["", "Corresponding author", "", "", ""]
date: 2026-12-01
publication_types: [paper-conference]
publication: "Accepted at the 32nd ACM SIGPLAN Symposium on Principles and Practice of Parallel Programming (PPoPP 2027)"
publication_short: "PPoPP 2027 (accepted)"
featured: true
summary: "PPoPP 2027 (CCF A). ZAStencil selects a mapping for each stencil on Arm SME2 and runs up to 6.9× faster than hand-optimised NEON code on an Apple M4 Max."
abstract: |
  ZAStencil is a cost-guided stencil library for Arm SME2. It models useful arithmetic, data layout transformations and memory access to select a Direct-MLA, Outer-Product or Hybrid mapping. Each mapping uses a schedule tailored to its accumulator layout and access pattern. On an Apple M4 Max, ZAStencil achieves speedups of up to 6.9× over hand-optimised NEON code, 4.8× over HStencil and 3.3× over SMEStencil.
---
