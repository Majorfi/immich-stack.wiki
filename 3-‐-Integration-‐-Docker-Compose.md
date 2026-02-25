## Purpose

Deploy Immich Stack with Compose and integrate it into existing Immich stacks.

## Minimal Service

```yaml
services:
  immich-stack:
    container_name: immich_stack
    image: majorfi/immich-stack:latest
    environment:
      - API_KEY=${API_KEY}
      - API_URL=${API_URL:-http://immich-server:2283/api}
      - RUN_MODE=${RUN_MODE:-once}
      - CRON_INTERVAL=${CRON_INTERVAL:-86400}
      - DRY_RUN=${DRY_RUN:-false}
      - LOG_LEVEL=${LOG_LEVEL:-info}
      - LOG_FORMAT=${LOG_FORMAT:-text}
      - LOG_FILE=${LOG_FILE}
      - CRITERIA=${CRITERIA}
    volumes:
      - ./logs:/app/logs
    restart: on-failure
```

## Immich Integration Steps

1. Add service to the same compose project/network as Immich.
2. Add required env vars in `.env`.
3. Restart stack:

```sh
docker compose down
docker compose up -d
```

## Logging

```sh
docker logs -f immich_stack
docker logs --tail 100 immich_stack
```

Enable file logging:

```sh
LOG_FILE=/app/logs/immich-stack.log
```

## Related Pages

- [Integration - Docker](Integration-Docker)
- [Features - Cron Mode](Features-Cron-Mode)
