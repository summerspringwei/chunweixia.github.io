---
title: "🎉 ZAStencil accepted at PPoPP 2027"
summary: "Our paper on choosing stencil mappings for Arm SME2 has been accepted at PPoPP 2027."
date: 2026-12-01
authors: ["Chunwei Xia"]
tags: [Publication, PPoPP, Arm SME2]
---

Our paper **ZAStencil: Cost-Guided Stencil Mapping on Arm SME2** has been accepted at the ACM SIGPLAN Symposium on Principles and Practice of Parallel Programming (PPoPP 2027).

## Paper details

- Fan Zhang, University of Leeds
- Chunwei Xia, University of Leeds (corresponding author)
- Vasilios Kelefouras, University of Plymouth
- Chenxi Wang, Institute of Computing Technology, University of Chinese Academy of Sciences
- Zheng Wang, University of Leeds

## About the work

In a stencil computation, each output depends on a neighbourhood of input values. On Arm SME2, outer-product instructions offer high peak throughput, but a sparse stencil can leave much of that arithmetic unused. For some shapes, direct vector multiply-accumulate instructions also avoid the cost of rearranging the input data.

ZAStencil uses a cost model to choose among Direct-MLA, Outer-Product and Hybrid mappings for each stencil shape, radius and working-set size. On an Apple M4 Max, it achieved speedups of up to **6.9× over hand-optimised NEON code**, **4.8× over HStencil** and **3.3× over SMEStencil**.

[View publication]({{< relref "/publication/zastencil" >}}) · [PPoPP 2027](https://ppopp27.sigplan.org/)
