---
title: "Stage-Supervised Latent Reasoning for Single-Shot JavaScript Deobfuscation"
collection: publications
category: manuscripts
featured: true
permalink: /publication/2026-06-01-stage-supervised-js-deobfuscation
excerpt: "Trains a latent-reasoning model on each intermediate stage of a deobfuscation pipeline, so it can clean obfuscated JavaScript in a single pass."
authors: "**Rong Feng**, Suman Saha"
tldr: "Trains a latent-reasoning model on each intermediate stage of a deobfuscation pipeline, so it can clean obfuscated JavaScript in a single pass."
summary: "This WIP paper proposes a stage-aware latent reasoning framework for JavaScript deobfuscation. Rather than treating deobfuscation as a one-step translation, we convert intermediate outputs from the Webcrack deterministic deobfuscation pipeline into structured supervision for a Coconut-based model. The model learns from multi-stage rewrites during training but generates the final cleaned program in a single shot at inference time. Preliminary evaluation on JsDeObsBench shows the Coconut-based model achieves 50% syntactic validity and 80% semantic correctness among valid outputs, outperforming direct fine-tuning (15% syntax, 0% semantics) and a zero-shot baseline (25% syntax, 40% semantics)."
status: "Work in progress"
date: 2026-06-01
paperurl: 'https://arxiv.org/abs/2609.27058'
---
