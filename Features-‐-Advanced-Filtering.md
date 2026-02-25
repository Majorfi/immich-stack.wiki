## Purpose

Summarize major improvements in advanced filtering and safer grouping behavior.

## Highlights

- Expression-based criteria with nested AND/OR/NOT.
- Group-level OR/AND logic in advanced groups.
- Safer regex behavior when no match is found.
- Clear precedence when both CLI and environment criteria are set.

## How It Works

- `--criteria` on the command line overrides `CRITERIA` from env.
- Expression mode evaluates tree nodes recursively.
- Group mode evaluates each configured group independently.
- Regex non-match does not force accidental grouping.

## Examples

### Expression Example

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

### CLI Overrides Env

```sh
CRITERIA='[{"key":"originalFileName","split":{"delimiters":["~","."],"index":0}}]' \
immich-stack --criteria '{"mode":"advanced","groups":[{"operator":"OR","criteria":[{"key":"originalPath","split":{"delimiters":["/"],"index":2}},{"key":"localDateTime","delta":{"milliseconds":1000}}]}]}'
```

## Related Pages

- [Features - Custom Criteria](Features-Custom-Criteria)
- [API Reference - CLI Usage](API-Reference-CLI-Usage)
