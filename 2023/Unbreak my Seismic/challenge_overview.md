# Challenge Overview — Unbreak my Seismic

Archived copy of the official problem statement (ThinkOnward / Onward Challenges), kept as reference.
Source: [Wayback capture](https://web.archive.org/web/20260814094019/https://thinkonward.com/app/c/challenges/unbreak-my-seismic)

Part 3 of the four-part **Encoded Reality** series on analysing and modelling seismic data. It shares
structure and scoring with *Parallel Perspectives* — the only difference is how the line is broken
apart: **2D patches** here, 1D strips in Parallel Perspectives.

**Timeline:** opened 20 Dec 2023, closed 22 Mar 2024 (22:00 UTC)
**Prizes:** cash for 1st, 2nd and 3rd place in the final evaluation

## Task

A series of 2D seismic lines has been broken into offset rectangular patches, scrambled in space along
the line and sometimes rotated from their original orientation. Build a machine learning or deep
learning model that takes the seismic "jigsaw puzzle" and puts the pieces back together in the correct
order. The submission is a JSON file containing the patch order for several lines in the test set.

## Background / domain hints

- A dull area at the top of the line is the water column (mostly offshore data).
- Higher-frequency reflections are common in the upper part, lower frequencies lower down.
- Alternating black/white layers represent rock density changes, like a medical ultrasound image.
- Geology rules that help: sedimentary layers are deposited horizontally and are laterally continuous;
  faults offset layers but can be restored by matching patterns on either side; different sedimentary
  rocks have characteristic seismic signatures regardless of age.

## Evaluation

- Compare the reconstructed result with the original using a similarity metric per test image, with a
  penalty for local differences.
- `W0 = 1` (overall similarity weight), `W1 = 0.1` (penalty weight).
- Base similarity/dissimilarity metric: **NCC (Normalized Cross-Correlation)**.
- Aggregated across all test images using the **trimmed mean**. Higher score is better.
- Improperly formatted JSON results in an error; a sample submission file is on the Data tab.

## Final evaluation

Top leaderboard submissions are invited to send fully reproducible code for panel review.

- Run on an AWS SageMaker `g5.12xlarge`, must complete within 24 hours.
- Only submissions using machine-learning approaches are considered.
- Global similarity metric = 95% of the final score; notebook interpretability (documentation,
  docstrings, markdown, clear variables, Python style) = 5%.

Required in a final submission: a clearly written Jupyter notebook pipeline, a `requirements.txt` with
run instructions, and any supplemental data or code needed to reproduce the results, including library
versions and Python version (>= 3.6).

**Result:** Leo Dinendra — **2nd place** (cash prize).
