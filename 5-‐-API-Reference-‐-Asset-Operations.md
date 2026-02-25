## Purpose

Reference for asset-level operations in the Immich integration layer.

## Typical Asset Shape

```go
type Asset struct {
    ID               string
    OwnerID          string
    OriginalPath     string
    OriginalFileName string
    FileCreatedAt    time.Time
    FileModifiedAt   time.Time
    UpdatedAt        time.Time
    IsArchived       bool
}
```

## Operations

- `ListAssets(ctx, client, options)`
- `GetAsset(ctx, client, assetID)`
- `UpdateAsset(ctx, client, asset)`
- `DeleteAsset(ctx, client, assetID)`

## How It Works

- All calls use shared client behavior for retries/timeouts.
- Context should be passed for cancellation and deadline control.
- Filter options should be used to avoid over-fetching.

## Example

```go
options := &ListOptions{Take: 100}
assets, err := ListAssets(ctx, client, options)
if err != nil {
    return err
}
_ = assets
```
