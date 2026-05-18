# Constraints

## Security

- Secrets handling: `.env` file (gitignored). Template provided as `.env.sample`.
- Never commit credentials, API keys, or connection strings.
- Use `DefaultAzureCredential` (azure-identity) for Azure service access where supported.

## Privacy & Data Handling

- PII policy: No PII in logs. Use correlation IDs for tracing.
- Demo datasets must not contain real customer data.

## Auth Model

- Azure Identity (`DefaultAzureCredential`) for Foundry Agent Service and Azure AI Search.
- API keys only as fallback for local development, stored in `.env`.

## Networking

- N/A — demo repo uses public endpoints. No private networking required.
