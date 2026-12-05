---
layout: default
title: Research
permalink: /research/
---

<nav class="site-nav">
  <a href="/">Home</a>
  <a href="/research/">Research</a>
  <a href="/publications/">Publications</a>
  <a href="/teaching/">Teaching</a>
  <a href="/Yifei_Cai_CV.pdf" target="_blank" rel="noopener">CV</a>
</nav>

# Research (Under Construction)

My research asks how advanced AI can be both **privacy-preserving and practical**. I work at the intersection of AI security and privacy, machine learning, and secure computation, co-designing model structures, cryptographic operations, and inference systems. My research trajectory connects HE-aware model optimization, efficient secure Transformers, and emerging privacy-preserving LLM systems.

## Privacy-Preserving Machine Learning

My Ph.D. research focused on **cryptography-aware model optimization**: reducing operations that are expensive under homomorphic encryption (HE), rather than relying only on conventional metrics such as parameter count or plaintext computation. I developed HE-friendly structured pruning in [Hunter (AsiaCCS 2022)](https://doi.org/10.1145/3488932.3517401) and the prune-and-assemble approach in [MOSAIC (AsiaCCS 2024)](https://doi.org/10.1145/3634737.3637680). My work on [HE-efficient neural architectures (SaTML 2026)](https://doi.org/10.1109/SaTML68715.2026.00056) further explores how models can be constructed around the computational characteristics of private inference.

The common goal is to make efficiency gains translate into **lower cryptographic execution cost**, not merely smaller models.

## Secure & Efficient AI Systems

Beyond static model optimization, secure Transformer inference requires efficient handling of dynamic computation, costly nonlinear operations, and communication. I developed [SecDTD (EuroS&P 2026)](https://doi.org/10.1109/EuroSP68448.2026.00050), a dynamic token-dropping approach for secure Transformer inference, achieving up to **4.47× end-to-end acceleration**. Its oblivious median-selection protocol, OMSel, achieves up to **16.9× speedup over Bitonic Sort** for secure token selection.

This work motivates a broader model–protocol–system co-design perspective: optimization decisions should account for the actual secure execution pipeline. The [DegreeSpar preprint](https://arxiv.org/abs/2609.32204) further investigates structured degree sparsity for efficient secure Transformer inference.

## Secure & Private Foundation Models

In my current postdoctoral research at Iowa State University, I am investigating **selective privacy protection for LLM inference**. The central idea is to distinguish information that requires protection from computation that can remain in plaintext, and to study how this separation affects privacy requirements, model utility, and practical inference cost.

This is **ongoing research**, rather than a completed or deployed system. My collaborations also extend to broader AI security questions, including coauthored research on data-free backdoor attacks in vision Transformers ([DF-LoGiT, ICML 2026](https://proceedings.mlr.press/v306/shen26a.html)).

## Future Faculty Research Agenda

My long-term goal is to establish an independent program in **AI security and privacy, privacy-preserving machine learning, and secure and efficient AI systems**. I envision three connected directions: developing selective and well-defined privacy protections for foundation-model workflows; co-optimizing model architectures, inference algorithms, and cryptographic protocols; and building reusable research systems that can be evaluated under realistic computing and communication constraints.

These directions extend my prior work from individual inference optimizations toward practical secure AI methods and platforms that can support applications and interdisciplinary collaborations.

## Collaboration & Proposal Development

I have contributed technical sections to an **NSF cybersecurity research proposal** on cryptography-aware model compression and efficient private inference. I am also developing concepts for an interdisciplinary privacy-preserving AI research platform combining automated secure-model conversion, selective data protection, and distributed edge–cloud computing.

For a complete publication record and details of my research experience, see [Publications](/publications/) and my [CV (PDF)](/Yifei_Cai_CV.pdf).

## Roadmap Project Index (under construction)

Detailed project descriptions will be added as the research overview develops.

<ul class="roadmap-project-index">
  <li id="hunter"><strong>Hunter</strong> — AsiaCCS 2022 · <a href="https://doi.org/10.1145/3488932.3517401">Paper</a></li>
  <li id="mosaic"><strong>MOSAIC</strong> — AsiaCCS 2024 · <a href="https://doi.org/10.1145/3634737.3637680">Paper</a></li>
  <li id="strianet"><strong>StriaNet</strong> — SaTML 2026 · <a href="https://doi.org/10.1109/SaTML68715.2026.00056">Paper</a></li>
  <li id="secdtd"><strong>SecDTD</strong> — EuroS&amp;P 2026 · <a href="https://doi.org/10.1109/EuroSP68448.2026.00050">Paper</a></li>
  <li id="degreespar"><strong>DegreeSpar</strong> — 2026 preprint · <a href="https://arxiv.org/abs/2609.32204">Paper</a></li>
  <li id="tile"><strong>TILE</strong> — ACSAC 2024 · <a href="https://doi.org/10.1109/ACSAC63791.2024.00096">Paper</a></li>
  <li id="silentflow"><strong>Silentflow</strong> — ASP-DAC 2026 · <a href="https://doi.org/10.1109/ASP-DAC66049.2026.11420386">Paper</a></li>
  <li id="tami-mpc"><strong>TAMI-MPC</strong> — DAC 2026 · <a href="https://arxiv.org/abs/2603.24861">Paper</a></li>
  <li id="df-logit"><strong>DF-LoGiT</strong> — ICML 2026 · <a href="https://proceedings.mlr.press/v306/shen26a.html">Paper</a></li>
  <li id="mixed-topology-sae"><strong>When Trees Are Not Enough: Learning Mixed-Topology Feature Graphs with Adaptive Graph Sparse Autoencoders</strong> — 2026 preprint · <a href="https://arxiv.org/abs/2609.36294">Paper</a></li>
  <li id="secure-ai-platforms"><strong>Secure AI Platforms</strong> — Current research and concept design for general-purpose privacy-preserving AI, including foundation models.</li>
  <li id="interdisciplinary-ai"><strong>Domain-Specific Secure AI</strong> — Current exploratory research toward privacy-preserving AI applications in domains such as healthcare and agriculture, including foundation models.</li>
</ul>
