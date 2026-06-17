# Dengeli-Turkce-LLM-Core

This repository contains the developmental architecture, configuration frameworks, and data pipeline strategy for a high-fidelity, balanced Turkish Small Language Model (SLM). 

## 🎯 Objective
To engineer a parameter-efficient (3.8B to 4B parameters) Turkish language model that resolves the two distinct failures dominant in the regional AI market:
1. **Unchecked Hallucinations / Model Collapse:** Preventing chronological errors and logical breakdowns by utilizing heavily curated, deduplicated, and synthetic verification datasets.
2. **Polarized Content Moderation:** Moving away from overly sterile/restrictive structures that alienate user alignment, while strictly mitigating profane, toxic, or unsafe token outputs.

## 🛠️ Architectural & Data Strategy
* **Base Model Evaluation:** Fine-tuning via Parameter-Efficient Fine-Tuning (PEFT/LoRA) on top of standardized compute-efficient foundations (e.g., Microsoft Phi-3 or Llama-3-8B).
* **Alignment & Moderation Framework:** Implementing a strict "Passive Vocabulary" filter during Supervised Fine-Tuning (SFT). The model mathematically suppresses the output probability distribution of toxic tokens to 0%, ensuring advanced comprehension of colloquial or dialectic nuances without reproducing toxic output.
* **Context Preservation:** Eliminating recursive memory loops and identity crisis failures through granular role-assignment training during human-feedback cycles.

## 📈 Roadmap & MVP Status
* [x] Repository setup & foundational architecture design
* [ ] Cloud environment configuration (Microsoft Founders Hub Azure Integration)
* [ ] Data extraction, low-level tokenization analysis, and pre-filtering pipelines
* [ ] SFT (Supervised Fine-Tuning) deployment & evaluation logs
