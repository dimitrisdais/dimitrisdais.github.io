---
title: "Databricks Agent Optimization Lab"
excerpt: "A reproducible workflow for automated agent optimization on Databricks Free Edition, with DSPy/GEPA, MLflow evaluation and prompt versioning."
date: 2026-12-22
header:
  teaser: /assets/projects/databricks-agent-optimization-lab/teaser.jpg
  teaser_alt: "Agent optimization workflow on Databricks: Unity Catalog, DSPy solver, evaluation, GEPA optimizer and final evaluation"
topic: "Agentic AI"
featured: true
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/databricks-agent-optimization-lab
  - label: "Medium article"
    url: https://medium.com/@dimitrisdais/optimizing-ai-agents-on-databricks-what-gepa-learns-and-how-to-guide-it-2ef79dd6ae40
  - label: "Dataset on Hugging Face"
    url: https://huggingface.co/datasets/dimitrisdais/multihiertt-reviewed-subset
toc: false
---

This lab builds an agent optimization workflow on Databricks Free Edition, using a real financial reasoning task. Databricks provides execution, data, tracking and versioning, and open-source DSPy/GEPA optimizes the agent's instructions.

It follows the [Financial Agent Harness Lab](/projects/financial-agent-harness-lab/) and extends GEPA with two ideas from it: guidance for the reflection model, and a persistent memory of earlier optimization attempts.
