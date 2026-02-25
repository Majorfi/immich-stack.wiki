## Purpose

Run your first safe stack cycle in minutes.

## Minimal Local Run

```sh
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
DRY_RUN=true
immich-stack
```

## Minimal Docker Run

```sh
cat > .env << 'EOL'
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
RUN_MODE=once
DRY_RUN=true
EOL

docker run -d --name immich-stack --env-file .env majorfi/immich-stack:latest
docker logs -f immich-stack
```

## Core Commands

```sh
immich-stack
immich-stack duplicates
immich-stack fix-trash --dry-run
```

## How It Works

1. Fetch current stacks and assets.
2. Compute desired grouping.
3. Sort each group to select parent.
4. Apply (or simulate) stack changes.

## Burst Example

```sh
PARENT_FILENAME_PROMOTE=COVER,sequence
immich-stack --dry-run
```

## Next Steps

- Tune behavior: [Getting Started - Configuration](Getting-Started-Configuration)
- Understand grouping: [Features - Stacking Logic](Features-Stacking-Logic)
