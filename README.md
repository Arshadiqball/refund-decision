# refund-decision

People marking a refund as approve, deny, or needs-policy.

The choice is one of the allowed values.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/refund-decision
```

Manual:

```bash
cp -r skills/refund-decision ~/.claude/skills/refund-decision
```

## Command

```bash
python skills/refund-decision/scripts/check.py check skills/refund-decision/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
