## Purpose

Define exactly how assets should be grouped using JSON criteria.

## Supported Formats

1. Legacy array format (simple AND).
2. Advanced groups format (group-level operators).
3. Advanced expression format (nested AND/OR/NOT).

## How It Works

- Each criterion extracts comparable values.
- Extraction can use split, regex, or time delta logic.
- Matching assets form one group, then parent sorting rules are applied.

## Core Building Blocks

### Split

```json
{
  "key": "originalFileName",
  "split": { "delimiters": ["~", "."], "index": 0 }
}
```

### Regex

```json
{
  "key": "originalFileName",
  "regex": { "key": "PXL_(\\d{8})_(\\d+)", "index": 1 }
}
```

### Delta

```json
{
  "key": "localDateTime",
  "delta": { "milliseconds": 1000 }
}
```

## Examples

### Legacy

```json
[
  {
    "key": "originalFileName",
    "split": { "delimiters": ["~", "."], "index": 0 }
  },
  {
    "key": "localDateTime",
    "delta": { "milliseconds": 1000 }
  }
]
```

### Advanced Groups

```json
{
  "mode": "advanced",
  "groups": [
    {
      "operator": "AND",
      "criteria": [
        { "key": "originalFileName", "regex": { "key": "^PXL_", "index": 0 } },
        { "key": "localDateTime", "delta": { "milliseconds": 1000 } }
      ]
    }
  ]
}
```

### Advanced Expression

```json
{
  "mode": "advanced",
  "expression": {
    "operator": "AND",
    "children": [
      {
        "operator": "OR",
        "children": [
          {
            "criteria": {
              "key": "originalFileName",
              "regex": { "key": "^PXL_", "index": 0 }
            }
          },
          {
            "criteria": {
              "key": "originalFileName",
              "regex": { "key": "^IMG_", "index": 0 }
            }
          }
        ]
      },
      {
        "criteria": {
          "key": "localDateTime",
          "delta": { "milliseconds": 2000 }
        }
      }
    ]
  }
}
```

## UX Tips

- Start with legacy format.
- Add complexity only when you need it.
- Validate every change with dry-run before write mode.

## Related Pages

- [How-To - Migrate Criteria](How-To-Migrate-Criteria)
- [How-To - Optimize Performance](How-To-Optimize-Performance)
