## Purpose

Run Immich Stack as a single container with simple environment-based config.

## Quick Start

```sh
cat > .env << 'EOL'
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
RUN_MODE=cron
CRON_INTERVAL=3600
EOL

docker run -d --name immich-stack --env-file .env -v ./logs:/app/logs majorfi/immich-stack:latest
```

## Image Sources

```sh
docker pull majorfi/immich-stack:latest
docker pull ghcr.io/majorfi/immich-stack:latest
```

## How It Works

- Container reads all behavior from env vars.
- Optional file logging uses `/app/logs`.
- Same CLI behavior as binary mode.

## Common Commands

```sh
docker logs -f immich-stack
docker stop immich-stack
docker rm immich-stack
```

## Update Flow

```sh
docker pull majorfi/immich-stack:latest
docker stop immich-stack
docker rm immich-stack
docker run -d --name immich-stack --env-file .env -v ./logs:/app/logs majorfi/immich-stack:latest
```

## Related Pages

- [Integration - Docker Compose](Integration-Docker-Compose)
- [API Reference - Environment Variables](API-Reference-Environment-Variables)
