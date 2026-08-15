📚 CS336 — Language Models from Scratch

A structured roadmap and topic index for CS336 — Language Models from Scratch.

This repository/document organizes the major concepts covered in the course, from the fundamentals of language-model construction to systems optimization, scaling laws, data pipelines, and alignment.

Core Goal: Understand how language models work by building their major components from scratch.

🧭 Course Overview

CS336 focuses on understanding the complete language-model stack rather than treating LLMs as black boxes.

The course covers:

Language-model fundamentals

Tokenization

Transformer architecture

Training

GPU systems and distributed training

LLM inference

Scaling laws

Training-data pipelines

Evaluation

Alignment and reinforcement learning

Efficiency across the entire LLM stack

📖 Topics Covered

1. Course Introduction

Course Introduction — CS336

Why Learn Language Models from Scratch

Small Models vs. Frontier Models

Mechanics, Mindset & Intuitions

Experimentation & Empirical Modeling

The Bitter Lesson & Algorithmic Efficiency

History of Language Models

Evolution of Modern Language Models

Open-Weight & Open-Source Models

Modern LLMs & Agents

Course Structure & Assignments

🧱 Part I — Basics

2. Tokenization

Tokenization

Character-Level Tokenization

Byte-Level Tokenization

Word-Level Tokenization

Byte Pair Encoding (BPE)

BPE Algorithm

BPE Vocabulary Construction

BPE Encoding & Decoding

Compression Ratio

Special Tokens

Tokenizer Efficiency

Chunking

Future of Tokenization

3. Model Architecture

Transformer Architecture

Attention Mechanism

Attention Complexity — O(N²)

Positional Encodings

Normalization

Activation Functions

MLP Architecture

Transformer Architecture Parameters

Mixture of Experts (MoE)

Alternative Architectures

State Space Models

Linear Attention

Mamba

Gated DeltaNet

4. Training

Next-Token Prediction

Loss Function

Optimizers — Adam & Muon

Weight Initialization

Learning Rate

Learning-Rate Scheduling

Regularization

Batch Size

Training Stability

Gradient & Parameter Norms

Training Efficiency

Perplexity

⚙️ Part II — Systems

5. Systems & Hardware

Resource Accounting

FLOPs

Memory & Parameters

GPU Hardware

Memory Bandwidth

Roofline Analysis

GPU Kernels

Custom GPU Kernels

Operator Fusion

Tiling

Benchmarking

Profiling

GPU Clusters

NVLink

InfiniBand & Ethernet

Distributed Training

Collective Communication

Data Parallelism

Model Parallelism

Layer Parallelism

Sequence Parallelism

Expert Parallelism

Sharding

🚀 LLM Inference

Inference

Prefill

Decode

KV Cache

Inference Bottlenecks

Pruning

Quantization

Knowledge Distillation

Speculative Decoding

Inference Batching

📈 Part III — Scaling Laws

Scaling Laws

Scaling Recipes

Compute Budgets

Small-Scale Experiments

Hyperparameter Transfer

Predictability vs. Optimality

Kaplan Scaling Laws

Chinchilla Scaling Laws

Compute-Optimal Training

Model Size vs. Training Tokens

Inference-Optimal Scaling

🗂️ Part IV — Data

6. Data & Evaluation

Training Data

Data & Model Capabilities

Evaluation

Internal vs. External Evaluation

Perplexity as an Evaluation Metric

Data Contamination

Data Collection

Data Sources

Data Transformation

Data Filtering

Data Deduplication

Data Mixing

Synthetic Data

Pretraining Data

Mid-Training Data

Post-Training Data

Data Quality

Legal Considerations of Training Data

🎯 Part V — Alignment

Pretraining vs. Alignment

Weak Supervision

Preference Data

Reward / Response Scoring

Preference Optimization

Direct Preference Optimization (DPO)

Reinforcement Learning

PPO

GRPO

RL Instability

Rollouts

Training–Inference Interaction

On-Policy vs. Off-Policy Issues

RL Systems at Scale

🔗 Overall Language-Model Pipeline

The course can be viewed as one connected pipeline:

Raw Data
   ↓
Data Processing
   ↓
Tokenization
   ↓
Model Architecture
   ↓
Training
   ↓
Systems Optimization
   ↓
Scaling
   ↓
Evaluation
   ↓
Alignment
   ↓
Useful Language Model

🧠 Core Concepts

127. Complete LLM Development Pipeline

Data → Tokenization → Architecture → Training → Systems → Scaling → Evaluation → Alignment

Each stage addresses a different part of the language-model building problem.

128. Efficiency Across the LLM Stack

Component

Main Efficiency Question

Tokenization

How can sequences be represented compactly?

Architecture

How can computation and memory be reduced while maintaining quality?

Training

How can the model learn effectively and stably?

Systems

How can hardware utilization be maximized?

Scaling Laws

How can large-scale decisions be made using smaller experiments?

Data

How can compute be prevented from being wasted on poor or redundant data?

Alignment

How can model behavior be improved efficiently?

129. Building Language Models from Scratch

The central philosophy of the course is:

Build to understand.

Instead of only using existing APIs or pretrained models, the course emphasizes implementing and understanding the underlying components of language models.

The progression is approximately:

Tokenization
      ↓
Transformer
      ↓
Loss Function
      ↓
Optimizer
      ↓
Training
      ↓
Systems
      ↓
Scaling
      ↓
Data
      ↓
Alignment

📝 Assignment Roadmap

Assignment 1 — Basics

Main Goal: Build a language model from scratch.

Major topics:

BPE tokenizer

Transformer

Loss function

Optimizer

Training system

Resource accounting

Assignment 2 — Systems

Main Goal: Optimize GPU computation and distributed training.

Major topics:

GPU kernels

Triton

Parallel training

Memory and compute efficiency

Distributed systems

Assignment 3 — Scaling Laws

Main Goal: Predict large-scale behavior.

Major topics:

Scaling recipes

Scaling laws

Compute budgets

Hyperparameter transfer

Model-size/token trade-offs

Compute-optimal training

Assignment 4 — Data

Main Goal: Build a clean training corpus.

Major topics:

Data collection

Data transformation

Filtering

Deduplication

Data mixing

Synthetic data

Pretraining, mid-training, and post-training data

Evaluation

Data quality

Assignment 5 — Alignment

Main Goal: Improve model behavior using preferences and reinforcement learning.

Major topics:

Preference data

DPO

PPO

GRPO

Reward/scoring

Rollouts

RL instability

On-policy vs. off-policy issues

Training/inference interaction

🎓 What You Should Be Able to Understand

After covering the complete roadmap, you should have a structured understanding of:

How text becomes tokens

How BPE tokenization works

How Transformer-based language models are structured

How next-token prediction trains an LLM

How optimizers and learning rates affect training

Why training stability matters

How GPUs execute language-model workloads

How kernels, fusion, and tiling improve performance

How distributed training works

How LLM inference works

Why prefill and decode behave differently

How quantization, pruning, distillation, and speculative decoding improve inference

How scaling laws guide large-model training

How model size and training tokens interact

How large training datasets are collected and processed

Why filtering and deduplication matter

How evaluation and contamination are handled

How preference optimization and RL improve model behavior

How the complete LLM stack fits together

🔥 Central Principle

The entire course revolves around one fundamental optimization problem:

Given fixed resources, how do we build the best language model possible?

The resources include:

Data

Compute

Memory

Communication

And the major design decisions include:

Tokenization

Architecture

Training

Systems

Scaling

Data

Alignment

📌 Final Roadmap

CS336 — Language Models from Scratch
│
├── Course Fundamentals
│
├── Part I — Basics
│   ├── Tokenization
│   ├── BPE
│   ├── Transformer Architecture
│   └── Training
│
├── Part II — Systems
│   ├── GPU Hardware
│   ├── Kernels
│   ├── Profiling
│   ├── Distributed Training
│   └── Inference
│
├── Part III — Scaling Laws
│   ├── Scaling Recipes
│   ├── Compute Budgets
│   ├── Hyperparameter Transfer
│   └── Chinchilla / Kaplan Scaling
│
├── Part IV — Data
│   ├── Data Collection
│   ├── Filtering
│   ├── Deduplication
│   ├── Data Mixing
│   └── Evaluation
│
└── Part V — Alignment
    ├── Preference Data
    ├── DPO
    ├── PPO
    ├── GRPO
    └── RL Systems

🎯 Final Objective

Understand language models from the ground up — from raw data and tokenization to training, systems optimization, scaling, evaluation, and alignment.