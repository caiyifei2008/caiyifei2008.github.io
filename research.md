---
layout: default
title: Research
permalink: /research/
---

<nav class="site-nav">
  <a href="/">Home</a>
  <a href="/research/" aria-current="page">Research</a>
  <a href="/publications/">Publications</a>
  <a href="/teaching/">Teaching</a>
  <a href="/Yifei_Cai_CV.pdf" target="_blank" rel="noopener">CV</a>
</nav>

<div class="research-page" id="research-overview">
  <h1>Research</h1>
  <p class="research-subtitle">Secure, Private, and Efficient AI Systems</p>
  <p class="research-lead">My research advances <strong>trustworthy AI from model design to secure computing infrastructure</strong>, with a core focus on making privacy-preserving AI practical. I jointly design machine learning models, cryptographic mechanisms, and computing systems to bridge the mismatch between conventional AI optimization and secure execution. My work spans secure inference, foundation-model privacy, AI security, interpretability, and secure hardware.</p>

  <nav class="research-quick-index" aria-label="Explore research">
    <div class="research-index-heading"><strong>Explore research</strong><a href="/#research-roadmap">Interactive roadmap →</a></div>
    <p><a class="research-index-label" href="#core-research">Core research</a> <a href="#hunter">Hunter</a> · <a href="#mosaic">MOSAIC</a> · <a href="#strianet">StriaNet</a> · <a href="#secdtd">SecDTD</a> · <a href="#degreespar">DegreeSpar</a></p>
    <p><a class="research-index-label" href="#collaborative-research">Collaborations</a> <a href="#tile">TILE</a> · <a href="#silentflow">Silentflow</a> · <a href="#tami-mpc">TAMI-MPC</a> · <a href="#df-logit">DF-LoGiT</a> · <a href="#mixed-topology-sae">AG-SAE</a></p>
    <p><a class="research-index-label" href="#selective-privacy">Current research</a> <a href="#selective-privacy">Foundation-model privacy</a></p>
    <p><a class="research-index-label" href="#future-agenda">Future agenda</a> <a href="#thrust-i">Co-design</a> · <a href="#thrust-ii">Adaptive privacy</a> · <a href="#thrust-iii">Secure AI infrastructure</a></p>
  </nav>

  <section class="section research-section" id="core-research">
    <h2>Core Research Program</h2>
    <p>These first-author projects trace a progression from cryptography-aware model compression to secure-native design and adaptive Transformer computation. From MOSAIC through DegreeSpar, I originated the core research questions and led technical design, implementation, and evaluation.</p>
    <h3 class="research-group-title">Cryptography-Aware Model Optimization and Secure-Native Design</h3>
  <article class="research-project" id="hunter">
    <div class="project-heading"><h3>Hunter: HE-friendly structured pruning</h3><p class="project-meta">ACM AsiaCCS 2022 · <a href="https://doi.org/10.1145/3488932.3517401">Paper</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p>Conventional weight pruning can leave expensive ciphertext rotations intact because homomorphic encryption (HE) evaluates packed groups of values. I designed and evaluated three HE-friendly pruning structures—internal, diagonal, and external—whose removal directly eliminates associated encrypted operations.</p>
        <p>Hunter established the cost-aware foundation of my doctoral research; its structural constraints motivated more flexible pruning in MOSAIC.</p>
      </div>
      <figure class="project-figure"><img src="/assets/images/hunter-pruning.svg?v=3" alt="Comparison of HE-friendly diagonal, unstructured, and conventional structured pruning" loading="lazy" decoding="async"><figcaption>HE-aware vs. conventional pruning.</figcaption></figure>
    </div>
  </article>

  <article class="research-project" id="mosaic">
    <div class="project-heading"><h3>MOSAIC: Flexible prune-and-assemble optimization</h3><p class="project-meta">ACM AsiaCCS 2024 · <a href="https://doi.org/10.1145/3634737.3637680">Paper</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p>When many channels share a ciphertext, directly pruning large HE-friendly structures can remove important weights. I developed a prune-and-assemble approach that separates fine-grained pruning from structure formation, using function-preserving input and output channel transformations to assemble pruned units into HE-friendly patterns.</p>
        <p>This improves pruning flexibility but also exposes the limitations of adapting architectures originally designed for plaintext execution.</p>
      </div>
      <figure class="project-figure"><img src="/assets/images/mosaic-prune-assemble.svg?v=2" alt="Fine-grained kernel pruning followed by channel reordering to assemble a diagonal HE-friendly structure" loading="lazy" decoding="async"><figcaption>Pruning and channel reordering.</figcaption></figure>
    </div>
  </article>

  <article class="research-project" id="strianet">
    <div class="project-heading"><h3>StriaNet: Secure-native neural architecture design</h3><p class="project-meta">IEEE SaTML 2026 · <a href="https://doi.org/10.1109/SaTML68715.2026.00056">Paper</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p>Rather than further pruning conventional networks, I designed neural architectures around HE execution itself. StriaBlock uses an external-rotation-free diagonal convolution pattern and equivalent training and deployment forms to reduce encrypted computation.</p>
        <p><strong>Result:</strong> On Tiny ImageNet, StriaNet-M1 achieved 67.49% accuracy with 53.76 s of HE linear-layer computation, compared with 65.54% and 106.43 s for an HE-aware-pruned ResNet-50.</p>
      </div>
      <figure class="project-figure project-figure-compact"><img src="/assets/images/striablock-compact.png" alt="StriaBlock inference and training forms with an external-rotation-free convolution pattern" loading="lazy" decoding="async"><figcaption>StriaBlock: training and deployment forms.</figcaption></figure>
    </div>
  </article>

    <h3 class="research-group-title">Efficient Secure Transformer Inference</h3>
  <article class="research-project" id="secdtd">
    <div class="project-heading"><h3>SecDTD: Dynamic token drop for secure Transformer inference</h3><p class="project-meta">IEEE EuroS&P 2026 · <a href="https://doi.org/10.1109/EuroSP68448.2026.00050">Paper</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p>I extended secure optimization from model parameters to input-dependent token redundancy. SecDTD uses Softmax-independent token scoring and oblivious median selection (OMSel) to drop tokens before Softmax, reducing both linear and nonlinear computation without revealing selection decisions.</p>
        <p><strong>Result:</strong> Up to 4.47× end-to-end acceleration across eight GLUE tasks without accuracy loss in the evaluated tasks, under a two-party semi-honest threat model.</p>
      </div>
      <figure class="project-figure"><img src="/assets/images/secdtd-comparison.png" alt="Comparison of post-Softmax token dropping and pre-Softmax token dropping" loading="lazy" decoding="async"><figcaption>Post-Softmax vs. pre-Softmax token dropping.</figcaption></figure>
    </div>
  </article>

  <article class="research-project" id="degreespar">
    <div class="project-heading"><h3>DegreeSpar: Unified compression through structured degree sparsity</h3><p class="project-meta">2026 · Under review · <a href="https://arxiv.org/abs/2609.32204">arXiv preprint</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p>Independently compressing nonlinear functions, tokens, and model dimensions can compound approximation errors. I developed a unified framework using structured matrices of polynomial degrees, with entry-wise, token-aligned, and dimension-aligned sparsity coordinating all three kinds of compression.</p>
        <p><strong>Result:</strong> On ViT-S/ImageNet-1K at matched compression, DegreeSpar retained 80.12% accuracy versus 76.41% for independently stacked methods. The preprint reports 2.29×–6.63× speedups across vision and language Transformers.</p>
      </div>
      <figure class="project-figure"><img src="/assets/images/degreespar-original.png" alt="Entry-wise, token-aligned and dimension-aligned sparsity in a shared polynomial-degree optimization space" loading="lazy" decoding="async"><figcaption>Three sparsity structures in a shared degree space.</figcaption></figure>
    </div>
  </article>
  </section>

  <section class="section research-section" id="collaborative-research">
    <h2>Collaborative Research in Trustworthy AI</h2>
    <p>Complementary projects in secure computing, AI security, and interpretability reflect my cross-disciplinary contributions and Ph.D. student co-mentoring.</p>
    <h3 class="research-group-title">Input-Side Optimization and Secure Systems &amp; Hardware</h3>
  <article class="research-project collaborative-project" id="tile">
    <h3>TILE: Input-side optimization</h3>
    <p class="project-meta">ACM ACSAC 2024 · <a href="https://doi.org/10.1109/ACSAC63791.2024.00096">Paper</a></p>
    <p>I contributed to research on input-structure optimization for neural networks, complementing weight-side compression by improving how inputs are organized for encrypted computation.</p>
  </article>

  <article class="research-project collaborative-project" id="silentflow">
    <h3>Silentflow: Resource-limited secure computing</h3>
    <p class="project-meta">ASP-DAC 2026 · <a href="https://doi.org/10.1109/ASP-DAC66049.2026.11420386">Paper</a></p>
    <p>Silentflow combines trusted execution with hardware–algorithm co-design for secure multiparty computation (MPC) on resource-limited systems. I contributed secure-inference and protocol expertise.</p>
  </article>

  <article class="research-project collaborative-project" id="tami-mpc">
    <h3>TAMI-MPC: Efficient nonlinear secure inference</h3>
    <p class="project-meta">DAC 2026 · <a href="https://arxiv.org/abs/2603.24861">arXiv</a></p>
    <p>TAMI-MPC investigates trusted acceleration of minimal-interaction MPC for nonlinear inference. I contributed secure-protocol expertise to this hardware-oriented collaboration.</p>
  </article>

    <h3 class="research-group-title">AI Security and LLM Interpretability</h3>
  <article class="research-project collaborative-project" id="df-logit">
    <h3>DF-LoGiT: AI security · Co-mentored student research</h3>
    <p class="project-meta">ICML 2026 · <a href="https://proceedings.mlr.press/v306/shen26a.html">Paper</a></p>
    <p>This student-led project studies data-free logic-gated backdoor attacks in vision Transformers. I contributed Transformer expertise, research design, and technical guidance, helping distinguish genuinely data-free settings from approaches relying on auxiliary data.</p>
  </article>

  <article class="research-project collaborative-project" id="mixed-topology-sae">
    <h3>AG-SAE: LLM interpretability · Co-mentored student research</h3>
    <p class="project-meta">2026 · Under review · <a href="https://arxiv.org/abs/2609.36294">arXiv preprint</a></p>
    <p>When Trees Are Not Enough explores adaptive graph sparse autoencoders for learning mixed-topology feature graphs. I contributed through research collaboration and student co-mentoring in LLM interpretability.</p>
  </article>
  </section>

  <section class="section research-section" id="selective-privacy">
    <h2>Current Research: Selective Privacy for Foundation Models</h2>
    <p class="project-meta">Postdoctoral research · Iowa State University · Ongoing</p>
    <p>At Iowa State University, I initiated and currently lead research on selectively protecting confidential information in otherwise plaintext foundation-model inputs. Rather than only accelerating encrypted operations, I now ask <strong>which computations must be protected</strong>.</p>
    <p>My current work addresses public–private attention dependencies under explicit leakage assumptions. Preliminary results indicate substantial secure-inference cost reductions in the evaluated mixed-privacy setting, motivating <a href="#thrust-ii">privacy-aware foundation-model design</a>.</p>
  </section>

  <section class="section research-section" id="future-agenda">
    <h2>Independent Future Research Agenda</h2>
    <article class="research-project future-project" id="thrust-i">
      <p class="project-meta">Thrust I · Designing new models and systems</p>
      <h3>Cryptography-Aware Model–Protocol–System Co-Design</h3>
      <p>I will design secure-native compression, nonlinear approximation, and adaptive computation for generative and autoregressive models, addressing repeated attention, stateful inference, and protocol communication.</p>
      <p>Joint cost models and search methods will coordinate architectures, numerical approximations, protocols, and execution backends across heterogeneous edge and cloud resources, targeting Pareto-efficient designs under accuracy, latency, communication, and explicit security constraints.</p>
    </article>
    <article class="research-project future-project" id="thrust-ii">
      <p class="project-meta">Thrust II · Protecting sensitive information adaptively</p>
      <h3>Selective and Adaptive Privacy for Foundation Models</h3>
      <p>Building on my ongoing mixed-privacy research, I will explore architecture-level adaptations and execution plans that reduce costly public–private interactions while preserving explicitly defined protections.</p>
      <p>I will also develop mixed-privacy benchmarks that distinguish cryptographic confidentiality from inferential disclosure through public context or model outputs. AI security and interpretability will inform leakage-aware evaluation of privacy–utility–latency trade-offs.</p>
    </article>
    <article class="research-project future-project" id="thrust-iii">
      <p class="project-meta">Thrust III · Adapting existing scientific models</p>
      <h3>Composable Secure AI Infrastructure for Research Applications</h3>
      <p>Unlike Thrust I, this direction begins with existing scientific models and workflows rather than designing new architectures.</p>
      <div class="research-subproject" id="secure-ai-platforms">
        <h4>Secure AI Platforms</h4>
        <p>I will develop requirement-driven transformations and modular interfaces for adapting supported plaintext models to secure execution. Beyond operator-level compilation, these tools will optimize entire workloads under quality, confidentiality, and resource constraints, addressing error propagation, compatibility, composable security assumptions, and infeasible requirements.</p>
      </div>
      <div class="research-subproject" id="interdisciplinary-ai">
        <h4>Domain-Specific Secure AI: Healthcare and Agriculture</h4>
        <p><strong>Healthcare.</strong> I will seek collaborations to adapt existing clinical models to secure execution, protecting sensitive patient information under explicit confidentiality requirements and clinically meaningful quality targets.</p>
        <p><strong>Agriculture.</strong> I will explore secure AI workflows for distributed field imagery, production records, and domain models managed by different organizations. Local preprocessing, secure-model adaptation, and communication-efficient inference can enable authorized analyses under realistic edge–cloud constraints. This direction builds on my participation in an early-stage interdisciplinary secure-AI platform concept.</p>
        <p>These prospective collaborations will inform research in workload adaptation, privacy evaluation, and distributed execution.</p>
      </div>
    </article>
  </section>

  <section class="section research-section" id="research-group">
    <h2>Research Group Vision and Collaboration</h2>
    <p>In the first two years, I envision student-led projects that establish benchmarks, cost models, and prototypes across the three thrusts. In years three to five, I aim to integrate these foundations into reusable systems, open research tools, and interdisciplinary projects, supporting both fundamental and applied research.</p>
    <p>My funding strategy combines prospective PI-led proposals to NSF SaTC and related CISE programs with collaborative proposals in healthcare and agriculture. I bring technical proposal-development experience from a faculty-led NSF cybersecurity proposal and an early-stage interdisciplinary secure-AI platform concept.</p>
    <p class="research-path"><a href="/#research-roadmap">Return to research roadmap ↑</a></p>
  </section>
</div>
