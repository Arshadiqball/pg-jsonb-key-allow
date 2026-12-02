# pg-jsonb-key-allow

People reading keys that the JSONB document actually has.

Every key is on the document list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-jsonb-key-allow
```

Manual:

```bash
cp -r skills/pg-jsonb-key-allow ~/.claude/skills/pg-jsonb-key-allow
```

## Command

```bash
python skills/pg-jsonb-key-allow/scripts/check.py check skills/pg-jsonb-key-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
