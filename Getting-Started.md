## Purpose

Start quickly and choose the setup path that matches your workflow.

## Choose Your Path

1. Install binaries or Docker image: [Getting Started - Installation](Getting-Started-Installation)
2. Run your first job in minutes: [Getting Started - Quick Start](Getting-Started-Quick-Start)
3. Tune behavior and safety flags: [Getting Started - Configuration](Getting-Started-Configuration)

## First Successful Run

1. Set `API_KEY` and `API_URL`.
2. Run with `DRY_RUN=true`.
3. Validate logs and parent selection.
4. Disable dry-run and execute.

## Minimal Once-Mode Example

```sh
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
RUN_MODE=once
DRY_RUN=true
immich-stack
```

## Minimal Cron-Mode Example

```sh
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
RUN_MODE=cron
CRON_INTERVAL=3600
immich-stack
```

## Related Pages

- [Commands - Overview](Commands-Overview)
- [Features - Stacking Logic](Features-Stacking-Logic)
- [Troubleshooting](Troubleshooting)
