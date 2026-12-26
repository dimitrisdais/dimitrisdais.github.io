---
title: "Finally Closing the Value Gap of GenAI"
excerpt: "Tokens are not the same as costs. Which model delivers the most performance per dollar?"
date: 2026-03-16
header:
  teaser: /assets/stories/closing-the-value-gap-of-genai/teaser.jpg
  teaser_alt: "Chart of CursorBench score against estimated cost per task for several AI models"
categories: ["Language Models"]
toc: false
tags:
  - ai-economics
  - llm-evaluation
  - benchmarks
links:
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7439203839012065280/
---

**Finally closing the value gap of GenAI**

![Model performance against estimated cost per task: GPT-5.4 scores highest, and GPT-5.3 Codex offers strong performance at a lower cost than the Opus models](/assets/stories/closing-the-value-gap-of-genai/performance-vs-cost.webp)

For a long time, the discussion around AI benchmarks focused on one question:

How intelligent is the model?

Benchmarks measured language understanding, reasoning ability, or coding accuracy.

Recently, we started seeing a second dimension emerge.

Benchmarks like CursorBench by Cursor do not only measure correctness (link to their work below). They also measure token efficiency.

![Model performance against median tokens per task, the original CursorBench view](/assets/stories/closing-the-value-gap-of-genai/performance-vs-tokens.webp)

In other words:

How much compute does a model need to solve the task?

That shift is important. Because once GenAI moves from experimentation into real workflows, efficiency starts to matter.

But there is still a missing piece in the equation:

**Tokens are not the same as costs.**

So I reconstructed the CursorBench chart by translating the token usage into estimated cost per task (see the first chart).

A few observations stand out:

- GPT-5.4 delivers the strongest raw performance
- GPT-5.3 Codex (high) appears to offer the most attractive performance to cost trade-off
- GLM-5 is extremely cost efficient, but with lower capability
- Opus models remain strong performers, but relatively expensive

The picture changes when we stop asking:

“Which model is the smartest?”

and instead ask:

**“Which model delivers the most performance per dollar?”**

And that is when GenAI may finally start showing up not only in demos and pilots but in the P&L statement.

## References

- [Cursor: a new method for scoring models on agentic coding tasks](https://www.linkedin.com/posts/cursorai_were-sharing-a-new-method-for-scoring-models-activity-7437913705377546240-WhwP)
- Model pricing: [OpenAI](https://developers.openai.com/api/docs/pricing), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [Google](https://ai.google.dev/gemini-api/docs/pricing)
