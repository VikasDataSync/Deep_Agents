# Deep Agents

Deep Agents is a Python project focused on building and experimenting with autonomous AI agent behavior, including planning, multi-step execution, tool use, and memory-aware reasoning.

The repository currently includes a starter code entry point and a notebook workflow for hands-on experimentation.

## What This Project Covers

- Structured reasoning across multiple steps
- Tool-augmented execution
- Memory-aware task handling
- Notebook-based experimentation for rapid iteration

## Repository Layout

- `main.py` - minimal Python entry point
- `deep_agent/1_basic_DA.ipynb` - notebook for basic Deep Agent experimentation
- `pyproject.toml` - project metadata and dependency management
- `requirements.txt` - requirements list for compatibility workflows

## Shallow Agents vs Deep Agents

| Dimension | Shallow Agents | Deep Agents |
|---|---|---|
| Planning depth | Minimal or single-step planning | Multi-step planning with explicit decomposition |
| Reasoning horizon | Short context, immediate action | Longer horizon, iterative reasoning |
| Tool usage | Lightweight, usually single tool call | Orchestrated multi-tool flows |
| Memory behavior | Limited state retention | Uses memory/state across steps |
| Error recovery | Basic retries or fallback | Reflection, re-planning, and correction loops |
| Latency and cost | Lower latency, lower cost | Higher latency and cost for better task completion |
| Best for | Quick responses and narrow tasks | Complex, ambiguous, or high-stakes workflows |

## When to Use Which Agent

Use a Shallow Agent when:

- The task is simple, direct, and low risk
- You need fast turnaround and low compute cost
- A single action or short chain is enough

Use a Deep Agent when:

- The task spans multiple dependent steps
- Tool orchestration and memory matter for quality
- The request is ambiguous and requires exploration
- Reliability and completeness are more important than speed

## Quick Start

1. Create and activate your virtual environment.
2. Install dependencies:

	`uv sync`

3. Run the starter script:

	`python main.py`

4. Open the notebook:

	`deep_agent/1_basic_DA.ipynb`

## Configuration

For provider-backed tool and model usage, configure environment variables in `.env` as needed. Typical values include API keys for your chosen LLM and tool providers.

## Notes on Dependencies

This project intentionally pins `groq` to `<1.0.0` to remain compatible with `langchain-groq`.

## License

This project is licensed under the terms in the `LICENSE` file.
