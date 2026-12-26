---
title: "Harness Engineering in Banking"
excerpt: "The harness is the system around the model that determines how it works in practice. Banks are now talking about it."
date: 2026-09-14
header:
  teaser: /assets/stories/harness-engineering-in-banking/teaser.jpg
  teaser_alt: "Slide showing three parts of a banking harness: context and data, tools and permissions, workflow and orchestration"
categories: ["AI in Banking"]
toc: false
tags:
  - harness-engineering
  - agentic-ai
  - governance
links:
  - label: "LinkedIn post"
    url: https://www.linkedin.com/feed/update/urn:li:activity:7505143977176678401/
---

**The Bank of England recently published a note on harness engineering. But it is not the only organisation now talking about it.**

![Six parts of a harness: context and data, tools and permissions, workflow, validation, governance, auditability](/assets/stories/harness-engineering-in-banking/visual.webp)

The term itself is not new, but it is becoming more prominent as organisations move from experimenting with individual models towards building AI systems that need to work reliably inside real processes.

For the last few years, much of the discussion has centred on model capability: which model is strongest, fastest or most cost efficient. As access to leading models becomes increasingly common, however, more of the differentiation is shifting towards what an organisation builds around the model.

In simple terms, the harness is the system around the model that determines how it works in practice. Depending on the use case, this can include:

- **Context and data**: what information the model can access and use
- **Tools and permissions**: which systems it can access and what actions it may take
- **Workflow and orchestration**: how work, state and handoffs are structured
- **Validation and control**: how outputs and actions are checked before the workflow proceeds

Consider two organisations using exactly the same underlying model for a financial analysis workflow. One provides the model with documents and a prompt. The other connects it to approved information sources, gives it controlled access to relevant tools, validates important outputs and defines when a person must review or approve the result.

**The underlying model may be identical, but what the organisation can safely and consistently achieve with it can be very different.**

- Bank of England: Frontier AI Harness Engineering - Orlando Fernández Ruiz
- DBS Bank: How agentic AI is transforming the bank - Tan Su Shan
- CIBC: AI @ CIBC: The Agentic Harness - Chris Patterson
- Santander: Engineering the Loop: How Santander Makes AI Agents Reliable - José Manuel de la Chica
- Capital One: What is Harness Engineering - Rico Romero
- Visa: Visa Releases Its AI-Powered Cyber Defense System to Open Source - Rajat Taneja

(References and open-source repositories below)

**Where do you see harness engineering adding the most value in banking?**

## References

- [Bank of England: Frontier AI Harness Engineering](https://www.bankofengland.co.uk/research/fintech/frontier-ai-information-sharing-forum/frontier-ai-harness-engineering)
- [DBS Bank: How agentic AI is transforming the bank](https://www.dbs.com/media/features/ceo-tan-shu-shan-on-how-agentic-ai-is-transforming-the-bank.page)
- [CIBC: AI @ CIBC: The Agentic Harness](https://www.linkedin.com/pulse/ai-cibc-agentic-harness-chris-patterson-eumvc/)
- [Santander: Engineering the Loop](https://www.santander.com/en/stories/engineering-the-loop-how-santander-makes-ai-agents-reliable)
- [Santander: repository](https://github.com/SantanderAI/autoguardrails)
- [Capital One: What is Harness Engineering?](https://www.linkedin.com/pulse/what-harness-engineering-rico-romero-vb7fc/)
- [Capital One: repository](https://github.com/capitalone/context-specs)
- [Visa: Visa Vulnerability Agentic Harness](https://corporate.visa.com/en/sites/visa-perspectives/security-trust/visa-cybersecurity-mythos-project-glasswing.html)
- [Visa: repository](https://github.com/visa/visa-vulnerability-agentic-harness)
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [Cursor: Continually improving the agent harness](https://cursor.com/blog/continually-improving-agent-harness)
- [Salesforce: Trusted Enterprise AI Harness](https://www.salesforce.com/ap/news/press-releases/2026/09/11/ph-salesforce-introduces-the-trusted-enterprise-ai-harness)
- [Databricks: AI Harness](https://www.databricks.com/blog/ai-harness)
