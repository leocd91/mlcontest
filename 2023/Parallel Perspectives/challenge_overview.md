# Challenge Overview — Parallel Perspectives

Archived copy of the official problem statement (Onward / ThinkOnward Challenges), kept as reference.
Source: [Wayback capture](https://web.archive.org/web/20260814092017/https://thinkonward.com/app/c/challenges/parallel-perspectives)

Part 2 of the four-part **Encoded Reality** series on analysing and modelling geophysical data. It
shares theme, structure and scoring with *Unbreak my Seismic* (part 3) — here the line is broken into
**1D vertical trace columns**, whereas Unbreak my Seismic uses 2D patches.

**Timeline:** opened 13 Dec 2023, closed 15 Mar 2024 (22:00 UTC)
**Prizes:** cash for 1st, 2nd and 3rd place in the final evaluation

## Task

A series of 2D seismic lines has been scrambled in 1D — the vertical trace columns are shuffled. Build
a machine learning or deep learning model that unscrambles the traces and restores the original line.
The submission is a JSON file containing the trace order for several lines in the test set.

## Background / domain hints

- A dull area at the top of the line is the water column (mostly offshore data).
- Higher-frequency reflections are common in the upper part, lower frequencies lower down.
- Alternating black/white layers represent rock density changes, like a medical ultrasound image.
- Geology rules that help: sedimentary layers are deposited horizontally and are laterally continuous;
  faults offset layers but can be restored by matching patterns on either side; different sedimentary
  rocks have characteristic seismic signatures regardless of age.

## Evaluation

- Similarity metric per test image, with a penalty for local differences.
- `w0 = 1` (overall similarity weight), `w1 = 0.1` (penalty weight).
- Base similarity/dissimilarity metric: **NCC (Normalized Cross-Correlation)**.
- Aggregated across all test images with the **trimmed mean**. Higher is better.
- Improperly formatted JSON returns an error; a sample submission file is on the Data tab.

## Final evaluation

- Top leaderboard submissions submit fully reproducible code for panel review.
- Run on an AWS SageMaker `g5.12xlarge`, must complete within 24 hours.
- Global similarity metric = 95% of the final score; notebook interpretability = 5%.

Required: a clearly written notebook pipeline, `requirements.txt` with run instructions, and any
supplemental data/code needed to reproduce results, with library versions and Python version (>= 3.6).

**Result:** no final placement — see README for the honest status of this entry.
