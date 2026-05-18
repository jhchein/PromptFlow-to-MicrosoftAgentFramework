# PromptFlow → Microsoft Agent Framework

> Migrate Azure PromptFlow applications to the **Microsoft Agent Framework** (`agent-framework`) and **Azure AI Foundry Agent Service** (`azure-ai-projects`).

This repository demonstrates how to take existing PromptFlow DAG-based flows and rewrite them as code-first agents — with evaluation, observability, and Foundry deployment.

## Examples

| #   | Example                 | Pattern                                  | Key concepts                                                         |
| --- | ----------------------- | ---------------------------------------- | -------------------------------------------------------------------- |
| 1   | `src/wikipedia/`        | Linear pipeline → Agent with tools       | Tool definitions, prompt extraction, chat history, basic tracing     |
| 2   | `src/function_calling/` | Function calling → Agent + Foundry       | Tool schemas, LLM-driven routing, Foundry Agent Service deployment   |
| 3   | `src/autonomous_agent/` | AutoGPT loop → Multi-agent orchestration | Agentic loops, multi-step reasoning, wiki search + Python REPL tools |

Each example includes:

- `promptflow/` — original PromptFlow flow (read-only reference)
- `agent_framework/` — migrated code-first agent
- `foundry/` — Azure AI Foundry Agent Service variant (where applicable)
- `evaluation/` — evaluation scripts using `azure-ai-evaluation`

## Prerequisites

- **Python 3.11+**
- **[uv](https://docs.astral.sh/uv/)** — fast Python package manager
- **Azure subscription** with:
  - Azure OpenAI resource with a `gpt-4o` deployment
  - (Optional) Azure AI Foundry project for Agent Service examples
  - (Optional) Application Insights for tracing

## Setup

### 1. Install uv

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Or via pip (any OS)
pip install uv
```

### 2. Clone and sync

```bash
git clone https://github.com/yourorg/PromptFlow-to-MicrosoftAgentFramework.git
cd PromptFlow-to-MicrosoftAgentFramework

# Create .venv + install all dependencies (base + evaluation + foundry + dev)
uv sync --extra evaluation --extra foundry --extra dev
```

> **Note:** `agent-framework` is currently in beta (`1.0.0b*`). The `[tool.uv]` section in `pyproject.toml` is configured to allow pre-release packages automatically — no `--pre` flag needed.

### 3. Configure environment

```bash
cp .env.sample .env
# Edit .env with your Azure OpenAI endpoint and deployment name
```

Then authenticate to Azure:

```bash
az login
```

### 4. Run an example

```bash
# Run the wikipedia agent
uv run python -m src.wikipedia.agent_framework.main

# Run with a specific question
uv run python -m src.wikipedia.agent_framework.main "What is the history of Python?"
```

## Dependency management with uv

This project uses **[uv](https://docs.astral.sh/uv/)** for dependency management. uv replaces pip, pip-tools, and virtualenv with a single fast tool.

### Key files

| File              | Purpose                                           | Committed?      |
| ----------------- | ------------------------------------------------- | --------------- |
| `pyproject.toml`  | Project metadata + dependency declarations        | Yes             |
| `uv.lock`         | Exact resolved versions (cross-platform lockfile) | Yes             |
| `.python-version` | Pinned Python version (`3.11`)                    | Yes             |
| `.venv/`          | Virtual environment (auto-created by `uv sync`)   | No (gitignored) |

### Common commands

```bash
# Install all deps (creates .venv if missing)
uv sync

# Install with optional extras
uv sync --extra evaluation --extra foundry --extra dev

# Add a new dependency
uv add <package>

# Add a dev dependency
uv add --group dev <package>

# Run a script through the managed environment
uv run python script.py

# Run ruff linter
uv run ruff check .

# Update lockfile after manual pyproject.toml edits
uv lock
```

### Dependency groups

| Group        | Packages                                                                           | When to install                        |
| ------------ | ---------------------------------------------------------------------------------- | -------------------------------------- |
| _base_       | `agent-framework`, `azure-identity`, `python-dotenv`, `requests`, `beautifulsoup4` | Always                                 |
| `evaluation` | `azure-ai-evaluation`, `azure-ai-projects`                                         | Running evaluation scripts             |
| `foundry`    | `azure-ai-projects`                                                                | Running Foundry Agent Service examples |
| `dev`        | `ruff`                                                                             | Contributing / linting                 |

## Environment variables

See [.env.sample](.env.sample) for the full list. Key variables:

| Variable                                | Required | Description                                                                                        |
| --------------------------------------- | -------- | -------------------------------------------------------------------------------------------------- |
| `AZURE_AI_PROJECT_ENDPOINT`             | Yes      | AI Foundry project endpoint (`https://<ai-services>.services.ai.azure.com/api/projects/<project>`) |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME`        | Yes      | Model deployment name (e.g., `gpt-5.1`)                                                            |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | Optional | For OpenTelemetry tracing                                                                          |

Authentication uses `DefaultAzureCredential` — run `az login` first. All examples use the Foundry endpoint exclusively; no separate Azure OpenAI endpoint is needed.

## Project structure

```
├── pyproject.toml                # Dependencies + tool config
├── uv.lock                       # Lockfile (committed)
├── .python-version               # Pinned Python version
├── .env.sample                   # Environment variable template
├── src/
│   ├── wikipedia/                # Example 1: Linear pipeline (simple)
│   │   ├── promptflow/           # Original PF flow (read-only)
│   │   ├── agent_framework/      # Migrated agent
│   │   ├── foundry/              # Foundry variant
│   │   └── evaluation/           # Eval scripts + dataset
│   ├── function_calling/         # Example 2: Function calling (intermediate)
│   │   ├── promptflow/
│   │   ├── agent_framework/
│   │   ├── foundry/
│   │   └── evaluation/
│   └── autonomous_agent/         # Example 3: Agentic loops (advanced)
│       ├── promptflow/
│       ├── agent_framework/
│       └── evaluation/
└── .github/                      # CI, instructions, prompts
```

## SDK versions

| Package               | Version  | Status             |
| --------------------- | -------- | ------------------ |
| `agent-framework`     | 1.0.0b\* | Beta (pre-release) |
| `azure-ai-projects`   | 1.0.0    | GA                 |
| `azure-ai-evaluation` | 1.15.0   | GA                 |
| `azure-identity`      | latest   | GA                 |

## Related

- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — source SDK
- [Azure AI Foundry documentation](https://learn.microsoft.com/azure/ai-studio/) — Foundry Agent Service
- [azure-ai-evaluation docs](https://learn.microsoft.com/python/api/azure-ai-evaluation/) — evaluation SDK

## License

[MIT](LICENSE)
