---
title: "A Summary Can Preserve 90% of the Meaning and Still Remove the 10% That Matters"
excerpt: "Similarity can tell you whether the text still looks familiar. It cannot tell you whether the application still works."
date: 2026-08-03
header:
  teaser: /assets/stories/a-summary-can-lose-the-10-percent-that-matters/teaser.jpg
  teaser_alt: "Charts comparing Jaccard, ROUGE-L and BERTScore similarity with question-answering accuracy at three compression levels"
categories: ["Language Models"]
toc: false
tags:
  - summarization
  - llm-evaluation
  - context-compression
links:
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7489926288317583360/
---

**A summary can preserve 90% of the meaning and still remove the 10% that matters.**

![Similarity metrics against question-answering accuracy at 20%, 40% and 60% compression: Jaccard falls from 97% to 64%, ROUGE-L F1 from 51% to 30% and BERTScore F1 from 84% to 75%, while GPT-5 accuracy only moves from 93% to 88%](/assets/stories/a-summary-can-lose-the-10-percent-that-matters/visual.webp)

The text still looks similar, but the application no longer performs the same.

Text reduction is often evaluated using metrics such as ROUGE, BERTScore or semantic similarity. These are useful because they are standardised and easy to apply at scale.

But they measure the relationship between two texts, not whether the information required by the application was preserved.

A single omitted number, condition or exception may barely affect the similarity score while removing the only evidence needed for the correct answer.

I tested this using the [prompt-compression prototype](/projects/compute-efficiency/) I shared the week before. The context was compressed before the expensive LLM call, then evaluated using both similarity metrics and downstream question-answering accuracy.

**The compressed context receives the same similarity score regardless of which model uses it, while question-answering accuracy varies with the model’s ability to recover the relevant evidence.**

A stronger model could recover more from sparse evidence, while a smaller model needed the relevant information to remain more explicit.

**A metric is useful only when it reflects the failure that matters to the use case.**

Similarity can tell you whether the text still looks familiar. It cannot tell you whether the application still works.

## References

- [Question answering as a metric for the content quality of a summary](https://aclanthology.org/2021.tacl-1.47/)
- [Question answering as a metric for news article summarization](https://aclanthology.org/N19-1395/)
- [Repository with the similarity-metric calculations](https://github.com/dimitrisdais/compute-efficiency)
