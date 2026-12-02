# slug-shape

People writing a URL slug.

The slug is lowercase words and hyphens.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/slug-shape
```

Manual:

```bash
cp -r skills/slug-shape ~/.claude/skills/slug-shape
```

## Command

```bash
python skills/slug-shape/scripts/check.py check skills/slug-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
