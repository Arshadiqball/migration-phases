---
name: migration-phases
description: "Requires expand, then migrate, then contract, and the expand note cannot say drop. Use when writing a migration plan or a rollout note."
license: MIT
---

# Migration phases

The three phases are in that order. Expand does not drop. Rollback is written.

This is for People planning a schema or API migration. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Describe expand, migrate, contract, and rollback.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "rollback": "Point reads back at the old column.",
  "phases": [
    {
      "name": "expand",
      "note": "Add the new column and write both."
    },
    {
      "name": "migrate",
      "note": "Backfill the new column."
    },
    {
      "name": "contract",
      "note": "Remove the old column after the backfill."
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the three phases and the rollback.

Ask: Ship it, or change it?
