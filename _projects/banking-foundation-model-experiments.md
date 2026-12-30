---
title: "Banking Foundation Model Experiments"
excerpt: "An empirical exploration of how pretrained models can support the prediction and modelling of banking customer behaviour."
date: 2026-12-28
header:
  teaser: /assets/projects/banking-foundation-model-experiments/teaser.jpg
  teaser_alt: "Diagram of a foundation model supporting new product prediction, transaction count, first-time behaviour and future activity simulation"
topic: "AI in Banking"
featured: true
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/banking-foundation-model-experiments
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7543298223780601856/
  - label: "Medium article"
    url: https://medium.com/@dimitrisdais/what-do-foundation-models-add-to-banking-analytics-bf66b2a1a56d
---

**Where do banking foundation models actually add value?**

![Salary, shopping, transfer and payment events feed a foundation model, which supports new product prediction, transaction count, first-time behaviour and future activity simulation](/assets/projects/banking-foundation-model-experiments/overview.webp)

Banks such as Revolut and Nubank are publishing research on foundation models that learn from historical customer events and can be adapted to multiple banking applications.

But how much of the knowledge learned from customer histories can actually be reused? Does pretraining help when task-specific labels are scarce? And can these models bring additional value to the machine learning approaches already used in banking?

To explore these questions, I conducted a series of experiments using EventGPT, an open-weights banking foundation model developed by Denis Burakov, a public dataset of approximately 100,000 banking customers, and an NVIDIA DGX Spark.

Three observations stood out:

- **Label efficiency:** with 10% of the training labels, pretraining improved product prediction performance (average precision) by approximately 45% compared with the same transformer trained from scratch. With all training labels, this advantage became much smaller.
- **Zero-shot prediction:** without task-specific training, the pretrained model was better than simple statistical approaches at identifying customers likely to exhibit new transaction behaviour.
- **Comparison with conventional ML:** gradient boosting remained highly competitive. Combining approaches showed some benefits, although not all of them could be attributed to pretraining.

These observations resonate with recent research by Denis Burakov on credit default prediction and by Carlos Relvas and Gustavo Bernardo on financial event modelling.

Perhaps the most interesting question is not whether foundation models can replace conventional machine learning, but whether they can expand what banking data science teams can achieve.

I have made the implementation, experimental results and research report available on GitHub, together with an article exploring the methodology and findings (links above).

**For those working on banking foundation models, where do you see the biggest opportunities beyond what existing analytical models can already achieve?**

And as a sidenote: **if one person, with publicly available data and relatively modest computing resources, can conduct this level of experimentation in a few days, what could a small, well-equipped team within a bank achieve?**

## References

- [D. Burakov, EventGPT: Next-Event Pretraining on Banking Customer Histories](https://arxiv.org/abs/2611.03302)
- [D. Burakov, Do we need foundation models for event modeling? Evidence from logistic regression (LinkedIn post)](https://www.linkedin.com/posts/denisburakov_do-we-need-foundations-models-for-event-modeling-ugcPost-7541186192524939264-2ovp/)
- [C. E. M. Relvas, G. di G. Bernardo, How Much Do Foundation Models Add to Gradient Boosting on Financial Event Sequences?](https://arxiv.org/abs/2611.18914)
- [D. Mollaev et al., Multimodal Banking Dataset: Understanding Client Needs through Event Sequences](https://arxiv.org/abs/2409.17587)
- [PRAGMA (Revolut)](https://arxiv.org/abs/2604.08649)
- [nuFormer (Nubank)](https://arxiv.org/abs/2507.23267)
