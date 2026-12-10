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
  <p class="research-lead">My research advances <strong>trustworthy AI from model design to secure computing infrastructure</strong>, with a core focus on making privacy-preserving AI practical. AI models optimized for conventional computation are not necessarily efficient under security and privacy constraints. I address this mismatch by jointly designing machine learning models, cryptographic mechanisms, and computing systems.</p>
  <p>My work spans efficient secure inference, Transformer and foundation-model privacy, AI security, interpretability, and secure hardware. These complementary perspectives connect fundamental methods with real-world applications in a cohesive, long-term research program.</p>
  <p class="research-path"><a href="/#research-roadmap">Interactive research roadmap</a> · <a href="/publications/">Full publication record</a> · <a href="/Yifei_Cai_CV.pdf">CV (PDF)</a></p>

  <nav class="research-contents" aria-label="Research page contents">
    <a href="#core-research">Core research</a>
    <a href="#collaborative-research">Collaborative research</a>
    <a href="#selective-privacy">Current research</a>
    <a href="#future-agenda">Future research agenda</a>
  </nav>
  <div class="research-quick-index" aria-label="Project index">
    <p><strong>Core projects</strong> <a href="#hunter">Hunter</a> · <a href="#mosaic">MOSAIC</a> · <a href="#strianet">StriaNet</a> · <a href="#secdtd">SecDTD</a> · <a href="#degreespar">DegreeSpar</a></p>
    <p><strong>Collaborations</strong> <a href="#tile">TILE</a> · <a href="#silentflow">Silentflow</a> · <a href="#tami-mpc">TAMI-MPC</a> · <a href="#df-logit">DF-LoGiT</a> · <a href="#mixed-topology-sae">AG-SAE</a></p>
    <p><strong>Ongoing and future</strong> <a href="#selective-privacy">Foundation-model privacy</a> · <a href="#secure-ai-platforms">Secure AI platforms</a> · <a href="#interdisciplinary-ai">Domain-specific secure AI</a></p>
  </div>

  <section class="section research-section" id="core-research">
    <h2>Core Research Program</h2>
    <p>My research progresses from cryptography-aware optimization to secure-native model design, and from static model compression to adaptive and unified Transformer computation. The following first-author projects trace that progression. From MOSAIC through DegreeSpar, I originated the core research questions and led technical design, implementation, and evaluation.</p>
    <h3 class="research-group-title">Cryptography-Aware Model Optimization and Secure-Native Design</h3>
  <article class="research-project" id="hunter">
    <div class="project-heading"><h3>Hunter: HE-friendly structured pruning</h3><p class="project-meta">ACM AsiaCCS 2022 · First-author research · <a href="https://doi.org/10.1145/3488932.3517401">Paper / DOI</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p><strong>Research question.</strong> A sparse neural network can still require nearly the same encrypted operations as a dense one. Packed homomorphic encryption (HE) evaluates groups of values together, so removing individual weights does not necessarily eliminate expensive ciphertext rotations.</p>
        <p><strong>Approach.</strong> I designed and evaluated structured pruning that targets internal, diagonal, and external computational structures specific to HE. Removing a complete structure can eliminate its associated operations, directly linking model compression to encrypted execution cost.</p>
        <p><strong>Contribution and significance.</strong> Hunter established the cost-aware foundation of my doctoral research and raised the question of how to make these constraints less restrictive for model accuracy.</p>
      </div>
      <figure class="project-figure "><img src="/assets/images/hunter-pruning.svg?v=3" alt="Comparison of HE-friendly diagonal, unstructured, and conventional structured pruning" loading="lazy" decoding="async"><figcaption>Pruning entire HE-friendly structures rather than isolated weights.</figcaption></figure>
    </div>
    <p class="project-next"><a href="#mosaic">Next research direction: MOSAIC →</a> <span>·</span> <a href="/#selected-hunter">Homepage highlight</a></p>
  </article>

  <article class="research-project" id="mosaic">
    <div class="project-heading"><h3>MOSAIC: Flexible prune-and-assemble optimization</h3><p class="project-meta">ACM AsiaCCS 2024 · First-author research · <a href="https://doi.org/10.1145/3634737.3637680">Paper / DOI</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p><strong>Research question.</strong> HE-friendly structures become coarse when many channels are packed together. Directly pruning these large groups can remove important weights even when substantial redundancy remains elsewhere in a network.</p>
        <p><strong>Approach.</strong> I initiated and led the development of a prune-and-assemble approach that separates fine-grained pruning from HE-friendly structure formation. Function-preserving input and output channel transformations assemble pruned units into structures whose removal reduces cryptographic operations.</p>
        <p><strong>Contribution and significance.</strong> MOSAIC improves the flexibility of HE-aware pruning, while revealing a more fundamental limitation: conventional architectures were not designed around the cost structure of encrypted computation.</p>
      </div>
      <figure class="project-figure "><img src="/assets/images/mosaic-prune-assemble.svg?v=2" alt="Fine-grained kernel pruning followed by channel reordering to assemble a diagonal HE-friendly structure" loading="lazy" decoding="async"><figcaption>Fine-grained pruning followed by function-preserving channel reordering.</figcaption></figure>
    </div>
    <p class="project-next"><a href="#strianet">Next research direction: StriaNet →</a> <span>·</span> <a href="/#selected-mosaic">Homepage highlight</a></p>
  </article>

  <article class="research-project" id="strianet">
    <div class="project-heading"><h3>StriaNet: Secure-native neural architecture design</h3><p class="project-meta">IEEE SaTML 2026 · First-author research · <a href="https://doi.org/10.1109/SaTML68715.2026.00056">Paper / DOI</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p><strong>Research question.</strong> Pruning plaintext-designed networks can only exploit existing redundancy. Conventional choices such as kernel size and channel width do not have the same cost implications under HE as they do in plaintext.</p>
        <p><strong>Approach.</strong> I developed HE-efficient building blocks and network architectures designed around cryptographic execution from the outset. StriaBlock uses an external-rotation-free diagonal convolution pattern and equivalent training and deployment forms, enabling efficient training and lower encrypted inference cost.</p>
        <p><strong>Contribution and significance.</strong> On Tiny ImageNet, StriaNet-M1 achieved 67.49% accuracy with 53.76 s of HE linear-layer computation, compared with 65.54% and 106.43 s for an HE-aware-pruned ResNet-50. This result supports secure-native architecture design rather than treating security as an afterthought.</p>
      </div>
      <figure class="project-figure project-figure-compact"><img src="/assets/images/striablock-compact.png" alt="StriaBlock inference and training forms with an external-rotation-free convolution pattern" loading="lazy" decoding="async"><figcaption>StriaBlock: an external-rotation-free convolution pattern.</figcaption></figure>
    </div>
    <p class="project-next"><a href="#secdtd">Next research direction: SecDTD →</a> <span>·</span> <a href="/#selected-strianet">Homepage highlight</a></p>
  </article>


    <h3 class="research-group-title">Efficient Secure Transformer Inference</h3>
  <article class="research-project" id="secdtd">
    <div class="project-heading"><h3>SecDTD: Dynamic token drop for secure Transformer inference</h3><p class="project-meta">IEEE EuroS&P 2026 · First-author research · <a href="https://doi.org/10.1109/EuroSP68448.2026.00050">Paper / DOI</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p><strong>Research question.</strong> Transformers incur high secure-inference costs as token sequences grow. Conventional token dropping can require expensive nonlinear computations before determining which tokens to remove, and revealing the selection can expose information about private inputs.</p>
        <p><strong>Approach.</strong> I developed early, Softmax-independent token scoring and an oblivious median-selection protocol (OMSel) to support private dynamic token dropping. Earlier selection reduces work in subsequent linear and nonlinear operations, including Softmax itself.</p>
        <p><strong>Contribution and significance.</strong> Across eight GLUE tasks, SecDTD achieved up to 4.47× end-to-end acceleration without accuracy loss in the evaluated tasks under a two-party semi-honest threat model, while keeping selection decisions private. This shifted my research from static model redundancy to input-dependent computation.</p>
      </div>
      <figure class="project-figure "><img src="/assets/images/secdtd-comparison.png" alt="Comparison of post-Softmax token dropping and pre-Softmax token dropping" loading="lazy" decoding="async"><figcaption>Moving token selection before Softmax reduces more of the secure inference workload.</figcaption></figure>
    </div>
    <p class="project-next"><a href="#degreespar">Next research direction: DegreeSpar →</a> <span>·</span> <a href="/#selected-secdtd">Homepage highlight</a></p>
  </article>

  <article class="research-project" id="degreespar">
    <div class="project-heading"><h3>DegreeSpar: Unified compression through structured degree sparsity</h3><p class="project-meta">2026 arXiv preprint · Under review · First-author research · <a href="https://arxiv.org/abs/2609.32204">arXiv preprint</a></p></div>
    <div class="project-layout">
      <div class="project-body">
        <p><strong>Research question.</strong> Nonlinear functions, token sequences, and model dimensions are all significant sources of secure Transformer cost. Applying compression strategies independently can accumulate approximation errors and produce a suboptimal accuracy–latency trade-off.</p>
        <p><strong>Approach.</strong> I developed a unified optimization framework using structured matrices of nonlinear polynomial degrees. Entry-wise, token-aligned, and dimension-aligned sparsity coordinate function simplification, token reduction, and model pruning within a shared optimization space.</p>
        <p><strong>Contribution and significance.</strong> On ViT-S/ImageNet-1K at matched compression, DegreeSpar retained 80.12% accuracy versus 76.41% for independently stacked methods. The preprint reports speedups of 2.29×–6.63× across vision and language Transformers. This work motivates joint model–protocol–system optimization.</p>
      </div>
      <figure class="project-figure "><img src="/assets/images/degreespar-original.png" alt="Entry-wise, token-aligned and dimension-aligned sparsity in a shared polynomial-degree optimization space" loading="lazy" decoding="async"><figcaption>A shared degree-sparsity space coordinates three kinds of compression.</figcaption></figure>
    </div>
    <p class="project-next"><a href="#thrust-i">Next research direction: Cryptography-aware co-design →</a> <span>·</span> <a href="/#selected-degreespar">Homepage highlight</a></p>
  </article>
  </section>

  <section class="section research-section" id="collaborative-research">
    <h2>Collaborative Research in Trustworthy AI</h2>
    <p>My collaborative work extends the core research program across complementary areas in AI and computing systems. These projects reflect cross-disciplinary technical contributions and student co-mentoring, distinct from the first-author research above.</p>
    <h3 class="research-group-title">Input-Side Optimization and Secure Systems &amp; Hardware</h3>
  <article class="research-project collaborative-project" id="tile">
    <h3>TILE: Input-side optimization</h3>
    <p class="project-meta">ACM ACSAC 2024 · <a href="https://doi.org/10.1109/ACSAC63791.2024.00096">Paper</a></p>
    <p>TILE investigates input-structure optimization for neural networks to accelerate secure inference. It complements weight-side compression by considering how the organization of inputs affects encrypted computation. I contributed to this collaborative research, extending the cost-aware perspective beyond model parameters.</p>
  </article>

  <article class="research-project collaborative-project" id="silentflow">
    <h3>Silentflow: Resource-limited secure computing</h3>
    <p class="project-meta">ASP-DAC 2026 · <a href="https://doi.org/10.1109/ASP-DAC66049.2026.11420386">Paper</a></p>
    <p>Silentflow explores trusted execution and hardware–algorithm co-design for efficient secure multiparty computation (MPC) under resource constraints. I contributed secure-inference and protocol expertise, drawing on my electrical engineering background to connect cryptographic algorithms with hardware capabilities.</p>
  </article>

  <article class="research-project collaborative-project" id="tami-mpc">
    <h3>TAMI-MPC: Efficient nonlinear secure inference</h3>
    <p class="project-meta">DAC 2026 · <a href="https://arxiv.org/abs/2603.24861">arXiv</a></p>
    <p>TAMI-MPC investigates trusted acceleration of minimal-interaction MPC for nonlinear inference. My contribution centered on secure-protocol expertise in a hardware-oriented collaboration. Together with Silentflow, it informs my interest in co-design across algorithms, protocols, and heterogeneous execution resources.</p>
  </article>


    <h3 class="research-group-title">AI Security and LLM Interpretability</h3>
  <article class="research-project collaborative-project" id="df-logit">
    <h3>DF-LoGiT: AI security · Co-mentored student research</h3>
    <p class="project-meta">ICML 2026 · <a href="https://proceedings.mlr.press/v306/shen26a.html">Paper</a></p>
    <p>This student-led project studies data-free logic-gated backdoor attacks in vision Transformers. I contributed Transformer expertise, technical guidance, and research design, helping sharpen the distinction between genuinely data-free settings and approaches relying on auxiliary data. It broadens my research perspective from confidentiality to model security and adversarial evaluation.</p>
  </article>

  <article class="research-project collaborative-project" id="mixed-topology-sae">
    <h3>AG-SAE: LLM interpretability · Co-mentored student research</h3>
    <p class="project-meta">2026 arXiv preprint · Under review · <a href="https://arxiv.org/abs/2609.36294">arXiv preprint</a></p>
    <p>When Trees Are Not Enough explores adaptive graph sparse autoencoders for learning mixed-topology feature graphs. I contributed through collaborative research and Ph.D. student co-mentoring. This line of work connects interpretability and internal representation analysis to broader questions in trustworthy AI.</p>
  </article>
  </section>

  <section class="section research-section" id="selective-privacy">
    <h2>Current Research: Selective Privacy for Foundation Models</h2>
    <p class="project-meta">Postdoctoral research · Iowa State University · Ongoing</p>
    <p>At Iowa State University, I initiated and currently lead research on selectively protecting confidential information in otherwise plaintext foundation-model inputs. Rather than only accelerating encrypted operations, I now ask <strong>which computations must be protected</strong>.</p>
    <p>Transformer attention propagates dependencies between public and private information throughout execution. Input-level separation alone does not establish safe or efficient computation. My research investigates these dependencies under explicit leakage assumptions, seeking to avoid unnecessary cryptographic computation while retaining the protection required for designated information.</p>
    <p>Preliminary results indicate substantial secure-inference cost reductions in the evaluated mixed-privacy setting. This is ongoing work and motivates my independent agenda on privacy-aware foundation-model design and leakage-aware evaluation.</p>
    <p class="project-next"><a href="#thrust-ii">Future direction: Selective and adaptive privacy →</a></p>
  </section>

  <section class="section research-section" id="future-agenda">
    <h2>Independent Future Research Agenda</h2>
    <p>My long-term goal is to advance trustworthy AI across algorithms, secure computing infrastructure, and domain applications. I pursue three connected directions, each addressing a distinct research question.</p>
    <article class="research-project future-project" id="thrust-i">
      <p class="project-meta">Thrust I · Designing new models and systems</p>
      <h3>Cryptography-Aware Model–Protocol–System Co-Design</h3>
      <p>How should AI computation be designed for secure execution from the outset? I will extend secure-native compression, nonlinear approximation, and adaptive computation toward emerging generative and autoregressive models, where repeated attention, stateful inference, and protocol communication create distinct bottlenecks.</p>
      <p>I will develop joint cost models and search methods across architectures, numerical approximations, cryptographic protocols, and execution backends. Building on secure hardware collaborations, I will investigate how these choices interact across heterogeneous edge and cloud resources, targeting Pareto-efficient designs under model quality, latency, communication, and explicit security constraints.</p>
      <p class="project-next">Research foundations: <a href="#strianet">StriaNet</a> · <a href="#secdtd">SecDTD</a> · <a href="#degreespar">DegreeSpar</a> · <a href="#silentflow">Silentflow</a> · <a href="#tami-mpc">TAMI-MPC</a></p>
    </article>
    <article class="research-project future-project" id="thrust-ii">
      <p class="project-meta">Thrust II · Protecting sensitive information adaptively</p>
      <h3>Selective and Adaptive Privacy for Foundation Models</h3>
      <p>I will investigate privacy-aware foundation-model architectures and execution plans that determine where cryptographic computation is essential and where plaintext processing remains consistent with stated protection requirements. Model-level adaptations may reduce costly public–private interactions without weakening the promised protection.</p>
      <p>A complementary direction is leakage-aware evaluation. Even if designated values remain confidential, adversaries may infer sensitive information from public context or model outputs. Drawing on AI security and interpretability, I will develop mixed-privacy benchmarks and evaluate privacy–utility–latency trade-offs, distinguishing cryptographic confidentiality from inferential disclosure.</p>
      <p class="project-next">Research foundations: <a href="#selective-privacy">Current postdoctoral research</a> · <a href="#df-logit">DF-LoGiT</a> · <a href="#mixed-topology-sae">AG-SAE</a></p>
    </article>
    <article class="research-project future-project" id="thrust-iii">
      <p class="project-meta">Thrust III · Adapting existing scientific models</p>
      <h3>Composable Secure AI Infrastructure for Research Applications</h3>
      <p>Unlike Thrust I, this direction begins with existing models and workflows developed by domain scientists. I will investigate requirement-driven transformations and modular interfaces that coordinate model adaptations and protocol choices across entire workloads, subject to application-specific quality, confidentiality, and resource requirements.</p>
      <div class="research-subproject" id="secure-ai-platforms">
        <h4>Secure AI Platforms</h4>
        <p>My goal is to develop reusable tools that adapt supported plaintext models to secure execution without requiring users to become cryptographic specialists. Existing secure compilers translate supported operators; the research challenge is to optimize the full workload while managing error propagation, compatibility, composable security assumptions, and cases where no feasible implementation meets the requirements. This platform direction can integrate advances in secure model optimization and selective foundation-model privacy.</p>
      </div>
      <div class="research-subproject" id="interdisciplinary-ai">
        <h4>Domain-Specific Secure AI: Healthcare and Agriculture</h4>
        <p><strong>Healthcare.</strong> I will seek collaborations to adapt existing clinical models to secure execution, protecting sensitive patient information under explicit confidentiality requirements and clinically meaningful quality targets.</p>
        <p><strong>Agriculture.</strong> I will explore secure AI workflows for distributed field imagery, production records, and domain models managed by different organizations. Local preprocessing, secure-model adaptation, and communication-efficient inference can enable authorized analyses under realistic edge–cloud constraints. This direction builds on my participation in an early-stage interdisciplinary secure-AI platform concept.</p>
        <p>These prospective applications will expose fundamental research questions in workload adaptation, privacy evaluation, and distributed execution. They are research directions rather than deployed platforms.</p>
      </div>
      <p class="project-next">Related foundations: <a href="#mosaic">Model adaptation</a> · <a href="#degreespar">Joint optimization</a> · <a href="#selective-privacy">Selective privacy</a></p>
    </article>
  </section>

  <section class="section research-section" id="research-group">
    <h2>Research Group Vision and Collaboration</h2>
    <p>My initial research priorities include secure autoregressive-inference cost models, mixed-privacy evaluation benchmarks, and secure-model adaptation prototypes. Over time, I aim to integrate these methods into reusable systems, open research tools, and interdisciplinary projects. I envision student-led research spanning fundamental algorithms and applied systems, supported by collaborations in AI, cybersecurity, computer engineering, healthcare, and agriculture.</p>
    <p>I have contributed to the technical development of a faculty-led NSF cybersecurity proposal and an early-stage interdisciplinary secure-AI platform concept. My future funding strategy combines independent proposals on secure AI methods, including potential NSF SaTC and related CISE opportunities, with application-driven collaborative research. These are prospective directions, not awarded grants.</p>
    <p class="research-path"><a href="/teaching/">Teaching and mentoring</a> · <a href="/publications/">Publications</a> · <a href="/#research-roadmap">Return to research roadmap ↑</a></p>
  </section>
</div>
