---
name: detection-rule
description: "Checks that a detection note quotes the rule file. Use when reviewing an alert rule."
license: MIT
---

# Detection rule

The rule line is copied from the rule file.

This is for People copying a detection query from the rule file. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "Alert when status is 401 more than 20 times in 5 minutes.",
  "line": "status is 401",
  "anchor": "status",
  "draft": "Page when status is 401."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
