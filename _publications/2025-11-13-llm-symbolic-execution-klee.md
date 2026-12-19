---
title: "Can Large Language Models Simulate Symbolic Execution Output Like KLEE?"
collection: publications
category: manuscripts
permalink: /publication/2025-11-13-llm-symbolic-execution-klee
excerpt: "Tests whether a fine-tuned LLM can reproduce the path constraints and test cases that the KLEE symbolic-execution engine generates for C programs."
authors: "**Rong Feng**, Vanisha Gupta, Vivek Patel, Viroopaksh Reddy Ernampati, Suman Saha"
tldr: "Tests whether a fine-tuned LLM can reproduce the path constraints and test cases that the KLEE symbolic-execution engine generates for C programs."
summary: "This paper investigates whether large language models can simulate symbolic execution outputs produced by tools like KLEE. We research program semantics and code security, focusing on deobfuscation, symbolic execution, and program equivalence. We designed preprocessing pipelines to automatically insert symbolic variables into C programs and compile to LLVM bitcode for analysis. We fine-tuned GPT-4o on a large dataset with KLEE artifacts to evaluate its ability to replicate path constraints and test case outputs."
date: 2025-11-13
paperurl: 'https://arxiv.org/abs/2511.08530'
---
