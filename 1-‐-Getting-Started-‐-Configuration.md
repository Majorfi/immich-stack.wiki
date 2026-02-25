## Purpose

Configure run mode, stack behavior, filtering, and logging safely.

## Required Variables

```sh
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
```

## Run Modes

```sh
RUN_MODE=once
```

```sh
RUN_MODE=cron
CRON_INTERVAL=3600
```

## Stack Management

```sh
DRY_RUN=true
REPLACE_STACKS=false
RESET_STACKS=false
```

Reset requires exact confirmation text and `RUN_MODE=once`.

## Parent Selection

```sh
PARENT_FILENAME_PROMOTE=cover,edit,crop,hdr,biggestNumber
PARENT_EXT_PROMOTE=.jpg,.png,.jpeg,.heic,.dng
```

Useful patterns:

- Negative matching: `,_edited,_crop`
- Sequence ordering: `sequence`, `sequence:4`, `sequence:IMG_`

## Filtering

```sh
FILTER_ALBUM_IDS=Vacation Photos,Family
FILTER_TAKEN_AFTER=2024-01-01T00:00:00Z
FILTER_TAKEN_BEFORE=2024-12-31T23:59:59Z
```

## Logging

```sh
LOG_LEVEL=info
LOG_FORMAT=text
LOG_FILE=/app/logs/immich-stack.log
```

## Example Baseline Config

```sh
API_KEY=your_immich_api_key
API_URL=http://immich-server:2283/api
RUN_MODE=once
DRY_RUN=true
PARENT_FILENAME_PROMOTE=cover,edit,crop,hdr,biggestNumber
PARENT_EXT_PROMOTE=.jpg,.png,.jpeg,.heic,.dng
LOG_LEVEL=info
LOG_FORMAT=text
```

## Related Pages

- [API Reference - Environment Variables](API-Reference-Environment-Variables)
- [Features - Custom Criteria](Features-Custom-Criteria)
