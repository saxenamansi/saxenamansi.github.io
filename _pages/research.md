---
permalink: /research/
title: "Research"
author_profile: true
---

[Doctoral research](#doctoral-research) · [Collaborations](#collaborations)

## Doctoral research

My dissertation, *Benchmarking AI for Trauma Support: Victim-Blaming Myths in Narratives of Trauma*, was advised by Dr. Munindar Singh at NC State.

### Analyzing Behavior of LLM When Summarizing Narratives of Trauma
*Feb 2025 – present* · [Code](https://github.com/saxenamansi/ExplicitBias-LLM-Evaluation)

**Question.** When LLMs summarize survivors' narratives, do the summaries shift blame from the perpetrator to the victim?

- Built a dataset of 122 paired statements: myths from validated rape myth acceptance scales, each paired with a debunked version (82.6% NLI contradiction score)
- Ran controlled prompting experiments on Mistral-7B, Llama-3.1-8B, Qwen2.5-7B and Gemma-3-12B, comparing baseline and myth-injected prompts
- Extracted a "myth-alignment" direction from sentence embeddings (compared difference-of-means, PCA and linear probes) and scored each model output by projecting onto it
- Validated the metric with 200 human raters; tested significance with paired t-tests and Wilcoxon signed-rank tests
- Checked generalization on narratives from sexual violence advocacy agencies

**Finding.** Both the metric and the human raters show LLM outputs systematically shifting toward victim-blaming, a gap in current safety evaluations.

### Understanding Narratives of Trauma on Social Media
*Jan 2024 – Jan 2025* · Published at ACM WebSci 2025 · [Code](https://github.com/saxenamansi/TraumaNarratives)

**Question.** How do features of survivors' narratives relate to each other, and to the support they receive?

- Collected 5,000+ posts from r/sexualassault, r/metoo, r/sexualHarassment and r/domesticviolence
- Identified victim-authored posts with linguistic heuristics (90% accuracy on manual validation)
- Used Llama-3.1-8B to extract narrative features such as perpetrator relationship, setting, pattern and impact of abuse, and narrative intent (75% accuracy on manual validation)
- Mapped how features influence each other with a causal DAG, and modeled comment counts with zero-inflated Poisson models

**Finding.** Results match psychological theories of narrative, social support and resilience. For example, prolonged abuse increases self-blame.

## Collaborations

### Public Opinion on Data Center Development
*Jan 2026 – present* · Under review, *Journal of Urban Planning and Development*

- Led the methods, working with civil engineering domain experts, to analyze 1,257 Reddit posts and 149,621 comments across 458 subreddits
- Designed the pipeline: keyword filtering, LLM-ensemble stance detection, and BERTopic to track themes over time
- Planned validation against human reviewers, statistical testing and visualization

**Finding.** Opposition to data centers is growing, with clear patterns over time.

### Moral Framing in War News
*Aug 2023 – Aug 2025* · Revise and resubmit, ICWSM

- Built a vector subspace for each moral foundation (Care/Harm, Fairness/Cheating, Loyalty/Betrayal, Authority/Subversion, Sanctity/Degradation) from antonym pairs in the extended Moral Foundations Dictionary
- Scored entities in war news headlines by projecting their contextual BERT embeddings onto those subspaces; validated with LLM-generated fables with hero and villain characters
- Fine-tuned DistilBERT to predict publisher political lean (85% cross-validation accuracy) and inspected its word attributions for hidden biases

**Finding.** Moral framing of the same entity groups differs significantly across publishers.

### Scoping Review: Ethics of Autonomous Vehicles
*Jan 2023 – Aug 2023*

- Built an NLP filter that curated 800+ papers at 93% precision
- Summarized papers with BART and Pegasus to speed up the review
