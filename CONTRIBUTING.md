# Contributing to llm-safety-eval-audits

Thanks for looking. The single most valuable contribution to this repository is
**re-deriving the numbers from the committed data on your own machine and telling
us what happened** — especially if a figure does not survive. This portfolio has
strong internal verification and almost no external reproduction; an independent
result, positive or negative, is worth more than a star.

## Ground rules

- CC BY 4.0 licensed (see `LICENSE`). By opening a pull request you agree your contribution is available under the same license, with attribution.
- Bug reports, reproduction attempts and arguments about the claims are contributions. You do not need to write code.
- One change per pull request.
- If a number in the README disagrees with the data, that is a bug. Please open an issue rather than editing the prose to match — this repository exists because an instrument's output was taken on faith.

## What this repository is

The raw data behind three manuscript drafts that audit measurement instruments used in LLM safety evaluation: a response parser's silent fallback, an LLM judge and a rule classifier against hand labels, and a floor effect in single-component ablation. Every figure quoted in the README is recomputed from committed JSON/JSONL by a standard-library script.

## Reproduce it

No API key, model weights, GPU or network access is needed:

```bash
python scripts/verify_readme_numbers.py
```

The script exits non-zero on any drift and checks the README's own wording as well as the numbers. CI runs it on Python 3.11 and 3.13 on every push. If you find a figure that the script reproduces but that is derived from a bad convention, that is a methodological issue — please open an issue with the alternative derivation.

## Reporting an independent reproduction

Use the issue template "Independent reproduction". What makes a report actionable:

1. The commit hash or version you checked out.
2. `python -c "import sys, platform; print(sys.version, platform.platform())"`.
3. The exact commands and their full output.
4. Expected vs actual, in one sentence.
5. Whether all checks passed, some failed, numbers differed, or you could not run them.

Both "every number reproduces on Ubuntu 24.04" and "the kappa figure cannot be
derived this way" are useful. Please do not fix a failing check silently in a PR
— report it first so the discrepancy is recorded.

## Claim scope

The repository contains no accepted or peer-reviewed paper. The submission
identifiers in the README are author-recorded; no editorial correspondence is
stored here, so submission status cannot be verified from this repository
alone. The hand-labelled benchmark has 32 items — a small sample, and the
kappa figures inherit that uncertainty. Please hold us to those boundaries.
