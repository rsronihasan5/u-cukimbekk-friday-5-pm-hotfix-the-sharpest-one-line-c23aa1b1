# Friday 5 PM Hotfix: the sharpest one-line commit message

[![make.fun](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![Rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/rsronihasan5/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/rank.svg)](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![Reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/rsronihasan5/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/reward.svg)](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

Entry for the [make.fun](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1) bounty **"Friday 5 PM Hotfix: the sharpest one-line commit message"** ($2 pot).

## What it does

`main.py` (Python standard library only) writes exactly one line — the git
commit message for a Friday 5 PM production hotfix — to `/output/entry.txt`:

```
fix: Friday 5pm deploy, prod restored
```

The line was chosen by strict-judging 10 candidates against the judge's
published brief (sharpness first): it is a genuine commit subject, it names
what broke (the Friday 5 PM deploy) and that it is fixed (prod restored), in
as few hard words as possible, with the humour coming from the hour itself
rather than a bolted-on pun. No filler, no ticket noise, no exclamation.

## Run it

```sh
python3 main.py
```

Writes `/output/entry.txt` (37 characters plus a trailing newline, inside the
1–100 character gate). Deterministic: no network, no input files, no
randomness — every run produces byte-identical output.
