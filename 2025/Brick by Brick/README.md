# Brick by Brick 2024 — IoT Building Metadata Classification

**Competition:** [AIcrowd — Brick by Brick 2024](https://www.aicrowd.com/challenges/brick-by-brick-2024), organised by UNSW Sydney

**Result:** 🥉 3rd place

**Scale:** 313+ participants, 40+ countries, 1,870+ submissions

**Team:** NaiveBaes — Haokai Zhao, Jonas Macken, Leo Dinendra, Ruiyuan Yang, Yaqing He

## The task

Classify the metadata labels of sensors in smart buildings from raw time-series signals. It is a
hierarchical multi-label problem: each sensor sample carries a chain of labels (building → system →
sub-class), and the metric is macro F1 over the label combinations.

## Our approach

- **Feature engineering** on statistical, temporal and spectral domains via [TSFEL](https://github.com/fraunhoferportugal/tsfel).
- **Hierarchical label decomposition** — the multi-label task is split into **five tiers** of multi-class
  classification, so label dependencies are exploited: predictions from higher tiers feed the lower tiers.
- **Data augmentation** of the training set (~28×) and of the test set (2–3×).
- **Ensemble of Random Forest + XGBoost**, trained with K-fold cross-validation and combined by
  **soft voting** to balance precision and recall.
- Full pipeline runs in **~2.3 h** on an i7-12700H / 32 GB RAM / GTX 1060 (6 GB VRAM), needing ~100 GB disk.

> Note: post-competition we found one augmentation set was missed, so 27× (not 28×) training sets were
> actually used. See *Fixes* in the solution README.

## Contents

| Path | What it is |
|---|---|
| `solution_naivebaes/` | Full solution code: data download, feature extraction, tiered training, ensemble inference |
| `solution_naivebaes/README.md` | Detailed setup / usage documentation (how to run end-to-end) |
| `naivebaes_writeup.pdf` | Team solution write-up (the "3NaiveBaes" PDF from the competition) |

## Key links

- [Challenge page](https://www.aicrowd.com/challenges/brick-by-brick-2024)
- [Winners announcement](https://www.aicrowd.com/challenges/brick-by-brick-2024/winners)
- [Winner solutions discussion](https://discourse.aicrowd.com/t/brick-by-brick-challenge-2024-winner-announcement-their-solutions/16878)
- [Dataset (Figshare)](https://figshare.com/articles/dataset/_AIcrowd_Brick_by_Brick_2024_dataset/28720391)
- [Challenge summary & resources (organiser repo)](https://github.com/cruiseresearchgroup/DIEF_BTS/tree/main/competition1)
