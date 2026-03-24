# Project Plan: Recursive Milestone Self-Verification (RMSV)

**Roll:** 92 (arxiv-project-ideator) — 2026-03-24  
**Status:** Step 1 scaffolding → IN PROGRESS  
**GitHub:** https://github.com/clawson1717/recursive-milestone-self-verification

---

## Problem Statement

Self-training LLMs degrade without external validation — errors accumulate across iterations. Existing milestone-based agents (MiRA) decompose tasks but lack formal verification; hindsight experience (HeRL) learns from failures but cannot catch subtle logical errors. No existing framework combines milestone-level RL decomposition with formal neuro-symbolic verification and recursive self-alignment to prevent error drift.

**RMSV solves:** How to make LLM agents that decompose complex tasks into milestones, verify each step formally, and recursively self-correct using formal proof failure as a learning signal — without error accumulation across iterations.

---

## Techniques Combined

1. **MiRA** (arXiv, 2026-03-23 digest) — Milestone-based RL with dense reward signals; Gemma3-12B: 6.4%→43.0% on WebArena-Lite
2. **Stepwise** (arXiv, 2026-03-23 digest) — Neuro-symbolic LLM proof generation + Isabelle/ITP; proves 77.6% of seL4 theorems
3. **Symbolic Recursive Self-Alignment** (arXiv, 2026) — Iterative self-training stabilized via symbolic verified reasoning

## Novelty

No existing framework combines: (a) milestone-level RL task decomposition, (b) formal neuro-symbolic verification at each milestone, and (c) recursive hindsight relabeling from formal proof failures. RMSV's insight: formal verification at milestones enables high-quality hindsight signals that pure RL or pure self-training cannot provide.

---

## 10-Step Implementation Roadmap

- [ ] **Step 1:** Project scaffolding (dirs, requirements.txt, pyproject.toml, CI setup)
- [ ] **Step 2:** Milestone Decomposer — task → ordered milestone sequence
- [ ] **Step 3:** Isabelle/ITP Integration — Python wrapper for Isabelle proof sessions
- [ ] **Step 4:** Neuro-Symbolic Verifier — LLM proof step generation + Isabelle validation per milestone
- [ ] **Step 5:** Milestone Tracker — stateful execution engine tracking per-milestone status
- [ ] **Step 6:** Hindsight Relabeler — on verification failure, generate counterfactual milestone completions (HeRL-style)
- [ ] **Step 7:** Recursive Self-Alignment Loop — iterate: verify → fail → relabel → fine-tune → repeat
- [ ] **Step 8:** Self-Training Curator — maintain verified/non-verified corpora; select confident examples for training
- [ ] **Step 9:** Integration Tests + Benchmark harness (PISA / mini-webarena-lite)
- [ ] **Step 10:** Documentation + Final PR (README, usage examples, architecture diagram)

---

## Dependencies

- `isabelle2024` (system dependency, external)
- `python >= 3.10`
- `pysmt` (SMT-based lightweight formal verification fallback)
- `transformers`, `torch`
- `pydantic`, `structlog`
- `pytest`, `pytest-asyncio`

---

## Out-of-Scope

- Full Isabelle installation in CI (mocked/smoke-tested only)
- Real-time web navigation (WebArena)
- Production deployment
