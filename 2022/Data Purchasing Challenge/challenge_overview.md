# Challenge Overview — Data Purchasing Challenge 2022

Archived copy of the official problem statement (AIcrowd / ZEW), reformatted from the pasted page.

**Organisers:** ZEW – Leibniz Centre for European Economic Research (Dominik Rehse, Sebastian Valet,
Johannes Walter), as part of a larger research project on the economics of data purchasing.
**Rounds:** Round 1: 4–28 Feb 2022 · Round 2: 3 Mar – 7 Apr 2022
**Prizes:** cash for the top three Round 2 leaderboard teams, plus community contribution prizes for
activity that benefited the community (posts, notebooks, tutorials, forum answers).

## Introduction

Data for machine learning is not free — it has to be bought, and the cost has to be weighed against the
benefit. Three complications make that hard:

1. **Combinatorial value.** Observations complement or substitute for one another, so buying one group
   depends on what else you buy. In high dimensions the optimal bundle is computationally hard.
2. **Uneven quality.** Some data is noisy.
3. **Out-of-sample value.** Labels must be worth buying *before* you know the test distribution;
   distribution shift has to be anticipated.

## Problem statement

Multi-label image classification of painted metal sheets for production damage. Of the available
images, only a subset is labelled; with a limited budget you choose which unlabelled images to buy
labels for, to maximise prediction accuracy.

Each image has a 6-dimensional binary label over:

`scratch_small`, `scratch_large`, `dent_small`, `dent_large`, `stray_particle`, `discoloration`

## Competition phases

You submit code that runs through three phases:

| Phase | Access | What you do |
|---|---|---|
| Pre-training | 1,000 labelled images | Implement `pre_training_phase` (train/prepare anything you like) |
| Purchase | 10,000 unlabelled images, budget `budget`, time `time_available` | Implement `purchase_phase`: choose which images to label |
| Post-purchase training | combined labels | The organisers train an **EfficientNet-B4** for 10 epochs and evaluate on a held-out test set |
| Prediction | test set | `prediction_phase` interface — not used for scoring from Round 2, but still tested |

Timeouts in any budget/compute pair fail the evaluation.

## Dataset

| File | Contents |
|---|---|
| `training-v0.2-rc4.tar.gz` | 1,000 labelled images |
| `unlabelled-v0.2-rc4.tar.gz` | 10,000 images (labels only via `purchase_label`) |
| `validation-v0.2-rc4.tar.gz` | 3,000 images, labels for local validation only |
| `debug-v0.2-rc4.tar.gz` | 100 images for integration testing / starter kit |

The public dataset may not share the distribution of the private evaluation set.

## Evaluation

Primary metric: **macro-weighted F1** (accuracy and Hamming loss also tracked).

**Round 1:** single constraint pair — up to 3,000 labels, 3 h GPU runtime; 5,000 labelled, 10,000
unlabelled, 3,000 test.

**Round 2:** five budget/compute pairs, identical for everyone:

| Purchasing budget | Compute budget |
|---|---|
| 621 labels | 17 min |
| 621 labels | 51 min |
| 1,889 labels | 17 min |
| 1,889 labels | 51 min |
| 1,321 labels | 34 min |

Final rankings come from a **private leaderboard** on a differently sampled dataset, using a different
set of pairs drawn from [500, 2,000] labels and [15, 60] min. Participants select up to 3 submissions
for private-leaderboard evaluation; a submission's score is the mean across the pairs.

Runtime: `requirements.txt` supported; compute is 4 CPUs, 16 GB RAM, 1 NVIDIA T4.
