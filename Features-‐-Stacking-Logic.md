## Purpose

Explain how assets are grouped and how stack parent selection is decided.

## Grouping Modes

1. Legacy mode: simple AND criteria array.
2. Advanced groups mode: multiple criteria groups with OR/AND.
3. Advanced expression mode: nested AND/OR/NOT trees.

## Parent Selection Order

1. `PARENT_FILENAME_PROMOTE` order.
2. `PARENT_EXT_PROMOTE` order.
3. Built-in extension rank (`jpeg > jpg > png > others`).
4. Alphabetical tie-break.

## How It Works

1. Fetch assets and existing stacks.
2. Group assets by criteria mode.
3. Sort each group using promotion rules.
4. First asset becomes parent.
5. Apply or simulate stack operations.

## Sequence Handling

- Use `sequence` for generic numeric ordering.
- Use `sequence:4` for fixed 4-digit sequences.
- Use `sequence:IMG_` for prefix-scoped sequences.

## Examples

```sh
PARENT_FILENAME_PROMOTE=edit,hdr,sequence
PARENT_EXT_PROMOTE=.jpg,.dng
```

```sh
PARENT_FILENAME_PROMOTE=,_edited,_crop
```

```sh
PARENT_FILENAME_PROMOTE=COVER,sequence
```

## Safety Features

- `DRY_RUN=true` to preview impact.
- `REPLACE_STACKS=true` for controlled updates.
- `RESET_STACKS=true` only in once mode with explicit confirmation.

## Related Pages

- [Features - Custom Criteria](Features-Custom-Criteria)
- [How-To - Debug Parent Selection](How-To-Debug-Parent-Selection)
