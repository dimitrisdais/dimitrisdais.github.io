---
title: "Evaluate the Summary Against the Decision"
excerpt: "A summary may still look close to the source while losing the one number, condition or exception that matters."
date: 2026-08-10
header:
  teaser: /assets/stories/evaluate-the-summary-against-the-decision/teaser.jpg
  teaser_alt: "Slide on question coverage: can the summary still answer the questions that matter?"
categories: ["Language Models"]
toc: false
tags:
  - summarization
  - llm-evaluation
  - finance
links:
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7492474953620160512/
---

**If a summary is going to support a decision, it should be evaluated against that decision, not just by how much of the original text it preserves.**

{% include carousel.html titles="Question coverage|Numerical integrity|Claim grounding and traceability|Context, downside and conditions|Decision fidelity" %}

A summary may still look close to the source while losing the one number, condition or exception that matters.

**The research points to a layered approach: test the summary against the way it can fail in the workflow.**

- **Question coverage:** Can the summary still answer the questions the process depends on? For a credit review, this may include which covenant was breached, when a waiver expires and which conditions apply to approval.

- **Numerical integrity:** Are the amounts, currencies, dates, ratios, thresholds and reporting periods reproduced correctly? “Close to the limit” is not equivalent to 4.6x against a limit of 4.5x.

- **Claim grounding and traceability:** Can every material statement be traced to the paragraph, table row or calculation that supports it?

- **Context, downside and conditions:** Did the downside scenarios, exceptions and qualifications remain explicit, or did a specific risk become a vague reference to “market sensitivity”?

- **Decision fidelity:** Would a reviewer using the summary reach the same controlled outcome, including the same conditions, escalation and monitoring requirements?

These tests are complementary.
Each answers a different question: what was retained, what stayed exact, what is supported, what context survived, and whether the resulting decision changed.

**A good summary evaluation does not start with a metric; it starts with defining what the workflow cannot afford to lose.**

## References

- [LLM evaluators compared with traditional metrics](https://arxiv.org/abs/2305.13091)
- [Financial summaries that lose decision-relevant context](https://arxiv.org/html/2606.29251)
- [Content evaluation through question answering](https://aclanthology.org/2021.tacl-1.47/)
- [Factuality evaluation through claim verification](https://aclanthology.org/2024.findings-acl.841/)
