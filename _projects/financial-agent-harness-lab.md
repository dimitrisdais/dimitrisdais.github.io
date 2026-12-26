---
title: "Financial Agent Harness Lab"
excerpt: "Evidence-driven evaluation and autonomous harness optimization for AI agents, demonstrated on financial reasoning."
date: 2026-12-17
header:
  teaser: /assets/projects/financial-agent-harness-lab/teaser.jpg
  teaser_alt: "Harness optimization loop: baseline solver, evaluation, error analysis, synthesis, implementation, experiment and memory"
topic: "Agentic AI"
featured: true
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/financial-agent-harness-lab
  - label: "Medium article"
    url: https://medium.com/@dimitrisdais/can-ai-agents-improve-their-own-harness-lessons-from-financial-reasoning-0a07f773dbd4
  - label: "Dataset on Hugging Face"
    url: https://huggingface.co/datasets/dimitrisdais/multihiertt-reviewed-subset
---

How can one agent systematically improve the way another agent solves a problem, without changing the underlying model?

{% include video id="xsHfezcHkEQ" provider="youtube" %}

## Background

The project began with a coding agent answering financial questions from company filings. Many failures were not solver errors: some reference answers were wrong and some questions were ambiguous. The work therefore starts with a trustworthy evaluation signal, and only then optimizes the agent.

In this project, the **harness** is the solver's prompt and task instructions. The model, tools and scorer stay fixed.

## Approach

![Autonomous harness optimization workflow: baseline solver, evaluation, error analysis, synthesis, implementation, experiment and memory](/assets/projects/financial-agent-harness-lab/research-workflow.webp)

- **Reviewed references.** All 120 questions of a MultiHiertt subset were checked against their source tables and text, with a human making the final decisions.
- **Deterministic scoring.** A fixed numerical matcher scores the answers. No LLM acts as a judge.
- **Agents propose, the controller enforces.** Models analyse errors, form hypotheses and write candidate harnesses. Python code controls execution, budgets, scoring and promotion.
- **Persistent memory.** Lessons linked to evidence carry over between iterations and campaigns.

## Key results

| Campaign | Setup | Outcome |
|---|---|---|
| V0 | Hand-written strategies | Train score rose from 46 to 53 of 60, one run per configuration |
| V1 | First autonomous campaign | Five candidates tested, none promoted |
| V2 | Revised autonomous campaign | One candidate promoted, with an average gain of 2.5 of the 52 verified training questions |

The V2 gain is close to the run-to-run variation. It passed the promotion rule, which is not proof of a statistically reliable improvement.

## Lessons

- Check the evaluation signal before optimizing against it.
- Run-to-run variation sets the bar for any claimed gain.
- Narrow fixes rarely generalize; broader changes did better.
- Rejected experiments are informative when they are recorded.
