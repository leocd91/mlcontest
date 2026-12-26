# Challenge Overview — Detect Text on Crossplots

Archived copy of the official problem statement (ThinkOnward / Shell Xeek), reformatted for readability.
Source: [Wayback capture](https://web.archive.org/web/20260712115315/https://thinkonward.com/app/c/challenges/text-on-crossplots)

**Series:** second of four challenges on retrieving data from documents — the first was *Identify and
Extract Axes Values* (numerical notation); two more followed later in 2022.
**Category:** Sandbox · **Scale:** 126 teams · **Status:** completed

## Task

Extract the text from crossplot images: the **plot title**, the **x-axis label**, the **x-axis unit**,
the **y-axis label** and the **y-axis unit**. The plots come in a variety of sizes, formats, noise
levels and orientations, and some are missing the information entirely.

## Data

Images of two-axis crossplots, one graph per file, with a CSV giving image name, plot title, x-axis
title, x-axis units, y-axis title and y-axis units as the answer key.

## Evaluation

**Predictive leaderboard:** submissions are a CSV with the six target fields, scored against the test
answer key with **Levenshtein distance** (higher is better). Up to 5 CSV submissions per day.

**Final judging:** Xeek requests the models from the top 10 submissions for review by a panel of
judges. A submission must contain a Jupyter notebook, a `requirements.txt` describing the environment
(libraries, versions, Python ≥ 3.6) and any additional generated parameters.

- **Accuracy — 90%** of the final score, using the same Levenshtein scoring. The top 20% of scores get
  the maximum 90 points; others are scored relative to the best submissions.
- **Interpretability — 10%:** documentation quality, clearly named variables, docstrings and markdown.
  Exceptional interpretability gets the full 10 points.
