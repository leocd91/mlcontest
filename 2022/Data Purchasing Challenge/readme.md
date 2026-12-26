# Data Purchasing Challenge 2022 — Active Learning with a Label Budget

**Competition:** [AIcrowd — Data Purchasing Challenge 2022](https://www.aicrowd.com/challenges/aicrowd-data-purchasing-challenge-2022)

**Organisers:** ZEW – Leibniz Centre for European Economic Research

**Timeline:** Round 1: 4–28 Feb 2022 · Round 2: 3 Mar – 7 Apr 2022

**Scale:** 410 participants, 16 teams, 2,203 submissions (50+ countries)

**Result:** 🏅 **Community Contribution Prize winner** (handle `leocd`) · ~12th on the final Round 2 public leaderboard, best public F1 ≈ 0.880

## The task

Multi-label classification of painted metal sheets into 6 defect classes — but labels must be *bought*.
From 10,000 unlabelled images you may purchase only 500–2,000 labels (Round 2), so the real problem is
choosing **which** labels to buy. Training itself was fixed by the organisers (EfficientNet-B4, 10
epochs), so strategy mattered more than architecture.

**Metric:** macro-weighted **F1**, averaged over five budget/compute constraint pairs, scored on a
private leaderboard drawn from a different distribution. Full statement: [challenge_overview.md](challenge_overview.md).

## What I did

**1. Detecting noisy labels from the pixels themselves** — the notebook that won the prize
(`code/simple-way-to-detect-noisy-label-with-opencv.ipynb`).

Round 2 labels were noisy and imbalanced. Using OpenCV only: sharpen → edge filter → the maximum
"sharp" value cleanly separates scratch defects from the paint background, and contour area/length give
extra features. Calibrated on the clean Round 1 labels, then applied to Round 2 unlabelled images, the
distribution suggested **more than 10% of images were mislabelled** (false negatives for scratch) —
enough to question the label oracle itself.

**2. Active-learning purchase strategies** (`code/ways-to-select-which-data-to-purchase-episode-1.ipynb`)

Implemented and compared against random on the challenge data:

| Method | Score change vs random |
|---|---|
| LeastConfidence | +2.33% |
| K-means sampling | +1.29% |
| BALD | +0.28% |
| Random | baseline |
| MarginSampling | −0.59% |

Backed by a survey of the active-learning literature (set-based / sequential acquisition, uncertainty
sampling).

**3. Baseline experiment grid** (`code/lb-0-880-my-experiment-results-baseline-too-i-guess.ipynb`)

EfficientNet-B1, raw images, 20 epochs, Adam — sweeping augmentation × pretrained weights × purchase
method. Conclusions: pretrained weights help, augmentation helps, and smart label purchase beats
random.

**4. Supporting exploration** (`code/exploration-body-paint-color-dominance-image-transforms.ipynb`)

Dominant body-paint colour extraction (with glare/shadow filtering) and a battery of transforms —
Laplacian, Sobel, sharpen, dilate, closing, gradient, Canny — to make defects visible.

## Contents

| Path | What it is |
|---|---|
| `README.md` | This entry |
| `challenge_overview.md` | Official problem statement, phases, dataset, scoring |
| `code/` | The four notebooks (Colab-era showcase notebooks) |
| `LICENSE` | MIT-NC |

