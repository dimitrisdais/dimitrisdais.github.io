---
title: "Financial Agent Harness Lab"
excerpt: "Evidence-driven evaluation and autonomous harness optimization for AI agents, demonstrated on financial reasoning."
date: 2026-12-18
header:
  teaser: /assets/projects/financial-agent-harness-lab/teaser.jpg
  teaser_alt: "Harness optimization loop: baseline solver, evaluation, error analysis, synthesis, implementation, experiment and memory"
topic: "Agentic AI"
featured: true
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/financial-agent-harness-lab
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7539570149398315008/
  - label: "Medium article"
    url: https://medium.com/@dimitrisdais/can-ai-agents-improve-their-own-harness-lessons-from-financial-reasoning-0a07f773dbd4
  - label: "Dataset on Hugging Face"
    url: https://huggingface.co/datasets/dimitrisdais/multihiertt-reviewed-subset
toc: false
---

**Can AI agents systematically improve other AI agents? And how much of the harness engineering process can we automate, from error analysis to experimentation and continuous improvement?**

{% include video id="xsHfezcHkEQ" provider="youtube" %}

In their paper *“Coding Agents are Strong Prompt Optimizers”*, Microsoft demonstrated how coding agents can analyse execution trajectories, identify failure patterns and translate their findings into improved instructions.

Just this week, Databricks also published a piece on building self-improving agents through automated issue detection powered by MLflow.

I wanted to put some of these ideas into practice and explore how we can automate the broader research process in a controlled and repeatable manner.

Using financial reasoning as the example task and OpenAI Codex as the execution engine, I developed a standalone framework for **autonomous harness optimization**, incorporating:

- **Agentic error analysis:** investigating execution trajectories, identifying root causes and synthesising findings into hypotheses for improvement.
- **Autonomous research:** agents plan experiments, implement candidate harnesses and explore alternative strategies within predefined objectives and budgets.
- **Controlled experimentation:** deterministic scoring, repeated evaluations, regression analysis and predefined criteria for accepting improvements.
- **Episodic and semantic memory:** retaining experimental evidence and accumulating research knowledge across iterations and campaigns.

![Autonomous harness optimization workflow: baseline solver, evaluation, error analysis, synthesis, implementation, experiment and memory](/assets/projects/financial-agent-harness-lab/research-workflow.webp)

## Some interesting observations emerged along the way

The autonomous workflow was able to identify recurring failure patterns, formulate hypotheses and progressively improve the solver's harness through successive experiments.

Stronger models and higher reasoning effort did not consistently improve performance, while execution variability reinforced the importance of repeated evaluations to distinguish genuine improvements from noise.

And, as always, remember to **evaluate your evaluations!** Some apparent agent failures originated in the benchmark itself, which led me to review and publish an enriched subset of the dataset.

I have made the implementation available in a GitHub repository, together with the reviewed dataset on Hugging Face and a handbook for adapting the workflow to your own agentic applications.

The research journey, methodology and lessons learned are documented in an article (all links above). Suggestions, alternative approaches and contributions are very welcome!

**How much of your own AI agent development and optimization process could be automated?**

## References

- [Microsoft: Coding Agents are Strong Prompt Optimizers](https://arxiv.org/abs/2609.26261)
- [Databricks: Building self-improving agents with Issue Detection powered by MLflow](https://www.databricks.com/blog/building-self-improving-agents-issue-detection-powered-mlflow)
