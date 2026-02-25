## Purpose

Promote edited versions over originals when filenames include numeric edit suffixes.

## Problem

Without configuration, base originals can be selected as stack parent instead of edited versions like `~2`, `~3`, or `~5`.

## Solution

Include `biggestNumber` in `PARENT_FILENAME_PROMOTE`.

```sh
PARENT_FILENAME_PROMOTE=cover,edit,crop,hdr,biggestNumber
```

## How It Works

1. Filename is split by configured delimiters.
2. Numeric suffixes are compared as numbers.
3. Highest suffix is promoted first.

## Example

```text
PXL_20250823_193751711.jpg
PXL_20250823_193751711~2.jpg
PXL_20250823_193751711~5.jpg
```

Parent becomes `~5.jpg` with `biggestNumber`.

## Troubleshooting

- Ensure delimiters match your naming style.
- Keep `biggestNumber` in promote list when using numeric edit suffixes.
- Use dry-run to validate promotion ordering.

## Related Pages

- [Features - Stacking Logic](Features-Stacking-Logic)
- [How-To - Debug Parent Selection](How-To-Debug-Parent-Selection)
