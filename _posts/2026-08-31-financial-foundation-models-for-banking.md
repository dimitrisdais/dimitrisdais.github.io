---
title: "Financial Foundation Models for Banking"
excerpt: "What if a bank had a model that had already learned the patterns of banking behaviour before it was asked to solve a specific problem?"
date: 2026-08-31
header:
  teaser: /assets/stories/financial-foundation-models-for-banking/teaser.jpg
  teaser_alt: "Diagram of banking activity feeding one foundation model that serves fraud detection, credit risk, recommendations and recurring payments"
categories: ["AI in Banking"]
toc: false
tags:
  - foundation-models
  - fraud-detection
  - credit-risk
links:
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7500069945951551488/
---

**What if a bank had a model that had already learned the patterns of banking behaviour before it was asked to solve a specific problem?**

{% include carousel.html titles="What if AI could learn banking behaviour?|What does the model actually see?|How does the model learn?|Use case 1: fraud detection|Use case 2: credit risk|Use case 3: recommendations" %}

This is the idea behind a foundation model for banking. In simple terms, it is the banking equivalent of a model like ChatGPT or Claude: trained broadly on banking data so what it learns can be reused across many tasks, then specialised for a specific use case.

**Think of the foundation model as a broad banking expert that can then be specialised for a particular task.**

This is the direction Revolut has taken with PRAGMA, a family of foundation models for banking event sequences developed in collaboration with NVIDIA.

The models learn from transactions, app interactions, trading activity and communications, together with customer context, using a pre-training dataset of 26 million user records, 24 billion events and a 25-month training window.

Once that broad foundation has been trained, it can be specialised for different downstream tasks. Early deployments of PRAGMA on historical data have indicated major performance gains over legacy baselines:

- **Credit Risk Accuracy**: 2.3x higher accuracy at identifying credit default risk.
- **Fraud Prevention**: 65% more fraud cases caught, with 17% greater precision in alerts.
- **Product recommendations**: 41% more relevant product recommendations across retail and business accounts.

**The broader questions are**:

- **Could financial foundation models become a common intelligence layer across banking?**
- **Or will the data, infrastructure and governance requirements keep this approach practical only for certain institutions?**

## References

- [NVIDIA: Revolut case study with technical benchmark results](https://www.nvidia.com/en-us/case-studies/revolut/)
- [Revolut: Launch of a dedicated AI research division](https://www.revolut.com/en-AU/news/revolut_announces_launch_of_dedicated_ai_research_division_revolut_research/)
- [Paper: PRAGMA, Revolut Foundation Model](https://arxiv.org/abs/2604.08649)
