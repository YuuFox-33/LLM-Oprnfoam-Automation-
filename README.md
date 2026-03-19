# LLM-OpenFOAM-Automation

An AI-powered automation framework that uses Large Language Models (LLMs) to assist with OpenFOAM CFD simulation workflows.

## Overview

This project integrates LLMs with OpenFOAM to automate and simplify computational fluid dynamics (CFD) tasks, from case setup to post-processing and result interpretation.

## Recommended Repository Structure

```
LLM-OpenFOAM-Automation/
├── README.md
├── requirements.txt            # Python dependencies (openai/anthropic, etc.)
├── config/
│   └── llm_config.yaml         # LLM provider settings (model, API keys, prompts)
├── src/
│   ├── llm/
│   │   ├── client.py           # LLM API wrapper (OpenAI, Anthropic, etc.)
│   │   ├── prompts.py          # System and task-specific prompt templates
│   │   └── parser.py           # Parse and validate LLM-generated OpenFOAM configs
│   ├── openfoam/
│   │   ├── case_setup.py       # Automate blockMeshDict, boundary conditions, etc.
│   │   ├── runner.py           # Run OpenFOAM solvers (simpleFoam, pimpleFoam, etc.)
│   │   ├── post_process.py     # Extract residuals, forces, and field data
│   │   └── validator.py        # Validate case files before running
│   └── pipeline.py             # End-to-end automation pipeline
├── cases/
│   ├── templates/              # Base OpenFOAM case templates
│   │   ├── incompressible/
│   │   └── compressible/
│   └── examples/               # Example auto-generated cases
├── notebooks/
│   └── demo.ipynb              # Interactive demo of LLM-driven case setup
├── tests/
│   ├── test_llm.py
│   ├── test_case_setup.py
│   └── test_pipeline.py
└── docs/
    ├── architecture.md         # System design and LLM integration approach
    ├── usage.md                # How to run the pipeline
    └── prompts.md              # Prompt engineering guide for OpenFOAM tasks
```

## Key Features to Implement

- **Natural language case setup** — describe a simulation in plain English; LLM generates the OpenFOAM dictionary files
- **Automated mesh generation** — LLM suggests blockMeshDict or snappyHexMesh parameters based on geometry description
- **Boundary condition assistant** — guided setup of inlet/outlet/wall conditions
- **Solver selection** — LLM recommends appropriate solver (e.g. simpleFoam, rhoPimpleFoam) based on problem description
- **Result interpretation** — LLM explains residual plots, convergence issues, and post-processing output
- **Error diagnosis** — parse OpenFOAM log files and use LLM to suggest fixes for common errors

## Getting Started

```bash
pip install -r requirements.txt
cp config/llm_config.yaml.example config/llm_config.yaml
# Add your LLM API key to llm_config.yaml
python src/pipeline.py --description "2D laminar flow over a flat plate at Re=100"
```

## Requirements

- OpenFOAM v9+ (or ESI OpenCFD v2306+)
- Python 3.10+
- Access to an LLM API (Anthropic Claude, OpenAI GPT-4, or local model via Ollama)

## License

MIT
