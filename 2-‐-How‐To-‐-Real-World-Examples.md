## Purpose

Provide copy-paste configurations for common camera and editing workflows.

## How It Works

- Grouping combines filename logic with time proximity.
- Parent selection then chooses the stack representative.
- You can tune grouping and parent behavior independently.

## Example 1: RAW + JPEG Pairing

Works out of the box for many camera formats:

```sh
API_KEY=your_key
API_URL=http://immich-server:2283/api
```

## Example 2: Pixel Motion and Edited Variants

Prefer non-edited originals:

```sh
PARENT_FILENAME_PROMOTE=,mp,cover,edit,crop,hdr,biggestNumber
```

## Example 3: Google Photos Edited Copies

```sh
CRITERIA='[{"key":"originalFileName","split":{"delimiters":["-","~","."],"index":0}},{"key":"localDateTime","delta":{"milliseconds":1000}}]'
PARENT_FILENAME_PROMOTE=edit,cover,crop,hdr,biggestNumber
```

## Example 4: Burst with Shared Timestamp

```sh
CRITERIA='[{"key":"originalFileName","regex":{"key":"BURST(\\d+)","index":1}},{"key":"localDateTime","delta":{"milliseconds":1000}}]'
PARENT_FILENAME_PROMOTE=cover,sequence
```

## Example 5: Prefer RAW Parent

```sh
PARENT_EXT_PROMOTE=.dng,.cr2,.cr3,.nef,.arw,.raf,.jpg,.jpeg,.png
```

## Example 6: Multi-Camera Setup

```sh
CRITERIA='{"mode":"advanced","expression":{"operator":"AND","children":[{"operator":"OR","children":[{"criteria":{"key":"originalFileName","regex":{"key":"^PXL_","index":0}}},{"criteria":{"key":"originalFileName","regex":{"key":"^IMG_","index":0}}}]},{"criteria":{"key":"localDateTime","delta":{"milliseconds":1000}}}]}}'
```

## Validation

```sh
LOG_LEVEL=debug immich-stack --dry-run
```

## Related Pages

- [Features - Custom Criteria](Features-Custom-Criteria)
- [How-To - Debug Parent Selection](How-To-Debug-Parent-Selection)
