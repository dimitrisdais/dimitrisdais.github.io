---
title: "Language-Aware Decisions for Banking"
excerpt: "Adapting a language-aware decision model for banking through fine tuning, evaluation and comparison with classical machine learning."
date: 2026-09-28
header:
  teaser: /assets/projects/language-aware-decisions-for-banking/teaser.jpg
  teaser_alt: "The same customer message answered by a generative LLM and by a typed decision model"
topic: "AI in Banking"
featured: true
toc: false
links:
  - label: "Code on GitHub"
    url: https://github.com/dimitrisdais/language-aware-decisions-for-banking
  - label: "Medium article"
    url: https://medium.com/@dimitrisdais/from-jev-to-banking-adapting-a-decision-model-in-a-weekend-96b2a0242651
  - label: "Model on Hugging Face"
    url: https://huggingface.co/dimitrisdais/laya-banking77-typed-decisions
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7510217216802508800/
---

**Jev is everywhere but how much of the excitement will translate into value for banks?**

![The same customer message answered by a generative LLM and by a typed decision model](/assets/projects/language-aware-decisions-for-banking/visual.webp)

The Jev model by TypeSafe AI takes questions written in natural language and returns structured decisions with probabilities and a confidence value, rather than generating a paragraph. It is easy to see the appeal for software that needs to classify, route or score something.

The open source community did not stand still

Clem Delangue highlighted Laya becoming the top trending model on Hugging Face just days later

Marco Pavone and a Stanford University and NVIDIA research team introduced the open CLM decision model

Mary Newhauser introduced GLiNER2.5-Decide by Fastino Labs, which can apply constraints across related decisions

The excitement has also drawn **constructive (!!!) criticism**

Florian Hönicke asked Jev which face a die would show. It assigned different probabilities to the six faces, rather than the equal probabilities we would expect from a fair die

Which raises the question: **what does a model’s confidence value actually mean, and when can we rely on it?**

And as Pavel Nesterov pointed out, classifiers, scoring functions and probability calibration did not arrive with Jev. Banks have worked with these ideas for years.

Still, Sebastian Raschka, PhD made a fair counterpoint: applying a decision model across different tasks through an accessible interface can be valuable, even when the underlying ideas are familiar

I wanted to explore that for myself. Over the weekend, I adapted Laya to classify banking customer messages on Google Colab and compared it with a classical classifier:

- The adaptation improved the model substantially
- The classical classifier still performed better on this task

(The project repository and the fine-tuned model on Hugging Face are linked above)

That is the approach I would like to see banks take: move quickly enough to try new tools, then measure them against the methods and processes already in place.

If one person can run that experiment over a weekend, what could a banking team do with its own data and expertise?

**We need to finally separate hype from real value if we want AI’s impact to become visible in the P&L**

## References

- [Laya](https://huggingface.co/convaiinnovations/laya)
- [Fastino GLiNER2.5-Decide](https://fastino.ai/blog/gliner-2-5-decide-open-weight-decision-model)
- [CLM](https://github.com/Contrastive-LM/CLM)
