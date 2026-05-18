# ToDos

A prioritized list of open questions and next steps.

## P0 (blockers)

- [x] Research & select specific PromptFlow examples to migrate → **Done.** Selected: `chat-with-wikipedia` (linear), `use_functions_with_chat_models` (tool-use), `autonomous-agent` (agentic loops). See [decision record](decisions/2026-02-13/p0-research-sdk-and-examples.md).
- [x] Validate `agent-framework` Python SDK → **Done.** Package: `agent-framework` v1.0.0b260212 (beta, `--pre`). Agent, tools, multi-agent orchestration confirmed. See decision record.
- [x] Validate `azure-ai-projects` SDK for Foundry Agent Service → **Done.** Package: `azure-ai-projects` v1.0.0 (GA). `.agents` property, Entra ID auth, tracing confirmed. See decision record.
- [x] Validate `azure-ai-evaluation` SDK → **Done.** Package: `azure-ai-evaluation` v1.15.0 (GA). Quality, safety, agent-specific evaluators confirmed. See decision record.

## P1 (next)

- [x] Scaffold `src/` directory structure: `wikipedia/`, `function_calling/`, `autonomous_agent/` — each with `promptflow/`, `agent_framework/`, `foundry/`, `evaluation/` subdirs
- [x] Create `pyproject.toml` with dependencies: `agent-framework`, `azure-ai-projects`, `azure-ai-evaluation`, `azure-identity`, `python-dotenv`
- [x] Create `.env.sample` with all required environment variables
- [x] Set up `uv` environment — `.python-version` pinned to 3.11, `uv.lock` committed, `[tool.uv]` prerelease config for agent-framework beta
- [x] Write README with project structure, setup instructions, uv workflow, and running each example
- [ ] Copy original PromptFlow reference files into `src/*/promptflow/` (from microsoft/promptflow repo)
- [ ] Build Example 1 — `wikipedia/agent_framework/`: migrate chat-with-wikipedia to agent-framework Agent with tools
- [ ] Build Example 2 — `function_calling/agent_framework/`: migrate use_functions_with_chat_models to agent-framework
- [ ] Build Example 2 variant — `function_calling/foundry/`: same example on Foundry Agent Service
- [ ] Set up observability: OpenTelemetry tracing → Application Insights (shared setup module)
- [ ] Set up evaluation: `wikipedia/evaluation/` with RelevanceEvaluator, GroundednessEvaluator
- [ ] Write README with project structure, setup instructions, and running each example

## P2 (later)

- [ ] Build Example 3 — `autonomous_agent/agent_framework/`: multi-step agentic loop with wiki search + Python REPL tools
- [ ] Add RAG pattern example — potentially migrate `chat-with-pdf` using Azure AI Search instead of local FAISS
- [ ] Write `workshop.md` — step-by-step hands-on guide
- [ ] Add evaluation datasets with ground truth for each example
- [ ] Add red teaming / safety evaluation using `RedTeam` class
- [ ] Add Mermaid diagrams for each example's agent flow
- [ ] Explore agent-specific evaluators: `IntentResolutionEvaluator`, `TaskAdherenceEvaluator`, `ToolCallAccuracyEvaluator`
