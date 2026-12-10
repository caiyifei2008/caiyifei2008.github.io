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

<div class="research-page research-narrative" id="research-overview">
  <h1>Research</h1>
  <p class="research-subtitle">Secure, Private, and Efficient AI Systems</p>
  <p class="research-lead">My research advances <strong>trustworthy AI from model design to secure computing infrastructure</strong>, with a core focus on making privacy-preserving AI practical. I approach security not simply as an additional constraint on conventional AI, but as a design principle that changes how models, protocols, and systems should be optimized together.</p>

  <nav class="research-route-nav" aria-label="Explore the research program">
    <div class="research-index-heading"><strong>From research foundations to future directions</strong><a href="/#research-roadmap">Interactive roadmap →</a></div>
    <div class="research-route-links">
      <a href="#core-research">Research foundations</a>
      <a href="#collaborative-research">Complementary branches</a>
      <a href="#selective-privacy">Current research</a>
      <a href="#future-agenda">Independent agenda</a>
    </div>
  </nav>

  <section class="section research-section" id="core-research">
    <h2>Research Foundations</h2>
    <p>My core first-author research began with a mismatch between machine learning optimization and cryptographic computation. It has evolved from adapting existing networks to designing secure-native architectures, and from static model compression to adaptive and jointly optimized Transformer computation. From MOSAIC through DegreeSpar, I originated the core research questions and led technical design, implementation, and evaluation.</p>

    <h3 class="research-branch-heading">From cryptography-aware optimization to secure-native design</h3>
    <p class="research-branch-question">How can model design account for the actual cost of encrypted computation?</p>
    <div class="research-lane core-lane">
      <article class="research-milestone" id="hunter">
        <h4>Hunter <span class="milestone-year">· AsiaCCS 2022</span></h4>
        <p><strong>Aligning optimization with cryptography.</strong> My doctoral research began by identifying why reducing model size does not necessarily reduce encrypted computation. Hunter established a way to optimize structures that matter to homomorphic encryption (HE), rather than relying on conventional sparsity metrics.</p>
      </article>
      <article class="research-milestone" id="mosaic">
        <h4>MOSAIC <span class="milestone-year">· AsiaCCS 2024</span></h4>
        <p><strong>Expanding the optimization space.</strong> The structural constraints identified in Hunter motivated a more flexible approach. MOSAIC decouples pruning from HE-friendly structure formation, revealing that the remaining limitation lies partly in the architecture of the original model.</p>
      </article>
      <article class="research-milestone" id="strianet">
        <h4>StriaNet <span class="milestone-year">· SaTML 2026</span></h4>
        <p><strong>Designing for security from the outset.</strong> Rather than continuing to retrofit conventional networks, StriaNet places cryptographic cost at the center of architecture design. This shifts the research question from how to compress an existing model to how to design a model that is inherently suitable for secure execution.</p>
      </article>
    </div>
    <p class="research-insight"><strong>Research principle:</strong> Security-aware model optimization requires understanding which computational structures actually determine cryptographic cost. This foundation extends beyond a particular architecture or protocol.</p>

    <h3 class="research-branch-heading">From adaptive token computation to unified Transformer optimization</h3>
    <p class="research-branch-question">How can the same principle address the more diverse sources of cost in Transformers?</p>
    <div class="research-lane core-lane">
      <article class="research-milestone" id="secdtd">
        <h4>SecDTD <span class="milestone-year">· EuroS&amp;P 2026</span></h4>
        <p><strong>From static to input-dependent redundancy.</strong> Transformer inference exposes opportunities beyond model parameters. SecDTD extends my research to private, adaptive token selection, bringing the cost of the selection mechanism itself into the optimization problem.</p>
      </article>
      <article class="research-milestone" id="degreespar">
        <h4>DegreeSpar <span class="milestone-year">· Preprint · 2026</span></h4>
        <p><strong>From individual methods to joint optimization.</strong> Token reduction, model-dimension pruning, and nonlinear approximation affect one another. DegreeSpar brings them into a unified optimization space instead of stacking independently designed methods, advancing my research toward coordinated model–protocol–system design.</p>
      </article>
    </div>
    <p>Together, SecDTD and DegreeSpar mark a progression from adaptive token computation to unified Transformer optimization, laying the foundation for <a href="#thrust-i">Thrust I: cryptography-aware co-design</a>.</p>
  </section>

  <section class="section research-section" id="collaborative-research">
    <h2>Complementary Research Branches</h2>
    <p>The collaborative branches of the roadmap broaden the core program in two directions: toward the systems that execute secure AI, and toward the security and interpretability of AI models themselves. My roles here include technical collaboration and student co-mentoring, distinct from my first-author research above.</p>

    <h3 class="research-branch-heading">Input-side optimization, secure systems, and hardware</h3>
    <div class="research-lane related-lane">
      <article class="research-milestone" id="tile">
        <h4>TILE <span class="milestone-year">· ACSAC 2024</span></h4>
        <p>Complementing weight-side optimization, TILE explores how the organization of inputs affects encrypted computation. I contributed to this input-side secure-inference research.</p>
      </article>
      <article class="research-milestone" id="silentflow">
        <h4>Silentflow <span class="milestone-year">· ASP-DAC 2026</span></h4>
        <p>Silentflow extends the efficiency question to resource-limited secure multiparty computation (MPC) through trusted execution and hardware–algorithm co-design.</p>
      </article>
      <article class="research-milestone" id="tami-mpc">
        <h4>TAMI-MPC <span class="milestone-year">· DAC 2026</span></h4>
        <p>TAMI-MPC investigates trusted acceleration for minimal-interaction MPC, addressing nonlinear secure inference from a hardware–protocol perspective.</p>
      </article>
    </div>
    <p>My secure-inference and protocol contributions to these collaborations complement model-level research with an understanding of cryptographic execution and heterogeneous computing resources. They inform <a href="#thrust-i">joint model–protocol–system optimization</a> and <a href="#thrust-iii">secure AI infrastructure</a>.</p>

    <h3 class="research-branch-heading">AI security and LLM interpretability</h3>
    <div class="research-lane related-lane">
      <article class="research-milestone" id="df-logit">
        <h4>DF-LoGiT <span class="milestone-year">· ICML 2026 · Co-mentored student research</span></h4>
        <p>Data-free backdoor attacks in vision Transformers provide a complementary perspective on model security and adversarial evaluation. I contributed Transformer expertise, research design, and technical guidance.</p>
      </article>
      <article class="research-milestone" id="mixed-topology-sae">
        <h4>AG-SAE <span class="milestone-year">· Preprint · 2026 · Co-mentored student research</span></h4>
        <p>Adaptive graph sparse autoencoders explore how mixed-topology feature structures can be learned from model representations. I contributed through research collaboration and Ph.D. student co-mentoring.</p>
      </article>
    </div>
    <p>These student-led collaborations inform a broader view of trustworthy AI: confidentiality alone does not resolve questions about what a model learns, reveals, or does under adversarial conditions. They provide complementary expertise for <a href="#thrust-ii">leakage-aware privacy evaluation</a>.</p>
  </section>

  <section class="section research-section" id="selective-privacy">
    <h2>Current Research: Selective Privacy for Foundation Models</h2>
    <p class="project-meta">Postdoctoral research · Iowa State University · Ongoing</p>
    <p>My postdoctoral research introduces a new question: <strong>rather than only accelerating protected computation, which computations actually need to be protected?</strong> I initiated and currently lead research on selectively protecting confidential information in otherwise plaintext foundation-model inputs.</p>
    <p>Because Transformer attention mixes public and private information throughout execution, this question cannot be answered by separating inputs alone. I study the resulting dependencies under explicit leakage assumptions. Preliminary results show substantial cost reductions in the evaluated mixed-privacy setting.</p>
    <p>This transition connects the core efficiency program with a new research direction: privacy-aware model design and adaptive execution, informed by explicit protection requirements and leakage evaluation.</p>
  </section>

  <section class="section research-section" id="future-agenda">
    <h2>Independent Future Research Agenda</h2>
    <p>My independent program connects the roadmap's methodological foundations and complementary branches to three research thrusts. They address distinct design problems: creating secure-native AI, protecting sensitive information selectively, and adapting existing scientific workloads for secure execution.</p>

    <article class="research-thrust" id="thrust-i">
      <div class="thrust-label">Thrust I</div>
      <h3>Cryptography-Aware Model–Protocol–System Co-Design</h3>
      <p class="research-branch-question">How should new AI computation be designed for secure execution?</p>
      <p>I will develop secure-native architectures, compression, nonlinear approximations, and adaptive computation for generative and autoregressive models. Joint cost models and search methods will coordinate model design, cryptographic protocols, and execution backends across edge and cloud resources, targeting Pareto-efficient designs under model quality, latency, communication, and explicit security constraints.</p>
      <p class="thrust-foundation">Builds on <a href="#core-research">core secure-inference research</a> and <a href="#silentflow">hardware–protocol collaborations</a>.</p>
    </article>

    <article class="research-thrust" id="thrust-ii">
      <div class="thrust-label">Thrust II</div>
      <h3>Selective and Adaptive Privacy for Foundation Models</h3>
      <p class="research-branch-question">How can sensitive information be protected without unnecessarily encrypting the entire workload?</p>
      <p>I will investigate privacy-aware architecture and execution plans that reduce costly public–private interactions while retaining explicitly defined protections. Reproducible mixed-privacy benchmarks will distinguish cryptographic confidentiality from inferential disclosure through public context or outputs, using insights from AI security and interpretability to identify leakage pathways and guide privacy-aware design.</p>
      <p class="thrust-foundation">Builds on <a href="#selective-privacy">current postdoctoral research</a>, <a href="#df-logit">AI security</a>, and <a href="#mixed-topology-sae">LLM interpretability</a>.</p>
    </article>

    <article class="research-thrust" id="thrust-iii">
      <div class="thrust-label">Thrust III</div>
      <h3>Composable Secure AI Infrastructure for Research Applications</h3>
      <p class="research-branch-question">How can existing scientific models and workflows be adapted to secure execution?</p>
      <p>Unlike Thrust I, this direction begins with models that domain researchers already use. The two application-oriented nodes in the roadmap represent connected research streams within this thrust.</p>
      <div class="research-lane future-lane">
        <article class="research-milestone" id="secure-ai-platforms">
          <h4>Secure AI Platforms</h4>
          <p>I will investigate requirement-driven model transformations and modular interfaces that coordinate adaptations and protocol choices across entire workloads, beyond translating individual operators. Key challenges include error propagation, compatibility, composable security assumptions, and determining when application requirements cannot be met.</p>
        </article>
        <article class="research-milestone" id="interdisciplinary-ai">
          <h4>Domain-Specific Secure AI</h4>
          <p><strong>Healthcare:</strong> I will seek collaborations to adapt existing clinical models for secure execution under patient-data confidentiality requirements and clinically meaningful quality targets.</p>
          <p><strong>Agriculture:</strong> Building on my participation in an early-stage interdisciplinary platform concept, I will explore authorized analysis across distributed field imagery, production records, and domain models, with realistic edge–cloud constraints.</p>
        </article>
      </div>
      <p>These prospective applications will expose new fundamental problems in workload adaptation, privacy evaluation, and distributed execution, while providing concrete settings for validating the methods developed in Thrusts I and II.</p>
    </article>
  </section>

  <section class="section research-section" id="research-group">
    <h2>Building an Independent Research Group</h2>
    <p>My initial priorities are student-led research on secure autoregressive inference, mixed-privacy evaluation, and secure-model adaptation. Over the first five years, I aim to connect these foundations through reusable systems, open research tools, and interdisciplinary projects.</p>
    <p>I plan to pursue PI-led proposals to NSF SaTC and related CISE programs for Thrusts I and II, alongside collaborative proposals in healthcare and agriculture for Thrust III. My technical participation in a faculty-led cybersecurity proposal and an early-stage interdisciplinary secure-AI platform concept provides proposal-development experience.</p>
  </section>
</div>
