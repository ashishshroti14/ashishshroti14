# Ashish Kumar Shroti

**Mechanistic Systems & Model Auditing** · Independent AI Researcher · Senior Software Engineer (AI)

I reverse-engineer localized circuits inside open-weight frontier models — sparse MoE routing, masked diffusion LLMs, multi-turn RLVR reasoning, looped visual attention, hybrid linear-attention quantization, joint audio-video diffusion, and static weight spectra — to build zero-training inference optimizations and safety auditing tools.

**[Research Portfolio](https://ashishshroti14.github.io)** · **[Benchmarks Matrix](https://ashishshroti14.github.io/benchmarks/)** · **[2027 Agenda](https://ashishshroti14.github.io/agenda/)** · **[Hugging Face](https://huggingface.co/ashishshroti14)** · **[X (@xshroti)](https://x.com/xshroti)** · **[LinkedIn](https://www.linkedin.com/in/ashish-kumar-shroti/)**

---

### Selected Open-Source Research Notes (8 Studies · Apache-2.0)

| Study | Target Models | Core Finding & Artifact | Links |
| :--- | :--- | :--- | :--- |
| **[Weight Forensics v1.0](https://ashishshroti14.github.io/notes/weight-forensics/)** | 113 Public HF LLMs (15 families) | `pip install weight-forensics` — zero-forward-pass `down_proj + o_proj` scan (`0/56` benign FPs) + bare-vs-safety-steered residual/EM probe (**0.952 15-family LOAO AUROC**, **9.5× FPR drop** `33.9% → 3.6%`, `3/3` untriggered sleepers, `12/13` EM). | [Repo](https://github.com/ashishshroti14/weight-forensics) · [Live Space](https://huggingface.co/spaces/ashishshroti14/weight-forensics-scanner) · [Dataset](https://huggingface.co/datasets/ashishshroti14/weight-forensics-benchmark) |
| **[Epistemic Router Paradox](https://ashishshroti14.github.io/notes/moe-router-confabulation/)** | Granite-3.1-3B, Phi-tiny-MoE, OLMoE-1B-7B | Resolves the COLM vs. ACL MoE entropy split, proves router-only actuation has `9×–14×` collateral noise (`SNR <= 0.10`), and delivers zero-FLOP **OOF-RGRC** (`89%–100%` confab flip, `94%–100%` TrueFact retention, `0.954–0.985` LOCO AUROC). | [Repo](https://github.com/ashishshroti14/moe-router-confabulation) · [Note](https://ashishshroti14.github.io/notes/moe-router-confabulation/) · [Dataset](https://huggingface.co/datasets/ashishshroti14/moe-epistemic-bench) |
| **[Reasoning Amnesia](https://ashishshroti14.github.io/notes/reasoning-amnesia/)** | Qwen3-4B, Phi-4-mini-reasoning, DeepSeek-R1-Distill | 4,100+ lossless FP16 multi-turn runs uncovering three laws of `<think>` persistence: `-38%` to `-61%` KEEP compute cut, `3×–9×` compressed-tag sycophancy backfire, and `70.8%` OOD `</think>` parser collapse. | [Repo](https://github.com/ashishshroti14/reasoning-amnesia) · [Note](https://ashishshroti14.github.io/notes/reasoning-amnesia/) · [Dataset](https://huggingface.co/datasets/ashishshroti14/reasoning-amnesia-bench) |
| **[Symmetry Poisoning](https://ashishshroti14.github.io/notes/symmetry-poisoning/)** | Dream-7B, LLaDA-8B/1.5/MoE, Fast-dLLM v2 vs. Qwen2.5 AR | Exposes a `3.1×–7.9×` Recognition–Generation Paradox in masked diffusion LLMs, isolates Step-0 overwrite + trailing-`[MASK]` lookahead, and fixes it via 1-pass **SVDD** (`-74%` to `-100%` poisoning, `0.90–1.00` AUROC, `<6%` overhead). | [Repo](https://github.com/ashishshroti14/symmetry-poisoning) · [Note](https://ashishshroti14.github.io/notes/symmetry-poisoning/) · [Dataset](https://huggingface.co/datasets/ashishshroti14/symmetry-poisoning-bench) |
| **[Cross-Model Latent Bridges](https://ashishshroti14.github.io/notes/gemma4-latent-bridges/)** | Gemma-4-26B/E4B/E2B, Qwen3.5-9B | 1.3s closed-form Ridge alignment + bit-exact PLE injection into 100% frozen receivers (`0.0%` sham controls) paired with a Layer-0 vocabulary wiretap audit (`98.3%` token auditability; hard stealth floor). | [Repo](https://github.com/ashishshroti14/gemma4-latent-telepathy) · [Note](https://ashishshroti14.github.io/notes/gemma4-latent-bridges/) · [HF Bridges](https://huggingface.co/ashishshroti14/gemma4-telepathy-bridges) |
| **[The Foley Illusion](https://ashishshroti14.github.io/notes/foley-illusion/)** | Lightricks/LTX-2.5 (650+ clips) | Proves `9×` directional causal asymmetry (`V→A` foley at `L06–L11` vs. `A→V` vocalizers at `L24–L29` & inanimate physics refusal) + 3-step lock-in horizon (`early_decouple.py`, `-62.5%` cross-attention FLOPs). | [Repo](https://github.com/ashishshroti14/foley-illusion) · [Live Space](https://huggingface.co/spaces/ashishshroti14/foley-illusion-explorer) · [Audio Demo](https://ashishshroti14.github.io/notes/foley-illusion/) |
| **[Weight Surgeon](https://ashishshroti14.github.io/notes/weight-surgeon/)** | Qwen3.5 (`0.8B`–`9B`) | Zero-gradient `0.0056%–0.0154%` `mlp.down_proj` surgery cures quantization-induced `<think>` loop collapse across 32 vLLM cells (`9B` W4A16-RTN GSM8K `47.0% → 84.7%`) + **Hybrid DeltaNet L26 Trap**. | [Repo](https://github.com/ashishshroti14/weight-surgeon) · [HF Checkpoints](https://huggingface.co/ashishshroti14/Qwen3.5-9B-WSP) |
| **[Latent Saccades](https://ashishshroti14.github.io/notes/latent-saccades/)** | Inkling-2-Mini, TML-d24-varloop | Isolates prompt-ordered visual scanpaths to 2 global layers (`L11`, `L17`; 90-pt causal cliff) → zero-training `static_retina.py` cuts **39.2%–65.4% physical H100 KV RAM** (`-83%` to `-100%` extra-pass visual KV). | [Repo](https://github.com/ashishshroti14/latent-saccades) · [Note](https://ashishshroti14.github.io/notes/latent-saccades/) |

---

### Systems & Edge Inference Builds

- **[PixelVoice (`pixel7-voice`)](https://github.com/ashishshroti14/pixel7-voice)** — Bare-metal **C++20 + ARMv8.2-A NEON (`+dotprod+fp16`)** 100% offline Android voice dictation engine and UPI/banking-safe minimal Voice IME built with **zero third-party ML frameworks**. Hits **`397.1 GOPS`** (`Q4_0_K4X4` SDOT micro-kernel) on Google Tensor G2 (`1.41 MB` stripped library, `377 MB` peak RSS vs. `1,136 MB` ONNX Runtime, `6×` faster chunk p95 across 4 ASR architectures).

---

### Background
- **Senior Software Engineer (AI)** — Dexian Technology Innovation Center (TIC)
- **M.Tech Cyber-Physical Systems & B.Tech Mechanical Engineering** — IIT Madras
- **Research Intern (PINNs)** — ABB Corporate Research · **Data Science & Forensics Cybersecurity** — IST Lisbon

<sub>*All research notes, code, and checkpoints above represent independent research conducted strictly on personal time and personal compute. Views and artifacts are my own and do not represent any current or former employer. Code is released under Apache-2.0 unless noted otherwise.*</sub>
