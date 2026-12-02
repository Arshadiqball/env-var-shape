# env-var-shape

People naming an environment variable.

The name is uppercase with underscores.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/env-var-shape
```

Manual:

```bash
cp -r skills/env-var-shape ~/.claude/skills/env-var-shape
```

## Command

```bash
python skills/env-var-shape/scripts/check.py check skills/env-var-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
