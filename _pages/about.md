---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a tenured researcher at Inria Lille working on natural language processing and language models.

My research focuses on reasoning, evaluation and data. I study how language models acquire and apply symbolic reasoning capabilities, how these capabilities can be evaluated reliably, and how procedural environments and synthetic data can support model training. I also work on datasets, benchmarks, data provenance and open research infrastructure.

I supervise three PhD students: Baptiste Juran, within the Evalia project of the PEPR IA Tactics programme, Dimitri Kachler and Gabriel Loiseau.

## Selected publications and projects

- [Reasoning Core](https://arxiv.org/abs/2608.05148): 50 procedural generators of verifiable reasoning problems for completion-supervised training, evaluation and reinforcement learning, published at EACL 2027. [Software](https://github.com/sileod/reasoning-core)
- [Certify What You Plant](https://arxiv.org/abs/2611.33303): measuring the proof depth that logic problems actually require, and generating problems with certified, shortcut-free proof structure. [Software](https://github.com/sileod/semforge)
- [Same Formulas, Different Semantics](https://arxiv.org/abs/2608.05097): do language models follow stipulated modal logic semantics rather than a familiar logic? Published at EACL 2027.
- [Humanity's Last Exam](https://www.nature.com/articles/s41586-025-09962-4): an expert-level benchmark for assessing advanced AI capabilities, published in *Nature*.
- [Logic Haystacks](https://aclanthology.org/2026.eacl-short.3/): a long-context evaluation of logical reasoning without easily identifiable unrelated padding.
- [Bridging the Data Provenance Gap Across Text, Speech, and Video](https://openreview.net/forum?id=G5DziesYxL): a multimodal extension of the Data Provenance Initiative, published at ICLR 2025.
- [Scaling Synthetic Logical Reasoning Datasets with Context-Sensitive Declarative Grammars](https://aclanthology.org/2024.emnlp-main.301/): the paper introducing the approach implemented in [gramforge](https://github.com/sileod/gramforge).
- [tasksource](https://aclanthology.org/2024.lrec-main.1361/): a structured collection of hundreds of interoperable NLP tasks. It also provides training data for decision models, notably [Perplexity Decider](https://www.perplexity.ai/hub/blog/perplexity-decider). [Software](https://github.com/sileod/tasksource)

I also train encoder models for natural language inference and zero-shot classification. [ModernBERT-base-nli](https://huggingface.co/tasksource/ModernBERT-base-nli) remains state of the art on several NLI and reasoning benchmarks, while supporting long contexts and efficient inference.

See the [publications](/publications/) and [software](/software/) pages for more.
