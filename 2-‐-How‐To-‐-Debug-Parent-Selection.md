## Purpose

Find why the wrong asset becomes stack parent and fix it deterministically.

## Parent Precedence

1. `PARENT_FILENAME_PROMOTE` order.
2. `PARENT_EXT_PROMOTE` order.
3. Built-in extension ranking.
4. Alphabetical and deterministic tie-breakers.

## Debug Workflow

1. Enable debug and dry-run:

```sh
DRY_RUN=true
LOG_LEVEL=debug
```

2. Validate your promotion configuration:

```sh
PARENT_FILENAME_PROMOTE=edit,raw,original
PARENT_EXT_PROMOTE=.jpg,.dng
```

3. Re-run and inspect parent candidate logs.

## Common Problems and Fixes

### Sequence Misordering

Use:

```sh
PARENT_FILENAME_PROMOTE=sequence
```

Or constrained sequence:

```sh
PARENT_FILENAME_PROMOTE=sequence:4
```

### Edited Files Not Promoted

Use multiple match tokens:

```sh
PARENT_FILENAME_PROMOTE=edit,edited,final
```

### Negative Matching

Prefer unedited files:

```sh
PARENT_FILENAME_PROMOTE=,_edited,_crop
```

## Minimal Repro Pattern

Set narrow criteria to isolate one file family:

```sh
CRITERIA='[{"key":"originalFileName","regex":{"key":"^IMG_1234","index":0}}]'
DRY_RUN=true
LOG_LEVEL=debug
immich-stack
```

## Related Pages

- [Features - Stacking Logic](Features-Stacking-Logic)
- [Troubleshooting](Troubleshooting)
