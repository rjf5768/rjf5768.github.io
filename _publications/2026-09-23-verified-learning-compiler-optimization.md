---
title: "Verified Learning for Compiler Optimization: An LLM-Guided Architecture with Formal Control"
collection: publications
category: manuscripts
permalink: /publication/2026-09-23-verified-learning-compiler-optimization
excerpt: "Pairs LLM-generated LLVM IR rewrites with formal equivalence checking in Alive2, so learned compiler optimizations stay provably correct."
authors: "Dev Pratap Singh, **Rong Feng**, Suman Saha"
tldr: "Pairs LLM-generated LLVM IR rewrites with formal equivalence checking in Alive2, so learned compiler optimizations stay provably correct."
summary: "This paper investigates whether large language models can participate in compiler optimization through a verification-centered architecture that combines generative LLVM IR rewrites with formal equivalence checking. Using lazification as a case study, a fine-tuned code model proposes transformations while Alive2 validates semantic preservation and triggers regeneration when needed. The system reproduces core optimization behavior on the LLVM test suite with no observed semantic violations, illustrating a practical pattern for trustworthy AI-driven compiler infrastructure."
date: 2026-09-23
paperurl: 'https://arxiv.org/abs/2609.27214'
---
