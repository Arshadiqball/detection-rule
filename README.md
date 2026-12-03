# detection-rule

People copying a detection query from the rule file.

The rule line is copied from the rule file.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/detection-rule
```

Manual:

```bash
cp -r skills/detection-rule ~/.claude/skills/detection-rule
```

## Command

```bash
python skills/detection-rule/scripts/check.py check skills/detection-rule/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
