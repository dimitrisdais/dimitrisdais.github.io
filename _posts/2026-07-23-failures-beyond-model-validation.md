---
title: "Most GenAI Risk Discussions Focus on Hallucinations"
excerpt: "A model can produce a factually correct output while the wider use case still fails."
date: 2026-07-23
header:
  teaser: /assets/stories/failures-beyond-model-validation/teaser.jpg
  teaser_alt: "Slide titled failures that model-only validation may miss, starting with correct output based on wrong evidence"
categories: ["AI Governance"]
toc: false
tags:
  - governance
  - model-validation
  - agentic-ai
links:
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7485936871672459264/
---

**Most GenAI risk discussions focus on hallucinations.**

![Four failures that model-only validation may miss: correct output with wrong evidence, accurate summary missing a key risk, valid action with wrong authority, human approval as an ineffective control](/assets/stories/failures-beyond-model-validation/visual.webp)

This is understandable. If a model fabricates a figure, invents a source or produces an unsupported conclusion, the failure is relatively easy to recognise and explain.

However, as GenAI becomes embedded in business processes, and especially as agents begin retrieving information, invoking tools and initiating actions, hallucination becomes only one part of a wider validation problem.

**A model can produce a factually correct output while the wider use case still fails.**

- A credit summary contains no invented information but omits the covenant breach that should affect the decision.
- An analysis is accurate but relies on incomplete or outdated data.
- An agent prepares a valid payment instruction while acting beyond its approved authority.
- A human approval step exists, but the reviewer lacks the information, time or authority to challenge the result meaningfully.

None of these failures necessarily indicate that the underlying model performed poorly. They arise from the data supplied to it, the way the workflow is configured, the tools and permissions connected to it, and how people use or act on the resulting output.

**The validation boundary therefore needs to expand.**

Model risk management remains an important foundation, but assurance must also cover the configured workflow, including the data it uses, the tools and permissions around it, the points of human intervention and the mechanisms for recovery.

Institutions must therefore demonstrate not only that the model performs well under test conditions, but that the complete workflow remains fit for purpose as its data, tools, permissions and use evolve.
