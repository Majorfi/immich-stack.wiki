## Purpose

Install Immich Stack using source, release binaries, or container workflows.

## Prerequisites

- Go 1.21+ for source builds
- Docker if using containerized execution
- Immich API access (`API_KEY`, `API_URL`)

## Option 1: Install From Source

```sh
git clone https://github.com/majorfi/immich-stack.git
cd immich-stack
go build -o immich-stack ./cmd/...
```

Optional:

```sh
sudo mv immich-stack /usr/local/bin/
```

## Option 2: Use Pre-Built Binary

1. Download from releases.
2. Extract and run.
3. Move to `PATH` if desired.

## Option 3: Docker Compose

```sh
cp .env.example .env
docker compose up -d
docker compose logs -f
```

## How It Works

- Source and binary mode run the same CLI.
- Docker mode wraps the same CLI with environment-driven config.
- Runtime behavior is controlled by env vars or flags, not by install method.

## Validation

```sh
immich-stack --help
```

Or if using Compose:

```sh
docker compose ps
```

## Related Pages

- [Getting Started - Quick Start](Getting-Started-Quick-Start)
- [Integration - Docker Compose](Integration-Docker-Compose)
