# Hindsight-Verified LM (HVL)

**A self-verifying LLM generation framework that closes the loop between generation and verification.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

## Overview

Large Language Models hallucinate partly because **generation and verification are decoupled**. HVL tightens that loop:

```
Query → Milestone Decomposition → Checkpoint-Embedded Generation
                                              ↓
                               Checkpoint Verification
                                              ↓
                    [pass] ────────→ Final Output + Confidence Score
                    [fail]
                      ↓
              Hindsight Learning → Hint Bank → Regenerate
                      ↓
            Memory Grounding (Process-Control Boundaries)
```

HVL wraps any LLM API and produces responses with embedded, verifiable checkpoints. Each checkpoint is evaluated independently, failed checkpoints become training signal, and the final output carries a confidence score based on checkpoint pass rate.

## Key Features

- **Milestone Decomposition** — Automatically break any query into 3–7 verifiable checkpoints with natural-language verification conditions
- **Checkpoint-Embedded Generation** — Generate responses with explicit `[[CHECKPOINT:id]]` markers at key verification points
- **LLM-Powered Verification** — Extract and evaluate each checkpoint using an LLM (optionally a cheaper model)
- **Hindsight Learning** — Failed checkpoints become training signal via a hint bank with embedding-based retrieval
- **Memory Grounding** — Process-control boundaries ensure generation stays within reliable, grounded facts
- **Confidence Scoring** — Final output includes a checkpoint pass rate as a calibrated confidence metric

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                           HVL Pipeline                            │
│                                                                   │
│  ┌─────────────┐    ┌─────────────────┐    ┌──────────────────┐  │
│  │   Query +   │───▶│  Milestone      │───▶│  Checkpoint-     │  │
│  │   Context   │    │  Decomposer     │    │  Embedded        │  │
│  └─────────────┘    │  (Step 2)        │    │  Generator       │  │
│                     └─────────────────┘    │  (Step 3)        │  │
│                                              └────────┬────────┘  │
│                                                       │           │
│                                                       ▼           │
│                     ┌─────────────────────────────────────────┐  │
│                     │           Checkpoint Verifier              │  │
│                     │              (Step 4)                     │  │
│                     └────────────────────┬───────────────────────┘  │
│                                          │                        │
│                          ┌───────────────┴───────────────┐       │
│                          │                               │       │
│                          ▼                               ▼       │
│                  ┌──────────────┐              ┌──────────────┐   │
│                  │  Hindsight   │              │    Memory    │   │
│                  │  Learning    │              │   Grounding │   │
│                  │  (Step 5)    │              │   (Step 6)   │   │
│                  └──────┬───────┘              └──────┬───────┘   │
│                         │                               │        │
│                         └───────────────┬───────────────┘        │
│                                         │                        │
│                                         ▼                        │
│                              ┌──────────────────┐                │
│                              │  Final Output +  │                │
│                              │  Confidence Score │                │
│                              └──────────────────┘                │
└──────────────────────────────────────────────────────────────────┘
```

## Papers This Project Combines

HVL synthesizes ideas from several recent research works:

| Paper | Contribution | Role in HVL |
|-------|-------------|-------------|
| **HeRL** — Hindsight Experience Guided Reinforcement Learning for LLMs | Failed generations → training signal for future attempts | Hindsight feedback loop (Step 5) |
| **Stepwise** — Neuro-Symbolic Proof Search for Automated Systems Verification | Stepwise verification with symbolic grounding | Checkpoint verification (Step 4) |
| **MiRA** — Milestone-scheduling RL for Web Navigation | Decompose tasks into verifiable milestones | Milestone decomposition (Step 2) |
| **Box Maze** — Process-Control for Reliable LLM Reasoning (arXiv:2603.19182) | Process-control boundaries for reasoning guardrails | Memory grounding (Step 6) |
| **OS-Themis** — Multi-Agent Critic with Verifiable Milestones (arXiv:2603.19191) | Multi-agent critic with milestone tracking | Checkpoint-embedded generation (Step 3) |

## Installation

```bash
# Clone the repository
git clone https://github.com/clawson1717/hindsight-verified-lm.git
cd hindsight-verified-lm

# Install in development mode
pip install -e .

# Or install dependencies only
pip install -r requirements.txt
```

## Requirements

- Python 3.10+
- An LLM API key (OpenRouter, OpenAI, or compatible) set as `OPENROUTER_API_KEY` (or `OPENAI_API_KEY`)

## Quick Start

```bash
# Set your API key
export OPENROUTER_API_KEY=your_key_here

# Decompose a query into milestones
python -m hvl decompose "What is the capital of France and what is its population?"

# Run the full pipeline (decompose + generate + verify)
python -m hvl generate "What is the capital of France?" --model openrouter/anthropic/claude-3-haiku

# Run with auto-regeneration on failure
python -m hvl generate "Explain quantum entanglement" --auto-regen --max-attempts 3
```

## CLI Reference

```bash
# Milestone decomposition
python -m hvl decompose "What is the capital of France?"

# Generate with verification
python -m hvl generate "What is the capital of France?" \
    --context "France is a country in Western Europe." \
    --model openrouter/anthropic/claude-3-haiku

# Verify a response against milestones
python -m hvl verify "The capital of France is Paris." \
    --milestones '[{"id": "c1", "text": "Identify capital", "verification_condition": "Response must state Paris as capital of France"}]'

# Run benchmark suite
python -m hvl benchmark --suite factual
```

## Python Library Usage

```python
from hvl import HVLPipeline

pipeline = HVLPipeline(
    model="openrouter/anthropic/claude-3-haiku",
    verifier_model="openrouter/anthropic/claude-3-haiku",  # can be cheaper
)

result = pipeline.generate(
    query="What is the capital of France?",
    context="France is a country in Western Europe.",
)

print(result.response)
print(f"Confidence: {result.confidence}")  # e.g., 0.83
print(f"Passed checkpoints: {result.passed_checkpoints}")
print(f"Failed checkpoints: {result.failed_checkpoints}")
```

## Roadmap

| Step | Component | Status |
|------|-----------|--------|
| 1 | Project scaffolding (repo, package structure, CLI entry, tests) | ✅ Complete |
| 2 | Milestone decomposition engine | 🔲 Planned |
| 3 | Checkpoint-embedded generator | 🔲 Planned |
| 4 | Checkpoint verifier | 🔲 Planned |
| 5 | Hindsight feedback loop + Hint Bank | 🔲 Planned |
| 6 | Process-control memory grounding | 🔲 Planned |
| 7 | CLI pipeline + confidence scoring | 🔲 Planned |
| 8 | Evaluation benchmark + BENCHMARKS.md | 🔲 Planned |

## Project Structure

```
hvl-project/
├── README.md
├── LICENSE
├── pyproject.toml
├── requirements.txt
├── src/
│   └── hvl/
│       ├── __init__.py
│       ├── cli.py              # CLI entry point
│       ├── milestone_decomposer.py  # Step 2
│       ├── generator.py         # Step 3
│       ├── verifier.py          # Step 4
│       ├── hindsight.py         # Step 5
│       ├── grounding.py         # Step 6
│       ├── pipeline.py          # Step 7
│       └── benchmark.py         # Step 8
└── tests/
    ├── test_milestone_decomposer.py
    ├── test_generator.py
    ├── test_verifier.py
    ├── test_hindsight.py
    ├── test_grounding.py
    ├── test_cli_pipeline.py
    └── test_benchmark.py
```

## Motivation

Current LLMs are trained to be helpful, but not to verify themselves. Hallucination is partly a symptom of this decoupling — the model generates, but no internal mechanism checks whether the output is correct. HVL introduces that mechanism: a tight verification loop with learning, so that each failure makes future generations more reliable.

This is especially important for:
- **High-stakes applications** (medical, legal, financial)
- **Long-form generation** where errors compound
- **Research** into self-correcting and self-improving language models

## License

MIT License — see [LICENSE](LICENSE) for details.
