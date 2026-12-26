---
title: "Databricks Agent Optimization Lab"
excerpt: "A reproducible workflow for automated agent optimization on Databricks Free Edition, with DSPy/GEPA, MLflow evaluation and prompt versioning."
date: 2026-12-23
header:
  teaser: /assets/projects/databricks-agent-optimization-lab/teaser.jpg
  teaser_alt: "Agent optimization workflow on Databricks: Unity Catalog, DSPy solver, evaluation, GEPA optimizer and final evaluation"
topic: "Agentic AI"
featured: true
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/databricks-agent-optimization-lab
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7541397280721903616/
  - label: "Medium article"
    url: https://medium.com/@dimitrisdais/optimizing-ai-agents-on-databricks-what-gepa-learns-and-how-to-guide-it-2ef79dd6ae40
  - label: "Dataset on Hugging Face"
    url: https://huggingface.co/datasets/dimitrisdais/multihiertt-reviewed-subset
toc: false
---

**What if, instead of manually refining prompts, we let AI agents evaluate their own performance and improve their instructions? And what happens when we actually let them do it?**

![Agent optimization workflow on Databricks Free Edition, from the dataset in Unity Catalog through the DSPy solver, evaluation and GEPA optimizer to the final evaluation](/assets/projects/databricks-agent-optimization-lab/workflow.webp)

Frameworks such as DSPy and GEPA allow us to automate prompt optimisation, using evaluation feedback and reflection to iteratively improve how an AI agent approaches a task.

I wanted to explore this process using a financial reasoning task, building the entire workflow on **Databricks**. For organisations already using the platform, this means experimenting directly with their data while leveraging existing capabilities for experiment tracking, governance and prompt versioning.

Two observations stood out:

- Training accuracy improved substantially, but the improvements transferred only partially to validation.
- Prompts became increasingly long, often accumulating rules tailored to individual training examples rather than reusable reasoning principles.

Similar challenges have also been reported by other practitioners working with GEPA, including teams at Dropbox and Decagon.

To address these, I experimented with two extensions:

- **Reflection guidance:** encouraging the optimiser to extract generalisable principles and consolidate instructions.
- **Persistent research memory:** allowing the optimiser to learn from previous experimental outcomes, including unsuccessful attempts.

The experiments showed that shorter prompts and improved validation performance can coexist, although consistently improving generalisation remains an open challenge.

The entire workflow runs on Databricks Free Edition and is available as an open-source implementation (link above), so anyone can reproduce the experiments and adapt the approach to their own tasks. It builds on the earlier [Financial Agent Harness Lab](/projects/financial-agent-harness-lab/).

**How are others approaching automated agent optimisation, particularly when it comes to generalisation, prompt complexity and learning from previous experiments?**

## References

- [Dropbox: How we optimized Dash's relevance judge with DSPy](https://dropbox.tech/machine-learning/optimizing-dropbox-dash-relevance-judge-with-dspy)
- [Decagon: Optimizing GEPA for production](https://decagon.ai/blog/optimizing-gepa-for-production)
