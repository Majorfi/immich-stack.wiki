## Purpose

Safely move from one criteria setup to another without surprises.

## Migration Strategies

1. Clean slate (`RESET_STACKS=true`): highest impact, clean result.
2. Incremental replace (`REPLACE_STACKS=true`): targeted updates.
3. Additive (`REPLACE_STACKS=false`): safest, minimal disruption.

## Safety Workflow

1. Save old criteria.
2. Dry-run new criteria.
3. Review logs and expected stack changes.
4. Execute chosen strategy.
5. Re-validate with a second run.

## Example: Incremental Delta Change

```sh
REPLACE_STACKS=true
DRY_RUN=true
CRITERIA='[{"key":"localDateTime","delta":{"milliseconds":2000}}]'
immich-stack
```

Then:

```sh
REPLACE_STACKS=true
DRY_RUN=false
CRITERIA='[{"key":"localDateTime","delta":{"milliseconds":2000}}]'
immich-stack
```

## Example: Clean Slate

```sh
RUN_MODE=once
RESET_STACKS=true
CONFIRM_RESET_STACK="I acknowledge all my current stacks will be deleted and new one will be created"
CRITERIA='[{"key":"originalFileName","split":{"delimiters":["."],"index":0}},{"key":"localDateTime","delta":{"milliseconds":1000}}]'
immich-stack
```

## Related Pages

- [Features - Custom Criteria](Features-Custom-Criteria)
- [Troubleshooting](Troubleshooting)
