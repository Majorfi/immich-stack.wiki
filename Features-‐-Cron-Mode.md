## Purpose

Run automated periodic stacking with predictable behavior and safe operations.

## Configuration

```sh
RUN_MODE=cron
CRON_INTERVAL=3600
```

## How It Works

1. Run starts immediately on process boot.
2. After completion, app sleeps for `CRON_INTERVAL`.
3. Next cycle starts after sleep.
4. Process repeats until stopped.

The process is stateless between cycles.

## Interval Sizing

Use:

```text
CRON_INTERVAL = (expected_processing_time * 2) + buffer
```

If average processing time is 10 minutes, use at least 30 minutes.

## Signal Handling

- `SIGTERM` and `SIGINT`: finish current cycle and exit.
- `SIGKILL`: immediate stop.

## Example Compose Snippet

```yaml
services:
  immich-stack:
    image: majorfi/immich-stack:latest
    init: true
    stop_grace_period: 5m
```

## Best Practices

- Start with dry-run cycles first.
- Use persistent logging (`LOG_FILE`) for incidents.
- Monitor cycle duration and error rates.

## Related Pages

- [Features - Multi-User Support](Features-Multi-User-Support)
- [How-To - Optimize Performance](How-To-Optimize-Performance)
