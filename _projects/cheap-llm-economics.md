---
title: "Cheap LLM Economics"
excerpt: "Can a much cheaper model be made more capable through better workflow design? A benchmark on financial reasoning."
date: 2026-08-24
header:
  teaser: /assets/projects/cheap-llm-economics/teaser.jpg
  teaser_alt: "Chart of accuracy against cost: Luna in an agentic workflow reaches 94% at about a fifth of the cost of the larger model Sol"
topic: "Language Models"
featured: true
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/cheap-llm-economics
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7497533299150622720/
---

**You would not use your most senior and expensive employee for every task. Why do it with AI?**

{% include carousel.html titles="The economics of a cheaper LLM|What financial reasoning looks like|What makes a financial reasoning task difficult?|How do you improve an LLM after it makes a mistake?|An agentic workflow designed around the failures" %}

In most organisations, work is divided, responsibilities are made clear, and more expensive expertise is used where it adds value.

AI systems can increasingly be designed the same way.

OpenAI recently cut the price of GPT-5.6 Luna by 80%, explicitly positioning it as a much more cost-effective option for high-volume work.

That changes the economics. The question is no longer only which model gives the best quality for the price, but whether a much cheaper model can be made more capable through better workflow design.

I tested this using a dataset for numerical reasoning over financial data (link to the repository above).

- A set of more complex questions was selected based on reasoning steps, context size, numerical information and evidence complexity.
- The cheaper Luna and more expensive Sol models were tested at different reasoning levels.
- The mistakes were then inspected to understand where the reasoning was breaking down. Several came from interpreting the metric, selecting the right evidence or setting up the calculation, rather than from arithmetic alone.
- An agentic workflow was designed around those failure points: one agent interprets the problem and evidence, another solves it, and a third independently checks the answer.

**The cheaper model, when used in a structured workflow, outperformed the more expensive model while still costing only a fraction as much.**

The implication is not that organisations should always choose the cheaper model. It is that model selection is only one part of AI economics. The way work is structured around the model can materially change the cost-performance trade-off.

**How are you deciding when to use the strongest model, and when to make a cheaper one work harder?**

## References

- [OpenAI: GPT-5.6 Luna pricing update](https://openai.com/index/advancing-the-price-performance-frontier-with-gpt-5-6/)
- [FinQA: the financial reasoning benchmark used for the evaluation](https://arxiv.org/abs/2109.00122)
