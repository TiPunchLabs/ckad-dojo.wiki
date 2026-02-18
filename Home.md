# ckad-dojo — CKAD Exam Simulator

[![Version 1.8.0](https://img.shields.io/badge/version-1.8.0-blue)](https://github.com/TiPunchLabs/ckad-dojo)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey)](https://github.com/TiPunchLabs/ckad-dojo/blob/main/LICENSE)
[![Questions: 178](https://img.shields.io/badge/questions-178-blue)](https://github.com/TiPunchLabs/ckad-dojo)
[![Exams: 9](https://img.shields.io/badge/exams-9-blue)](https://github.com/TiPunchLabs/ckad-dojo)

**ckad-dojo** is a local CKAD (Certified Kubernetes Application Developer) exam simulator that lets you practice under realistic exam conditions.

## Key Features

- **9 themed dojos** with 178 questions across all CKAD domains
- **Modern web interface** with 120-minute countdown timer, dark/light theme
- **Embedded terminal** (ttyd) in split-panel layout, similar to the real exam
- **Automated scoring** with 400+ validation criteria and detailed feedback
- **Unified CLI** — single `uv run ckad-dojo` command for all operations
- **Idempotent scripts** — safe to re-run at any time

## Quick Start

```bash
# 1. Install uv (Python package manager)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 2. Clone and launch
git clone https://github.com/TiPunchLabs/ckad-dojo.git
cd ckad-dojo
uv run ckad-dojo
```

The web interface opens at `http://localhost:9090`.

## Wiki Contents

| Page | Description |
|------|-------------|
| [Installation](Installation) | Prerequisites, installation options, and verification |
| [Architecture](Architecture) | Technical architecture, components, and data flow |
| [Simulations](Simulations) | Overview of all 9 dojos with topics and progression |
| [Scoring](Scoring) | How auto-scoring works, criteria, and results |
| [Contributing](Contributing) | How to contribute questions, scoring functions, and code |
| [FAQ](FAQ) | Common issues and troubleshooting |

## Links

- **Repository**: [github.com/TiPunchLabs/ckad-dojo](https://github.com/TiPunchLabs/ckad-dojo)
- **Issues**: [Report a bug or suggest a feature](https://github.com/TiPunchLabs/ckad-dojo/issues)
- **License**: [CC BY-NC-SA 4.0](https://github.com/TiPunchLabs/ckad-dojo/blob/main/LICENSE)
