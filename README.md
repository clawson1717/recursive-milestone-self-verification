# Recursive Milestone Self-Verification (RMSV)

> Combine milestone-level RL decomposition with neuro-symbolic formal verification for self-correcting LLM agents.

## The Problem

Self-training LLMs degrade without external validation — errors accumulate across iterations. Existing milestone-based agents (MiRA) decompose tasks but lack formal verification. Hindsight experience (HeRL) learns from failures but cannot catch subtle logical errors.

**RMSV's insight:** Formal verification at milestones provides high-quality hindsight signals that pure RL or pure self-training cannot.

## Architecture

```
Task Input
    │
    ▼
┌─────────────────────┐
│ Milestone Decomposer│ ──► Ordered milestone sequence
└─────────────────────┘
    │
    ▼
┌─────────────────────┐
│ Milestone Tracker   │ ←→ Isabelle / PySMT Verifier
└─────────────────────┘
    │ ✓ verified
    │ ✗ failed → Hindsight Relabeler
    ▼
┌─────────────────────┐
│ Recursive Loop      │ ──► Self-Training Curator
└─────────────────────┘
```

## Techniques

| Technique | Source | Role |
|-----------|--------|------|
| Milestone decomposition | MiRA | Task decomposition + dense rewards |
| Neuro-symbolic verification | Stepwise | LLM proof + Isabelle/ITP |
| Hindsight relabeling | HeRL | Learn from failed milestones |
| Recursive self-alignment | Symbolic Recursive Self-Alignment | Stabilize iterative self-training |

## Installation

```bash
git clone https://github.com/clawson1717/recursive-milestone-self-verification
cd recursive-milestone-self-verification
pip install -e .
```

**System dependency:** Isabelle2024 (for formal verification; see `docs/isabelle-setup.md`)

## Usage

```python
from rmsv import MilestoneTracker, IsabelleVerifier, RecursiveSelfAlignmentLoop

tracker = MilestoneTracker()
verifier = IsabelleVerifier(isabelle_root="/path/to/Isabelle2024")
loop = RecursiveSelfAlignmentLoop(tracker, verifier)

result = loop.run(task="prove theorem X using induction")
print(result.accepted, result.iterations)
```

## Roadmap

- [ ] **Step 1:** Project scaffolding (here) ✅
- [ ] **Step 2:** Milestone Decomposer
- [ ] **Step 3:** Isabelle/ITP Integration
- [ ] **Step 4:** Neuro-Symbolic Verifier
- [ ] **Step 5:** Milestone Tracker
- [ ] **Step 6:** Hindsight Relabeler
- [ ] **Step 7:** Recursive Self-Alignment Loop
- [ ] **Step 8:** Self-Training Curator
- [ ] **Step 9:** Integration Tests + Benchmark harness
- [ ] **Step 10:** Documentation + Final PR

## References

- MiRA: Milestoning your RL Enhanced Agent — arXiv, 2026-03-23
- Stepwise: Neuro-Symbolic Proof Search — arXiv, 2026-03-23
- HeRL: Hindsight Experience Guided Reinforcement Learning for LLMs — arXiv, 2026-03-23
- Symbolic Recursive Self-Alignment — arXiv, 2026

## License

MIT
