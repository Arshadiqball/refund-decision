---
name: refund-decision
description: "The decision is approve, deny, or needs-policy. Use when deciding a refund, a return, or a credit."
license: MIT
---

# Refund decision

The choice is one of the allowed values.

This is for People marking a refund as approve, deny, or needs-policy. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Pick from the list. Do not invent a new label.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "options": [
    "approve",
    "deny",
    "needs-policy"
  ],
  "chosen": "needs-policy"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the choice.

Ask: Ship it, or change it?
