# 📚 CS336 — Language Models from Scratch

A structured roadmap and topic index for **CS336 — Language Models from Scratch**.

This repository organizes the major concepts covered in the course, from the fundamentals of language-model construction to systems optimization, scaling laws, data pipelines, evaluation, and alignment.

> **Core Goal:** Understand how language models work by building their major components from scratch.

---

## 🧭 Course Overview

CS336 focuses on understanding the complete language-model stack rather than treating LLMs as black boxes.

The course covers:

- Language-model fundamentals
- Tokenization
- Transformer architecture
- Training
- GPU systems and distributed training
- LLM inference
- Scaling laws
- Training-data pipelines
- Evaluation
- Alignment and reinforcement learning
- Efficiency across the entire LLM stack

---

# 📖 Topics Covered

## 1. Course Introduction

1. **Course Introduction — CS336**
2. **Why Learn Language Models from Scratch**
3. **Small Models vs. Frontier Models**
4. **Mechanics, Mindset & Intuitions**
5. **Experimentation & Empirical Modeling**
6. **The Bitter Lesson & Algorithmic Efficiency**
7. **History of Language Models**
8. **Evolution of Modern Language Models**
9. **Open-Weight & Open-Source Models**
10. **Modern LLMs & Agents**
11. **Course Structure & Assignments**

---

# 🧱 Part I — Basics

## 2. Tokenization

12. **Tokenization**
13. **Character-Level Tokenization**
14. **Byte-Level Tokenization**
15. **Word-Level Tokenization**
16. **Byte Pair Encoding (BPE)**
17. **BPE Algorithm**
18. **BPE Vocabulary Construction**
19. **BPE Encoding & Decoding**
20. **Compression Ratio**
21. **Special Tokens**
22. **Tokenizer Efficiency**
23. **Chunking**
24. **Future of Tokenization**

---

## 3. Model Architecture

25. **Transformer Architecture**
26. **Attention Mechanism**
27. **Attention Complexity — O(N²)**
28. **Positional Encodings**
29. **Normalization**
30. **Activation Functions**
31. **MLP Architecture**
32. **Transformer Architecture Parameters**
33. **Mixture of Experts (MoE)**
34. **Alternative Architectures**
35. **State Space Models**
36. **Linear Attention**
37. **Mamba**
38. **Gated DeltaNet**

---

## 4. Training

39. **Next-Token Prediction**
40. **Loss Function**
41. **Optimizers — Adam & Muon**
42. **Weight Initialization**
43. **Learning Rate**
44. **Learning-Rate Scheduling**
45. **Regularization**
46. **Batch Size**
47. **Training Stability**
48. **Gradient & Parameter Norms**
49. **Training Efficiency**
50. **Perplexity**

---

# ⚙️ Part II — Systems

## 5. Systems & Hardware

51. **Resource Accounting**
52. **FLOPs**
53. **Memory & Parameters**
54. **GPU Hardware**
55. **Memory Bandwidth**
56. **Roofline Analysis**
57. **GPU Kernels**
58. **Custom GPU Kernels**
59. **Operator Fusion**
60. **Tiling**
61. **Benchmarking**
62. **Profiling**
63. **GPU Clusters**
64. **NVLink**
65. **InfiniBand & Ethernet**
66. **Distributed Training**
67. **Collective Communication**
68. **Data Parallelism**
69. **Model Parallelism**
70. **Layer Parallelism**
71. **Sequence Parallelism**
72. **Expert Parallelism**
73. **Sharding**

---

# 🚀 LLM Inference

74. **Inference**
75. **Prefill**
76. **Decode**
77. **KV Cache**
78. **Inference Bottlenecks**
79. **Pruning**
80. **Quantization**
81. **Knowledge Distillation**
82. **Speculative Decoding**
83. **Inference Batching**

---

# 📈 Part III — Scaling Laws

84. **Scaling Laws**
85. **Scaling Recipes**
86. **Compute Budgets**
87. **Small-Scale Experiments**
88. **Hyperparameter Transfer**
89. **Predictability vs. Optimality**
90. **Kaplan Scaling Laws**
91. **Chinchilla Scaling Laws**
92. **Compute-Optimal Training**
93. **Model Size vs. Training Tokens**
94. **Inference-Optimal Scaling**

---

# 🗂️ Part IV — Data

## 6. Data & Evaluation

95. **Training Data**
96. **Data & Model Capabilities**
97. **Evaluation**
98. **Internal vs. External Evaluation**
99. **Perplexity as an Evaluation Metric**
100. **Data Contamination**
101. **Data Collection**
102. **Data Sources**
103. **Data Transformation**
104. **Data Filtering**
105. **Data Deduplication**
106. **Data Mixing**
107. **Synthetic Data**
108. **Pretraining Data**
109. **Mid-Training Data**
110. **Post-Training Data**
111. **Data Quality**
112. **Legal Considerations of Training Data**

---

# 🎯 Part V — Alignment

113. **Pretraining vs. Alignment**
114. **Weak Supervision**
115. **Preference Data**
116. **Reward / Response Scoring**
117. **Preference Optimization**
118. **Direct Preference Optimization (DPO)**
119. **Reinforcement Learning**
120. **PPO**
121. **GRPO**
122. **RL Instability**
123. **Rollouts**
124. **Training–Inference Interaction**
125. **On-Policy vs. Off-Policy Issues**
126. **RL Systems at Scale**

---

# 🔗 Overall Language-Model Pipeline

The complete course can be viewed as one connected pipeline:

```text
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