# Eff-LLM

📌 Repository Description

This repository provides a comprehensive benchmark and comparison of different approaches aimed at improving the efficiency of Large Language Models (LLMs).

It includes:

Implementations of low-rank approximation, quantization, pruning, and other compression methods.

Standardized evaluation pipelines for measuring memory footprint, inference speed, and accuracy trade-offs.

Reproducible experiments and side-by-side comparisons across multiple efficiency strategies.

The goal is to offer a clear and practical reference for researchers and practitioners exploring how to make LLMs smaller, faster, and more deployable.

----
# Models to experiments
Low-Rank LLM Approaches:
- LoRA: Injects trainable low-rank adapters into weight matrices.
- QLoRA: Combines low-rank adapters with 4-bit quantization for memory savings.
- AdaLoRA: Dynamically adjusts rank during training for efficiency–accuracy trade-off.
- DyLoRA: Varies rank across layers or training stages for better adaptation.
- DoRA: Decomposes rank adaptation into scaling and direction updates.
- PiSSA: Initializes adapters in the principal singular subspace for stable training.
- LLaRA: Hybrid methods combining multiple low-rank strategies.
