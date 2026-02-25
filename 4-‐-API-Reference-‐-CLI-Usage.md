## Purpose

Command and flag reference for all CLI entry points.

## Command Structure

```sh
immich-stack [command] [flags]
```

## Commands

- default `immich-stack`: stack processing
- `duplicates`: duplicate detection
- `fix-trash`: trash consistency repair
- `help`: usage help

## Core Global Flags

| Flag | Env Var | Description |
| --- | --- | --- |
| `--api-key` | `API_KEY` | API key, supports comma-separated keys |
| `--api-url` | `API_URL` | Immich API base URL |
| `--log-level` | `LOG_LEVEL` | Log verbosity |
| `--log-format` | `LOG_FORMAT` | Log output format |

## Stack Command Flags

| Flag | Env Var |
| --- | --- |
| `--dry-run` | `DRY_RUN` |
| `--replace-stacks` | `REPLACE_STACKS` |
| `--reset-stacks` | `RESET_STACKS` |
| `--confirm-reset-stack` | `CONFIRM_RESET_STACK` |
| `--criteria` | `CRITERIA` |
| `--parent-filename-promote` | `PARENT_FILENAME_PROMOTE` |
| `--parent-ext-promote` | `PARENT_EXT_PROMOTE` |
| `--with-archived` | `WITH_ARCHIVED` |
| `--with-deleted` | `WITH_DELETED` |
| `--run-mode` | `RUN_MODE` |
| `--cron-interval` | `CRON_INTERVAL` |
| `--remove-single-asset-stacks` | `REMOVE_SINGLE_ASSET_STACKS` |
| `--filter-album-ids` | `FILTER_ALBUM_IDS` |
| `--filter-taken-after` | `FILTER_TAKEN_AFTER` |
| `--filter-taken-before` | `FILTER_TAKEN_BEFORE` |

## Examples

```sh
immich-stack --api-key your_key --dry-run
immich-stack duplicates --api-key your_key
immich-stack fix-trash --api-key your_key --dry-run
```

```sh
immich-stack --filter-album-ids "Vacation Photos" --filter-taken-after 2024-01-01T00:00:00Z --api-key your_key
```

## Precedence

CLI flag values override environment variable values.

