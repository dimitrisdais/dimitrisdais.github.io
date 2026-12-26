---
title: "Compute Efficiency Benchmark"
excerpt: "Benchmarking GenAI compute efficiency through context compression and model selection."
date: 2026-07-27
header:
  teaser: /assets/projects/compute-efficiency/teaser.jpg
  teaser_alt: "Chart of accuracy against normalized cost for GPT-5, GPT-5 mini and GPT-5 nano at different levels of context reduction"
topic: "Language Models"
featured: true
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/compute-efficiency
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7487386456131317760/
---

**The illusion of limitless AI compute is ending.**

![A conversation before and after local context compression, with low-value words removed](/assets/projects/compute-efficiency/visual.webp)

Early GenAI adoption focused mainly on what the technology could do. Token consumption and inference cost received less attention.

Now the bill is arriving. Uber reportedly consumed its entire 2026 AI coding-tools budget in four months, while its COO questioned whether the increased spend was translating into more useful features.

**Without measuring performance, teams default to the largest setup: the largest model, the largest context and the highest reasoning effort.**

Model selection is only part of the equation. Context engineering also means controlling what is sent to the expensive model call in the first place.

In this prototype, we tested one way to do this: context compression using Microsoft’s LLMLingua-2. It selectively condenses the document context while preserving the information needed for the task. The preprocessing runs locally on standard CPU infrastructure, reducing token consumption before the expensive LLM call is made.

- **Compute cost is controllable.** GPT-5 maintained performance at 20% context reduction and declined moderately at 40% to 60%, while smaller models lost accuracy more quickly.
- **Model choice dominated cost.** GPT-5 mini achieved accuracy close to GPT-5 at roughly one-fifth of the cost, while GPT-5 cost approximately 25 times as much as GPT-5 nano.
- **Small accuracy gains required disproportionately more compute**, making the choice of model and configuration a strategic rather than purely technical decision.

The specific models will change, but the principle remains the same: benchmarks should reflect the actual use case and its business requirements, rather than generic model scores alone.

**Measure the use case first. Then select the right technology for the task.**

You can find the repository with the implementation above.

## References

- [LLMLingua-2: the prompt compression paper by Microsoft](https://arxiv.org/abs/2403.12968)
