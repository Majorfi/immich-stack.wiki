## Purpose

Understand command roles and choose the right workflow for your goal.

## Command Map

```sh
immich-stack
immich-stack duplicates
immich-stack fix-trash
```

## What Each Command Does

- `immich-stack`: compute and apply stack grouping.
- `duplicates`: find exact filename+timestamp duplicates.
- `fix-trash`: move related assets to trash when stack members are already trashed.

## How It Works

- All commands share core connection and logging flags.
- `duplicates` is read-only.
- `fix-trash` reuses grouping logic to identify related assets.

## Example Workflows

### Initial Organization

```sh
immich-stack duplicates --api-key your_key
immich-stack --api-key your_key --dry-run
immich-stack --api-key your_key
```

### Regular Maintenance

```sh
immich-stack duplicates --api-key your_key
immich-stack fix-trash --api-key your_key --dry-run
immich-stack --api-key your_key
```

## Related Pages

- [Commands - Duplicates](Commands-Duplicates)
- [Commands - Fix Trash](Commands-Fix-Trash)
- [API Reference - CLI Usage](API-Reference-CLI-Usage)
