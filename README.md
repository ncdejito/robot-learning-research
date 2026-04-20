# 🤖 Robot Learning Research — A Practitioner's Guide

> **What this is:** A curated map of robot learning research for people who want to *build* in the space. Every entry is here because it teaches something fundamental or represents a genuine capability shift. Entries marked ♥️ are personal top picks.
>
> **What this isn't:** A comprehensive survey. The field moves fast. If you want everything, you'll get nothing useful.
>
> **Last updated:** April 2026 | Contributions welcome via PR or issue.

---

## Table of Contents

1. [How to Use This Guide](#how-to-use-this-guide)
2. [The Landscape: Approaches to Robot Learning](#the-landscape-approaches-to-robot-learning)
3. [Seminal Works — The Timeline That Matters](#seminal-works--the-timeline-that-matters)
4. [Core Algorithms & Architectures](#core-algorithms--architectures)
5. [Current Frontier Models](#current-frontier-models)
6. [Learning Resources](#learning-resources)
7. [Where Research Happens — Conferences](#where-research-happens--conferences)
8. [Limitations & Anti-Hype Reading](#limitations--anti-hype-reading)
9. [Exploratory Directions](#exploratory-directions)
10. [Application Domains](#application-domains)

---

## How to Use This Guide

**If you're new to the field:** Start with [The Landscape](#the-landscape-approaches-to-robot-learning) to build a mental model, then follow the [Seminal Works](#seminal-works--the-timeline-that-matters) timeline before touching any current papers.

**If you're evaluating a trend:** Check [Limitations & Anti-Hype Reading](#limitations--anti-hype-reading) first. Understanding why something *doesn't* work is more valuable than knowing it exists.

**If you're building:** The [Core Algorithms](#core-algorithms--architectures) section gives you the mechanism-first explanations you need before picking a method.

**Notation:**
- ♥️ — Strong personal recommendation; read this before others in the section
- ⚠️ — Promising but check limitations carefully before committing
- 🔬 — Primarily research-stage; not production-ready

---

## The Landscape: Approaches to Robot Learning

The field has roughly four paradigms. Understanding the trade-offs between them is more valuable than mastering any one. They are not in competition — different tasks genuinely call for different approaches.

**Classical / Modular Robotics**
Hand-engineered pipelines where perception, planning, and control are separate, independently-tuned components. Highly interpretable, fails predictably, extremely inflexible to distribution shift. Still dominant in structured industrial settings. The ceiling is real but so is the reliability.

**Component-Based ML**
Individual ML models replace specific modules in a classical pipeline (e.g., a learned grasp predictor, a learned depth estimator). More flexible than classical but retains modularity and interpretability. A good middle path when you only have one hard subproblem.

**End-to-End Learning**
A single model maps raw sensory input directly to actions. Flexible in principle; in practice, brittle and data-hungry. The flexibility only pays off when you have the data and compute to support it. Most production failures of "AI robots" trace back to premature end-to-end bets.

**Imitation Learning (IL)**
Learn behavior by imitating expert demonstrations rather than hand-coding reward functions. The dominant paradigm right now for manipulation. Two flavors worth knowing:

- *Behavior Cloning (BC)* — Supervised learning on (observation, action) pairs. Simple, works surprisingly well, fails when test distribution diverges from demonstrations. [How generalizable is BC? — TRI](https://www.tri.global/research/how-generalizable-my-behavior-cloning-policy-statistical-approach-trustworthy-performance)
- *DAgger* — Addresses BC's compounding error problem by iteratively collecting more demonstrations in states the policy actually visits. [Docs](https://imitation.readthedocs.io/en/latest/algorithms/dagger.html)

**Deep Reinforcement Learning (RL)**
The agent learns from reward signals through trial and error. High ceiling, extremely data-inefficient in the real world. Sim-to-real transfer is the central unsolved challenge. See [Anti-Hype](#limitations--anti-hype-reading) before investing here.

---

## Seminal Works — The Timeline That Matters

These are not "interesting papers." These are the works that changed what was possible or opened an entire research direction. Read them in order; each one makes more sense knowing what came before.

**2026 — Closing the Execution Gap**
- ♥️ **sudo R1** (sudo robotics, 2026) — [Website](https://www.sudo.ai/) — A manipulation-centric foundation model that rejects action chunking entirely in favor of a fully closed-loop policy at 15–25 Hz. Every control step is observation-conditioned, enabling mid-grasp recovery and target tracking that chunking-based architectures cannot do. Trained on simulation data only (zero real-world demonstrations). The strongest current argument that sim-only training can approach production-grade reliability for picking.
- ♥️ **AgiBot GO-2** (AGIBOT, April 2026) — [Report](https://humanoidroboticstechnology.com/uncategorised/agibot-announces-genie-operator-2-a-naext-gen-embodied-foundation-model/) — Directly targets the *semantic-actuation gap*: the failure mode where a robot plans correctly but executes unreliably. Uses action chain-of-thought to make execution follow reasoning explicitly. Claims SOTA on LIBERO (98.5% average success) and 82.9% real-world success rate from simulation-only training. Core contributions accepted at CVPR 2026 and ACL 2026. Pair with the AgiBot World 2026 dataset for training.
- **AGIBOT WORLD 2026 Dataset** — [Overview](https://www.therobotreport.com/agibot-world-2026-dataset-open-source-accelerate-embodied-ai-development/) — Released open-source in 5 phases aligned to research directions. Includes whole-body control data, force-controlled trajectories, error-recovery annotations, and 1:1 digital twin simulation counterparts. The most comprehensive openly available robot learning dataset as of this writing.
- ⚠️ **vla-eval** (March 2026) — [Paper](https://arxiv.org/abs/2603.13966) — A unified evaluation harness covering 13 simulation benchmarks and 6 model servers, with a leaderboard aggregating 657 published results across 17 benchmarks. Read the reproducibility audit results carefully: they found undocumented dependencies and hidden normalization statistics that silently distort benchmark numbers across multiple published VLA papers. Before trusting any benchmark claim in a VLA paper, check whether it was evaluated under vla-eval's controlled conditions.

**2025 — Foundation Models Go Physical**
- **π0.5** (Physical Intelligence, 2025) — Extends π0 with improved generalization. Pair with π0 rather than read in isolation.
- **Gemini Robotics** (Google DeepMind, 2025) — VLA built on Gemini. Represents the frontier of what large multimodal pretraining buys you in robotics.
- **SAIL** (2025) — [Paper](https://arxiv.org/pdf/2506.11948) — Reports 3.2x speedup for learned imitation learning. Worth watching for efficiency implications.
- ♥️ **AgiBot World / GO-1** (AGIBOT, 2025) — [GitHub](https://github.com/OpenDriveLab/AgiBot-World) — IROS 2025 Best Paper Award Finalist. Open-source dataset of 1M+ trajectories across 100 robots and 100+ scenarios with hierarchical annotation including error-recovery trajectories. GO-1 is the accompanying foundation model (ViLLA architecture). Positioned as a potential "ImageNet moment" for embodied AI. LeRobot-compatible.
- **RDT-1B** (2025) — A 1B-parameter diffusion-based VLA for bimanual manipulation. Pre-trained on 46 datasets with 1M+ trajectories. Strong zero-shot transfer and skill acquisition from 1–5 demonstrations. Worth knowing as a capable open alternative to π0 for dual-arm setups.

**2024 — Scaling and Dexterity**
- **DexGen / OpenAI Gym sim-first** (2024) — Demonstrated that sim-first training with aggressive domain randomization could transfer to real dexterous manipulation. The sim-to-real gap is not solved but this showed a working path.
- ♥️ **π0 / Pi-Zero** (Physical Intelligence, 2024) — [HuggingFace guide](https://huggingface.co/blog/pi0) | [Code](https://github.com/huggingface/lerobot/tree/main/lerobot/common/policies/pi0) — A generalist robot policy using flow matching. Uses SigLIP + Gemma (similar architecture pattern to GeoLM). Currently one of the most capable open-weight robot policies. If you only run one model, run this.

**2023 — Representations and Policies Mature**
- **RT-2** (Google, 2023) — A Vision-Language-Action model. Showed that co-training on web data and robot data improves generalization. Kicked off the VLA research wave.
- ♥️ **Diffusion Policy** (2023) — [Paper](https://arxiv.org/pdf/2510.12403) — Framing robot action generation as a denoising diffusion process. Key insight: represents *multimodal* action distributions, handling cases where multiple valid behaviors exist for the same state. Read the HuggingFace tutorial version for intuition before the full paper.

**2022 — Transformers Enter Robotics**
- ♥️ **RT-1** (Google, 2022) — First large-scale demonstration that transformer-based architectures trained on diverse robot data could generalize meaningfully. The "GPT moment" for robotics. Introduced the *Decision Transformer* framing to robot manipulation at scale. Read this before any newer VLA paper.
- **SayCan** (Google, 2022) — Grounding language model planning in robot affordances. The idea: LLMs plan *what* to do; a value function filters for *what's feasible*. Important conceptually even if the implementation is dated.

**Older**
- [End-to-End Semantic Grasping](https://arxiv.org/abs/1707.01932) — Eric Jang, 2017. One of the cleaner early examples of end-to-end learning for manipulation. Sets up the problem framing that later works inherit.


---

## Core Algorithms & Architectures

Mechanism-first explanations. The goal is that you understand *why* something works before you evaluate whether it's right for your task.

### Policy Representations

**Behavior Cloning (BC)**
Treats robot learning as supervised learning: given observations, predict expert actions. Fails due to *distribution shift* — once the robot deviates from expert trajectories, it encounters states it was never trained on and errors compound. The TRI study above quantifies this precisely.

**Action Chunking Transformer (ACT)**
♥️ Used in ALOHA and UMI setups. Predicts a *chunk* of future actions rather than one step at a time, reducing the compounding error problem. A practical improvement over vanilla BC for manipulation tasks. **Tradeoff to understand:** chunking sacrifices reactivity — a system using 20-step chunks at 20Hz effectively observes the world only once per second during execution. sudo R1 (2026) was built specifically on the premise that this is unacceptable for real-world picking reliability. Whether reactivity vs. smoothness matters depends entirely on your task.

**Diffusion Policy**
Models the action distribution as a denoising process. Handles multimodality (multiple valid behaviors for the same state) better than regression-based policies. Higher inference cost; meaningful quality improvement on complex tasks.

**Flow Matching**
♥️ A simulation-free approach for training continuous normalizing flows by regressing vector fields of fixed conditional probability paths. Faster training than diffusion, similar quality. Used in π0. [HuggingFace overview](https://huggingface.co/docs/lerobot/index)

**Energy-Based Models (EBM)**
Models a scalar energy over (state, action) pairs; the optimal action minimizes energy. Theoretically expressive but inference requires optimization at each step. Less common in production due to inference cost.

**VAE-based policies**
Variational Autoencoders used for latent action spaces. Compress high-dimensional action spaces; useful for learning compact behavior representations. Explained well in the [HF robot learning paper](https://arxiv.org/pdf/2510.12403).

### From Language to Action: VLAs

**Vision-Language-Action (VLA) Models**
Extend vision-language models with action prediction heads. The bet: web-scale pretraining gives useful representations that transfer to robot control. The risk: the action distribution looks nothing like web data, so the transfer may be more limited than hoped.

Key VLAs worth knowing: RT-2, OpenVLA, π0, Gemini Robotics, GeminiRobotics, [GalaxeaVLA](https://github.com/OpenGalaxea/GalaxeaVLA), [EdgeVLA (kscale)](https://kscale.store/) — edge-optimized.

### Efficiency Techniques

These matter a lot if you're building on consumer hardware or deploying at the edge.

- **LoRA (Low-Rank Adaptation)** — Reduces trainable parameters significantly; training speed improves while inference speed stays the same. The standard fine-tuning approach for large models.
- **PEFT (Parameter-Efficient Fine-Tuning)** — The umbrella technique; LoRA is the most common instance.
- **DPO (Direct Preference Optimization)** — Fine-tunes models on preference data without a separate reward model. Simpler than RLHF. [HuggingFace explainer](https://huggingface.co/blog/rlhf)
- **GRPO (DeepSeek)** — Removes the critic from RL training; faster and less memory-intensive than PPO-based methods. [Relevant context](https://huggingface.co/blog/LinkedIn/gpt-oss-agentic-rl)
- **MoE (Mixture of Experts)** — Routes inputs to a sparse subset of model parameters. Scales model capacity without proportionally scaling inference cost.
- **Knowledge Distillation** — Compress a large model's behavior into a smaller one. [Example](https://www.linkedin.com/feed/update/urn:li:activity:7389356410825916416)

### World Models

Learned simulators of environment dynamics. The core idea: instead of learning a policy directly, learn a model of how the world works and plan within it. High ceiling, still largely research-stage for robotics.

- **MuZero** — Learns a latent world model and plans within it. The intellectual ancestor of many current approaches.
- **RLVR (RL with Verifiable Rewards)** — [GitHub](https://github.com/thuml/RLVR-World) — Uses verifiable reward signals to train world models. Reduces reward hacking.
- **Genie / Model-Based Genie** — ⚠️ Generates interactive environments from images. More relevant to sim generation than direct robot control today.
- [Odyssey World Simulator](https://odyssey.ml/the-dawn-of-a-world-simulator) — Watch this space.

### Cross-Embodiment

The question: can a single policy work across different robot hardware?

- **CrossFormer / Polimorpher** — Architectures designed for cross-embodiment generalization.
- ♥️ **HPT (Hierarchical Policy Transfer)** — [Project page](https://liruiw.github.io/hpt/) — Structured approach to transferring policies across embodiments.
- **Isaac GR00T** (NVIDIA) — [GitHub](https://github.com/NVIDIA/Isaac-GR00T) — NVIDIA's cross-embodiment foundation model. Backed by significant sim infrastructure.
- [Skild AI](https://www.skild.ai/) | [Field AI](https://www.fieldai.com/) — Companies actively working on generalist cross-embodiment policies.

---

## Learning Resources

Start with the fundamentals. The temptation to jump to the frontier before the basics is the most common and most expensive mistake.

### Structured Courses

- ♥️ [HuggingFace Deep RL Course](https://huggingface.co/learn/deep-rl-course/en/unit0/introduction) — Best free RL course available. Do this before reading any robot RL paper.
- [HuggingFace Smol Course](https://huggingface.co/learn/smol-course/unit0/1) — VLMs, LoRA, PEFT, DPO. Essential for understanding fine-tuning approaches used in modern VLAs.
- ♥️ [LeRobot Documentation](https://huggingface.co/docs/lerobot/index) — Hands-on VLA implementation: ACT, π0, flow matching. The fastest path from theory to working code.
- [HF Robot Learning Tutorial](https://huggingface.co/spaces/lerobot/robot-learning-tutorial) — Interactive overview; good for orienting before diving deeper.
- [YouTube Playlist — Robot Learning](https://www.youtube.com/playlist?list=PLo2EIpI_JMQtIjHHOOmdSCpvdn55--7gS) — Lecture series covering the field.

### Key Papers & Surveys

- ♥️ [HuggingFace Robot Learning Paper](https://arxiv.org/pdf/2510.12403) — Covers VAE, ACT, flow matching, and diffusion in one place. Best single-paper foundation for the current toolkit.
- [ICLR 2026 VLA Survey](https://mbreuss.github.io/blog_post_iclr_26_vla.html) — Current state of VLA research; good orientation for where the frontier sits.
- [Survey on Foundation Models for Robotics](https://arxiv.org/html/2312.07843v1) — Broader survey; useful for situating VLAs in the larger landscape.
- [Springer Robot Learning Handbook Chapter](https://journals.sagepub.com/doi/10.1177/02783649251390579) — Academic treatment; slower read but higher information density.

### Conceptual Primers

- [Simon Kalouche — Evolution of Intelligence in Robots](https://medium.com/swlh/the-evolution-of-intelligence-in-robots-part-1-2ad38a92800) — Accessible framing of how the field got here.
- [Unlocking the Future of Robotic Intelligence](https://medium.com/@mjvogelsong/unlocking-the-future-of-robotic-intelligence-991e151bffe9) — Practitioner perspective from someone building in the space.

### Repositories Worth Bookmarking

- ♥️ [Argo Robot — Foundation Models Overview](https://github.com/Argo-Robot/foundation_models) — Curated repo of foundation model approaches for arms/manipulation.
- [Mosaico Labs](https://github.com/mosaico-labs/mosaico) — Data collection tooling.
- [RAI — Robot UI](https://github.com/RobotecAI/rai) — Interface tooling for robot applications.

---

## Where Research Happens — Conferences

Track these for early access to new work. Prioritize the ones that most consistently produce results that translate to real hardware.

**Most relevant to robot learning specifically:**
- **CoRL** (Conference on Robot Learning) — The most targeted venue. High signal-to-noise ratio for this specific area.
- **ICRA / IROS / IRAL** — Core robotics venues. More systems-oriented than ML-heavy.
- **CVPR Embodied AI Workshop** — [2026 edition](https://embodied-ai.org/cvpr2026/) — Where vision and robotics researchers actually talk to each other.
- **ICLR / NeurIPS / ICML** — Where the ML methods that robotics borrows from get published first.

**Industry events worth watching:**
- **Actuate** — Practitioner-focused; useful for understanding what's actually deployed vs. what's in papers.
- Embodied AI Working Group (various venues) — Community-driven; good for understanding open problems.

---

## Limitations & Anti-Hype Reading

⚠️ **Read this section before starting a project.** The most common failure mode in this space is adopting a technique that works in demos and fails in deployment because you didn't understand its actual operating assumptions.

**The deployment gap is real**
[The Physical AI Deployment Gap — a16z](https://www.a16z.news/p/the-physical-ai-deployment-gap) — Sober analysis of the distance between lab results and production robotics. Required reading before writing a business plan or research proposal.

**Benchmark numbers in VLA papers are less reliable than they appear**
The vla-eval reproducibility audit (March 2026) found that evaluating the same model across labs produces different numbers due to undocumented evaluation protocols, hidden normalization statistics, and ambiguous termination semantics. This isn't fraud — it's a systemic infrastructure problem. Until a paper explicitly runs under a controlled harness, treat leaderboard numbers as approximate. [Paper](https://arxiv.org/abs/2603.13966)

**Regulatory pressure is arriving**
The EU AI Act and updated Machinery Regulation will require systematic safety cases for commercial humanoid operators by Q3 2027. US OSHA guidance on autonomous robot co-workers expected H1 2027. If you're building toward deployment in industrial or commercial settings, this timeline affects your roadmap now, not in 2027.

**What's actually working at the frontier**
[Inside the Future of Robotics — Step's LinkedIn post](https://www.linkedin.com/posts/stepjam_last-month-i-joined-jarad-cannon-cto-of-activity-7417226524665364480-Br_-) — Practitioner account of what problems are actually hard vs. what the papers make look easy.

**On Reinforcement Learning specifically**
RL is frequently oversold for robotics. Before committing to an RL approach, understand: sim-to-real transfer fails silently, reward shaping is extremely difficult, and sample complexity in the real world is prohibitive for most teams. The techniques below are genuinely useful but require honest scoping:

- [Behavioral Cloning reliability — TRI](https://www.tri.global/research/how-generalizable-my-behavior-cloning-policy-statistical-approach-trustworthy-performance) — Statistical analysis of when BC policies actually generalize. More honest than most papers.
- [RLHF explainer](https://huggingface.co/blog/rlhf) — Understand what RLHF actually is before applying it to robotics.
- [LLM RL — PROPS](https://props-llm.github.io/) — Where LLM-based RL is genuinely adding value vs. hype.

**On reasoning in robot policies**
- [RUM — Robot Utility Models](http://robotutilitymodels.com/) — No fine-tuning approach; useful baseline for understanding what you get "for free" before training anything.
- [MolmoAct](https://dreamzero0.github.io) — Chain-of-thought reasoning applied to robot actions. Check the actual benchmark numbers carefully.

**On nondeterminism in LLM-based systems**
[Defeating Nondeterminism — Thinking Machines Lab](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) — Critical for anyone building reliable pipelines on top of LLM inference.

**Techniques that are commonly misapplied**
- *FiLM (Feature-wise Linear Modulation)* — Useful for conditioning but often bolted onto architectures where simpler approaches would work.
- *Transformers are GNNs* — [Paper](https://arxiv.org/abs/2506.22084) — Understanding this connection clarifies when attention mechanisms are and aren't the right choice.
- *Nested Learning* — [Google Blog](https://research.google/blog/introducing-nested-learning-a-new-ml-paradigm-for-continual-learning/) — New paradigm for continual learning; promising but very early.

---

## Exploratory Directions

🔬 These are worth monitoring but require more maturity before building on them seriously. Evaluate against primary sources at major conferences before drawing conclusions.

- **Kolmogorov-Arnold Networks (KAN)** — Alternative to MLPs with learnable activation functions. Early results are interesting; applicability to robot policies unclear.
- **Liquid Networks** — Time-continuous neural ODEs. Potentially useful for robotics' temporal dynamics; still niche.
- **Hierarchical Reasoning Models** — Separating fast reactive control from slow deliberate planning within a single architecture.
- **Sparse Attention mechanisms** — Efficiency gains for long-context robot trajectories.

---

## Application Domains

### Manipulation (Arms)

The most active research area. Key architectures: ACT, UMI, diffusion policy, flow matching, π0.

Resources: [Argo Foundation Models repo](https://github.com/Argo-Robot/foundation_models) | [ALOHA project](https://mobile-aloha.github.io/)

### Navigation

- **NavFormer** — Transformer-based navigation policy. Watch for sim-to-real transfer results specifically.

### Self-Driving

More mature than general robotics; useful as a reference for what scaled deployment actually looks like.

- **SimLingo** — Code and model available. Good benchmark baseline.
- **Foundation Models for Autonomous Driving (Gatik)** — [Slides](https://petiushko.info/files/20240924_ITSC2024FMAD_MiddleMile_FM.pdf) — Middle-mile autonomous driving using foundation models; more practical than most academic work.
- ⚠️ **OpenDriveVLA** — Inference code available; model weights not released at time of writing.
- **DriveAction benchmark** — For evaluating action-based driving policies.

### Industrial / Heavy Machinery

- [Excavator Automation](https://arxiv.org/abs/2509.12367) — 🔬 Applying learned policies to large-scale construction equipment. Niche but important for understanding how far the methods generalize beyond tabletop manipulation.

### Data Collection Infrastructure

Good data is the constraint that limits most teams before algorithms do.

- [EgoX](https://www.instagram.com/p/DSkPewZDdb6/) — Third-person to first-person view transfer; particularly useful for humanoid data collection pipelines.
- [Mosaico](https://github.com/mosaico-labs/mosaico) — Data pipeline tooling.

### Edge / On-Device Inference

- **ARM SME2 (Scalable Matrix Extension)** — [Docs](https://www.arm.com/technologies/sme2) — Hardware acceleration for on-device ML inference. Critical for embedded robotics.
- **EdgeAI / EdgeVLA** — [Repo](https://github.com/kscalelabs/evla) Quantized VLAs that run on edge hardware. From Kscale.

---

## Contributing

If a resource has changed, a link is dead, or you think something important is missing:

1. Open an issue with the section name and what should change
2. For new entries, include: what it is, why it belongs here, and what a reader learns from it
3. Mark anything time-sensitive with a note on when you last verified it

The goal is a resource that builds judgment, not just knowledge. Additions that add a link without adding clarity will not be merged.

---
