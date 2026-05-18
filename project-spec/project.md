# Project

## Overview

- **Name**: PromptFlow-to-MicrosoftAgentFramework
- **One-liner**: Demo repo showing how to migrate Azure PromptFlow applications to Microsoft Agent Framework, with Azure AI Foundry Agent Service integration, evaluation, and observability.

## Goals

- Show a clear migration path from PromptFlow DAG/Flex flows → Microsoft Agent Framework (code-first agents)
- Demonstrate Azure AI Foundry Agent Service as the managed cloud runtime
- Cover observability (OpenTelemetry tracing, Application Insights integration)
- Include evaluation using `azure-ai-evaluation` SDK (relevance, groundedness, safety)
- Provide multiple examples of increasing complexity (simple linear → tool-use → multi-agent)
- Serve as a workshop/hands-on lab (workshop.md — deferred to P2)

## Non-goals

- Production-ready application — this is a teaching/demo repo
- Infrastructure-as-code — manual/portal setup, documented in README
- Microsoft 365 Agents SDK / Teams / Copilot Studio channel integration
- UI/frontend — CLI and notebook interactions only
- Maintaining backward compatibility with the predecessor SK repo

## Tech Stack

- **Languages**: Python 3.11+
- **Package manager**: uv
- **Frameworks**: agent-framework (AI Toolkit / code-first), azure-ai-projects (Foundry Agent Service), azure-ai-evaluation
- **Hosting/Cloud**: Azure AI Foundry (model deployments, Agent Service), Azure AI Search (RAG examples), Application Insights (tracing)
- **CI/CD**: N/A (demo repo)

## Predecessor

- Repo: <https://github.com/jhchein/Promptflow-to-Semantic-Kernel>
- That repo migrated PromptFlow → Semantic Kernel Process Framework
- Semantic Kernel Process Framework has since been discontinued; this repo replaces it with Microsoft Agent Framework

## Audience

- Developers migrating existing PromptFlow applications
- Workshop attendees at Lufthansa Digital Hangar / Microsoft events
- Self-paced learners following the workshop guide

## Observability

- OpenTelemetry tracing for all agent interactions
- Application Insights as the telemetry backend
- Trace visualization via AI Toolkit / Azure AI Foundry portal
