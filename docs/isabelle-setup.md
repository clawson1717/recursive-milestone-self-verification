# Docs

## Isabelle Setup

RMSV uses [Isabelle2024](https://isabelle.in.tum.de/) for formal proof verification.

### Installation

```bash
# Download Isabelle2024
wget https://isabelle.in.tum.de/website-Isabelle2024/dist/Isabelle2024_linux.tar.gz
tar -xzf Isabelle2024_linux.tar.gz
export ISABELLE_HOME=$(pwd)/Isabelle2024
export PATH=$ISABELLE_HOME/bin:$PATH
```

### Smoke Test

```bash
isabelle jedit -l HOL &
```

### PySMT Fallback

If Isabelle is not available, RMSV falls back to [PySMT](https://pysmt.readthedocs.io/) for lightweight SMT-based verification of propositional milestones.
