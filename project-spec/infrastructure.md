# Infrastructure

How the system is deployed and operated.

## IaC

- Tooling: None — manual / portal provisioning, documented in README
- Rationale: Demo repo; keeping setup simple and accessible for workshop attendees

## Required Azure Resources

| Resource                       | Purpose                                   | Notes                                |
| ------------------------------ | ----------------------------------------- | ------------------------------------ |
| Azure AI Foundry project       | Host agent definitions, model deployments | Central hub for all examples         |
| Model deployment (e.g. GPT-4o) | LLM backing the agents                    | Deployed within the Foundry project  |
| Application Insights           | Observability / tracing backend           | Connected to the Foundry project     |
| Azure AI Search (optional)     | RAG examples — vector/hybrid search       | Only needed for RAG-pattern examples |

## Environments

- **Local development**: Python virtualenv via `uv`, `.env` for config
- **Cloud runtime**: Azure AI Foundry Agent Service (for Foundry-hosted agent examples)
