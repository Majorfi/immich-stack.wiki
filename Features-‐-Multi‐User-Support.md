## Purpose

Process multiple users in one run by providing multiple API keys.

## Configuration

```sh
API_KEY=key1,key2,key3
API_URL=http://immich-server:2283/api
```

## How It Works

1. CLI splits keys by comma.
2. Users are processed sequentially.
3. Errors for one user do not block others.
4. Logs identify the active user context.

## Example Run

```text
Processing user: John Doe (john@example.com)
Found 1000 assets
Created 50 stacks
```

## Best Practices

- Use separate keys per user.
- Keep intervals realistic for aggregate library size.
- Review logs per user for partial failures.

## Related Pages

- [Commands - Overview](Commands-Overview)
- [Features - Cron Mode](Features-Cron-Mode)
