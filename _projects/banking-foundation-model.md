---
title: "Banking Foundation Model"
excerpt: "What building a banking foundation model entails: dataset checks, pretraining, fine tuning and benchmarking."
date: 2026-09-07
header:
  teaser: /assets/projects/banking-foundation-model/teaser.jpg
  teaser_alt: "Slide on preparing a banking foundation model: check the data are fit for purpose, then pretrain on customer behaviour"
topic: "AI in Banking"
featured: true
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/banking-foundation-model
  - label: "LinkedIn post"
    url: https://www.linkedin.com/posts/dimitris-dais_what-preparing-a-banking-foundation-model-ugcPost-7502493342904061953-aEjd/
---

**Building a foundation model for banking sounds interesting. But what does it actually entail?**

{% include carousel.html titles="What preparing a banking foundation model entails|What makes customer history fit for purpose|Evaluating whether customer history is useful for sequence learning|From pretraining to fine tuning|Comparing different modelling strategies|What the experiment showed" %}

To explore the process at a smaller scale, I experimented with public synthetic transaction data and trained a small foundation model using a hierarchical Transformer.

I have made the implementation available (link above), including a Google Colab notebook that can be run without needing a GPU of your own.

**1) Start with the data**

Millions of transactions do not automatically give you a foundation model problem. Check whether customer histories contain useful information beyond the current transaction and simple summaries.

For example, if payments to new beneficiaries outside the EU are always labelled fraudulent in the data, a simple rule can identify that group without learning customer behaviour.

**2) Once the data are suitable, pretrain on customer histories**

Using masked self supervised pretraining, parts of the transaction history are hidden and the model learns to reconstruct them from surrounding events.

The aim is to learn reusable behavioural patterns before introducing a specific business task.

**3) Fine tune the pretrained model for a particular question**

Adapt the pretrained backbone to tasks such as predicting which transaction categories a customer will use or how active they will be over the next 30 days.

**4) Benchmark to isolate where the value comes from**

Compare against alternative approaches to understand what recent behaviour and engineered features already capture, whether sequence learning helps, and whether pretraining adds value beyond the architecture itself.

**The strategic case for a foundation model is reuse, not winning every individual benchmark.**

A conventional model may remain better for a particular well labelled task. The foundation model proposition becomes more interesting when the same behavioural representation can support many questions, potentially reducing the need to engineer a new set of features for each task.

**For which banking tasks do you see foundation models providing the most value?**

## References

- [IBM synthetic credit card transaction dataset](https://www.kaggle.com/datasets/ealtman2019/credit-card-transactions)
- [SynSEPA: SEPA Instant Payment Fraud Dataset](https://huggingface.co/datasets/EpiphanyTech/SynSEPA)
