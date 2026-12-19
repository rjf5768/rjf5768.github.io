---
title: "Can LLMs Recover Program Semantics? A Systematic Evaluation with Symbolic Execution"
collection: publications
category: manuscripts
permalink: /publication/2025-11-28-llm-program-semantics
excerpt: "A benchmark of obfuscated programs that measures whether LLMs can recover what the code actually does, and whether symbolic-execution data helps them learn it."
authors: "**Rong Feng**, Suman Saha"
tldr: "A benchmark of obfuscated programs that measures whether LLMs can recover what the code actually does, and whether symbolic-execution data helps them learn it."
summary: "This paper presents a systematic evaluation of whether large language models can recover program semantics from obfuscated code. We designed and implemented a benchmark suite combining TUM Obfuscation Benchmarks, LLVM test suite, and algorithmic repositories with four obfuscation transformations: control-flow flattening, opaque predicates, arithmetic encoding, and branch encoding. We fine-tuned multiple LLMs (GPT-4.1-mini, Codestral, Ministral) under baseline and KLEE-enhanced training configurations using SMT constraints, path statistics, and test cases."
date: 2025-11-28
paperurl: 'https://arxiv.org/abs/2511.19130'
---
