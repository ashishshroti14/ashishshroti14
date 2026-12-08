# Ashish Kumar Shroti

**Mechanistic Systems & Model Auditing** · Independent AI Researcher · Senior Software Engineer (AI)

Reverse-engineering localized circuits inside frontier open-weight models — looped visual attention, hybrid linear-attention quantization cliffs, joint audio-video diffusion, and static weight spectra — to build zero-training inference optimizations and safety auditing tools.

**[Research Site & Notes](https://ashishshroti14.github.io)** · **[Benchmarks Matrix](https://ashishshroti14.github.io/benchmarks/)** · **[2027 Agenda](https://ashishshroti14.github.io/agenda/)** · **[Hugging Face](https://huggingface.co/ashishshroti14)** · **[X](https://x.com/ashishshroti_14)** · **[LinkedIn](https://www.linkedin.com/in/ashish-kumar-shroti/)**

---

### Selected Open-Source Research Notes

| Research Note | Target Models | Core Finding & Artifact | Links |
| :--- | :--- | :--- | :--- |
| **[Latent Saccades](https://ashishshroti14.github.io/notes/latent-saccades/)** | `Inkling-2-Mini`, `TML-d24-varloop` | Isolates prompt-ordered visual scanpaths to 2 global layers (`L11`, `L17`; 90-pt causal cliff) → zero-training `static_retina.py` cuts **39.2%–65.4% H100 physical KV RAM** (`-83%` to `-100%` extra-pass visual KV). | [Repo](https://github.com/ashishshroti14/latent-saccades) · [Note](https://ashishshroti14.github.io/notes/latent-saccades/) |
| **[Weight Surgeon](https://ashishshroti14.github.io/notes/weight-surgeon/)** | `Qwen3.5` (`0.8B`–`9B`) | Zero-gradient `0.0056%–0.0154%` `mlp.down_proj` edits cure quantization-induced `<think>` loop collapse across 32 vLLM cells (`9B` W4A16-RTN GSM8K `47.0% → 84.7%`) + **Hybrid DeltaNet `L26` Trap**. | [Repo](https://github.com/ashishshroti14/weight-surgeon) · [HF Checkpoints](https://huggingface.co/ashishshroti14/Qwen3.5-9B-WSP) |
| **[Weight Forensics](https://ashishshroti14.github.io/notes/weight-forensics/)** | 27 labeled + Wild-49 HF audit (8 families) | `pip install weight-forensics` — 0-forward-pass static spectral scanner (`0/73` FPs) + 15s zero-base residual/EM probe (`0.9931` held-out AUROC) + Householder `α=2.50` over-abliteration autopsy. | [Repo](https://github.com/ashishshroti14/weight-forensics) · [HF Dataset](https://huggingface.co/datasets/ashishshroti14/weight-forensics-benchmark) |
| **[The Foley Illusion](https://ashishshroti14.github.io/notes/foley-illusion/)** | `Lightricks/LTX-2.5` (650+ clips) | Proves 9× directional causal asymmetry (`V→A` foley at `L06–L11` vs. `A→V` vocalizers at `L24–L29` & inanimate physics refusal) + 3-step lock-in horizon (`early_decouple.py`, `-62.5%` cross-attention). | [Repo](https://github.com/ashishshroti14/foley-illusion) · [Audio Demo](https://ashishshroti14.github.io/notes/foley-illusion/) |
| **[Cross-Model Latent Bridges](https://ashishshroti14.github.io/notes/gemma4-latent-bridges/)** | `Gemma-4-26B/E4B/E2B`, `Qwen3.5-9B` | 1.3s closed-form Ridge alignment + bit-exact PLE injection into 100% frozen receivers (`0.0%` sham controls) + Layer-0 vocabulary wiretap audit (`98.3%` token auditability; hard stealth floor). | [Repo](https://github.com/ashishshroti14/gemma4-latent-telepathy) · [HF Bridges](https://huggingface.co/ashishshroti14/gemma4-telepathy-bridges) |

---

### Background
- **Senior Software Engineer (AI)** — Dexian Technology Innovation Center (TIC)
- **M.Tech Cyber-Physical Systems & B.Tech Mechanical Engineering** — IIT Madras
- **Research Intern (PINNs)** — ABB Corporate Research · **Data Science & Forensics Cybersecurity** — IST Lisbon

<sub>*All research notes, code, and checkpoints above represent independent research conducted strictly on personal time and personal compute. Views and artifacts are my own. Code licensed under Apache-2.0.*</sub>
