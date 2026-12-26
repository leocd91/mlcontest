# Challenge Overview — Image Impeccable: Journey to Clarity

Archived copy of the official problem statement (ThinkOnward Challenges), kept as reference.
Source: [Wayback capture](https://web.archive.org/web/20260814092544/https://thinkonward.com/app/c/challenges/image-impeccable)

**Category:** Computer Vision · **Teams:** 241
**Opened:** 26 June 2024 · **Closed:** 22:00 UTC 18 Oct 2024 · **Winners announced:** 22 Nov 2024

## Task

Given a series of 3D seismic volumes that need denoising, build a model that can intake a seismic
volume and denoise it accurately and efficiently.

## Background

At first glance a seismic line looks chaotic, but a trained eye finds features produced by how the
data was collected, the geology, and the processing methods. Seismic data rarely captures a perfect
image of the subsurface: some features are obliterated by noise from acquisition, processing and the
geology itself — like looking into a pool full of surface noise before making a daring escape. Only
after filtering the noise do the features become clear.

General trends in the data (see Figure 1 of the original page):

- A dull area on top of the line = the water column (mostly offshore locations).
- Higher-frequency reflections are more common in the upper part; lower frequencies lower down.
- Alternating black/white layers = density changes in the rock, like a medical ultrasound image.
- Salt appears as a bright reflection followed by a dull, low-texture gray region.
- Noise often appears as sub-horizontal alternating black/white lines and "smiles" where noise waves intersect.

## Data

- 500 paired synthetic seismic datasets: 250 noisy volumes + 250 target denoised volumes.
- Delivered as NumPy arrays of shape `(300, 300, 1259)`.
- Free to use any inline or cross-line slices from the volumes for training.
- Dataset license: **CC BY 4.0** (Image Impeccable: Journey to Clarity Data by Think Onward).

## Evaluation

Submissions contain six 2D arrays taken from each 3D test volume. The leaderboard metric is the
`scikit-image` implementation of the **Structural Similarity Index (SSIM)**: 1 = identical, 0 = completely
dissimilar. Similarity is computed for all predictions; the minimum and maximum values are dropped and
the **mean SSIM** across predictions is the final score.

## Final evaluation

Top leaderboard submissions are invited to submit fully reproducible Python code for panel review.

- Judges run the algorithm on up to an AWS SageMaker `g5.12xlarge`; inference must finish within 24 h.
- SSIM on an unseen hold-out dataset = **95%** of the final score.
- Interpretability of the notebook (documentation, docstrings, markdown, clear variables, Python style) = **5%**.

A successful final submission must include:

1. Jupyter notebook(s) outlining the pipeline
2. `requirements.txt` with instructions to run training and inference
3. Supplemental data/code needed to reproduce results
4. Model checkpoints used
5. An open-source software license
6. Library versions and Python version (>= 3.9)

## Prizes

Cash prizes for 1st, 2nd and 3rd place in the final evaluation, plus two honorable mentions for
submissions with novel approaches.

**Result:** Leo Dinendra — **3rd place + Honorable Mention**.
