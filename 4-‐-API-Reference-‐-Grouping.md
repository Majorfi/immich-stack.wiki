## Purpose

Reference for grouping operations and criteria model types.

## Core Grouping Operations

- `GroupAssets(ctx, client, assets, criteria)`
- `GetGroup(ctx, client, groupID)`
- `UpdateGroup(ctx, client, group)`
- `DeleteGroup(ctx, client, groupID)`

## Criteria Model

```go
type Criterion struct {
    Key   string
    Split *SplitConfig
    Delta *DeltaConfig
}
```

```go
type SplitConfig struct {
    Delimiters []string
    Index      int
}
```

```go
type DeltaConfig struct {
    Milliseconds int64
}
```

## How It Works

- Criteria extraction derives comparable values.
- Grouping joins assets whose extracted values match under the chosen logic mode.
- Parent sorting runs after grouping.
