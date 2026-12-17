---
layout: default
title: "DoubleFree: Exploiting Exploration History for Rollout-Free Multi-Task LLMs Training"
permalink: /papers/doublefree/
description: "DoubleFree reuses the trajectories collected during domain RL for rollout-free, online-teacher-free multi-task consolidation, cutting GPU-hours by 81-90%. By Min Cai and co-authors, ICLR 2027."
citation_title: "DoubleFree: Exploiting Exploration History for Rollout-Free Multi-Task LLMs Training"
citation_authors:
  - "Yingping Wang"
  - "Min Cai"
  - "Chenyu Yuan"
  - "Xi Ye"
  - "Zhijiang Guo"
  - "Jiayi Huang"
citation_date: "2026/10/25"
citation_conference: "ICLR 2027"
citation_pdf_url: "https://arxiv.org/pdf/2610.34272"
---

# DoubleFree: Exploiting Exploration History for Rollout-Free Multi-Task LLMs Training

**ICLR 2027** · [arXiv:2610.34272](https://arxiv.org/abs/2610.34272)

DoubleFree reuses the trajectories collected while training domain specialists with RL to consolidate them into one multi-task model, with no new student rollouts and no online teachers. Across math, code, and instruction following, it speeds up consolidation 2.99-5.75x and cuts GPU-hours by 80.9-90.1% while keeping multi-domain performance comparable.

Authors: Yingping Wang, Min Cai, Chenyu Yuan, Xi Ye, Zhijiang Guo, Jiayi Huang.

[Back to Min Cai's homepage](/)
