## Purpose

Provide an operator checklist for stable installs and predictable runtime behavior.

## Installation Paths

- Source and release binaries: [Getting Started - Installation](Getting-Started-Installation)
- Container runtime: [Integration - Docker](Integration-Docker)
- Compose deployment: [Integration - Docker Compose](Integration-Docker-Compose)

## Configuration Paths

- Core runtime options: [Getting Started - Configuration](Getting-Started-Configuration)
- Full variable reference: [API Reference - Environment Variables](API-Reference-Environment-Variables)

## Recommended Baseline

1. Start with `RUN_MODE=once` and `DRY_RUN=true`.
2. Validate grouping and parent behavior on real data.
3. Switch to `RUN_MODE=cron` only after validation.
4. Keep `LOG_LEVEL=info` in production and raise to `debug` only during investigations.

## Validation Checklist

- `API_URL` resolves from where the stack runs.
- `API_KEY` has access to expected assets.
- First dry-run logs are correct.
- Full run executes without stack churn between repeated runs.

## Related Pages

- [Operations](Operations)
- [Troubleshooting](Troubleshooting)
