<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Muhammad Ali Alam: AI Engineer, MLOps, Agentic AI" src="assets/hero-light.svg" width="100%">
</picture>

**M.Sc. Computer Science (Embedded Systems) at the University of Siegen, Germany**

[**Website**](https://muhammadalialam.com) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/muhammad-ali-alam) &nbsp;·&nbsp; [**Google Scholar**](https://scholar.google.com/citations?user=lxAa6hAAAAAJ) &nbsp;·&nbsp; [**Email**](mailto:m.ali.alam.dev@gmail.com)

</div>

&nbsp;

## 👋 Hi, I'm Ali

I build machine-learning systems that are **measured honestly** and that someone else can **repeat**, and I like taking them from a research prototype to something that actually runs. My focus is **MLOps** and **agentic AI**; my research is on multimodal models (audio and text) for mental-health screening. Before my Master's I built production APIs for a fintech platform with more than a million users.

> 🎯 **Open to** internships, working-student roles and Master's-thesis topics in Germany (ML engineering, MLOps, applied AI). Available from **1 February 2027**, happy to relocate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## 📊 At a glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="Highlights: 1M+ users on the fintech platform whose APIs I built and maintained; 30x lower GPU memory in ECHO (stable at 9.35 GB); 64x faster speech preprocessing (15 min to 14 s per session); 2 IEEE papers as co-author (2026)" src="assets/stats-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

### 🧬 [GenoBench](https://github.com/M-Ali-Alam/GenoBench)
An **open-source benchmark for genomic foundation models** that reports biological quality (MCC, AUPRC) *next to* hardware cost (peak VRAM, CUDA-event latency) under one fixed protocol. HyenaDNA, DNABERT-2, Nucleotide Transformer, Gena-LM and baselines out of the box; new models and tasks plug in through a decorator-based registry.

```bash
pip install genobench
```
<sub>Python · PyTorch · [PyPI v1.1.0](https://pypi.org/project/genobench/) · MIT</sub>

</td>
<td width="50%" valign="top">

### 💬 Sapient
A **text-first matchmaking platform**: React Native (Expo) app, NestJS API and a React moderation console in one TypeScript monorepo, on a 22-entity PostgreSQL schema. Real-time chat over Socket.IO, idempotent scheduled jobs guarded by PostgreSQL advisory locks, Docker Compose and GitHub Actions CI. **MVP complete, Google Play release planned for January 2027.**

<sub>TypeScript · NestJS · React Native · PostgreSQL · Docker · private repo</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎙️ ECHO
**Audio-based depression-detection research.** Removed GPU out-of-memory errors with a depthwise-separable downsampling layer (**30× lower VRAM**) and made preprocessing **64× faster** with CUDA and SLURM job arrays. Every run tracked in Weights & Biases.

<sub>PyTorch · SLURM · CUDA · Weights & Biases · private repo</sub>

</td>
<td width="50%" valign="top">

### 🧠 [DepressiVoice](https://github.com/UmairTalib/DepressiVoice-LLM)
**Multimodal depression detection** (co-authored research, University of Siegen). A ResNet34 identity-gating protocol for speaker diarization gives 100% pure patient speech, and a session-level cross-modal transformer fuses WavLM audio and MentalRoBERTa text through a Gated Multimodal Unit.

<sub>PyTorch · Transformers · multi-task learning</sub>

</td>
</tr>
</table>

**More:** 📚 [AlamKitab](https://alamkitab.com), a live exam-preparation platform I co-built with a team of 4 (bookstore, MDCAT practice, CSS prep and blog; MERN) &nbsp;·&nbsp; 🤖 a WhatsApp **RAG assistant** with LangChain, delivered to a freelance client &nbsp;·&nbsp; ⚛️ a **quantum circuit simulator** (gates, controlled and custom gates via matrix multiplication) &nbsp;·&nbsp; 🎨 [Waste Kitchen](https://www.figma.com/design/y9ZGxTRwChhKGtNRGhzzsk/Food-Delivery-App--Community-?node-id=223-3474), an Erasmus+ app concept with a tested wireframe, presented to a panel

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## 📚 Publications

- U. Oleh, U. Talib, **M. A. Alam**, R. Obermaisser. *Leakage-Resilient Diarization and Feature Extraction Framework for Robust Multimodal Mental Health Corpora.* **IEEE CoDIT 2026.**
- U. Talib, U. Oleh, **M. A. Alam**, R. Obermaisser. *The Glass Box Psychiatrist: Grounding LLM Clinical Narratives in Multimodal Transformer Attention Rollouts.* **IEEE COINS 2026.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

## 🧰 Toolbox

| Area | Tools |
|---|---|
| **ML / AI** | `PyTorch` `TensorFlow` `HuggingFace` `pandas` `NumPy` `Weights & Biases` |
| **MLOps / Cloud** | `Docker` `GitHub Actions` `CI/CD` `AWS (Lambda, EC2, S3)` `SLURM / HPC` |
| **LLM / Backend** | `RAG` `LangChain` `NestJS` `Node.js` `PostgreSQL` `MongoDB` |
| **Frontend / Design** | `React` `React Native` `TypeScript` `Vue.js` `Figma` `Google Stitch` |
| **Languages** | `Python` `TypeScript` `SQL` `R` `Bash` |
| **Bioinformatics** | `Biopython` `PyRanges` `FASTA / FASTQ` `k-mer tokenization` |
| **AI-assisted dev** | `Claude Code` `Google Antigravity` |

## 🌱 Right now

- 🔨 **Building** Sapient towards its Google Play release
- 🔬 **Researching** audio-based depression detection (ECHO)
- 🧪 **Extending** GenoBench with support for user-supplied models
- 📖 **Learning** German (B2, aiming for C1 within six months) and preparing for the **AWS Certified Machine Learning Engineer – Associate** exam (February 2027)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
  <img alt="" src="assets/divider-light.svg" width="100%">
</picture>

<div align="center">

**Let's talk about ML systems you can trust.**

[muhammadalialam.com](https://muhammadalialam.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/muhammad-ali-alam) &nbsp;·&nbsp; [m.ali.alam.dev@gmail.com](mailto:m.ali.alam.dev@gmail.com)

</div>
