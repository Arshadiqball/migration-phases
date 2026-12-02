# migration-phases

People planning a schema or API migration.

The three phases are in that order. Expand does not drop. Rollback is written.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/migration-phases
```

Manual:

```bash
cp -r skills/migration-phases ~/.claude/skills/migration-phases
```

## Command

```bash
python skills/migration-phases/scripts/check.py check skills/migration-phases/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
