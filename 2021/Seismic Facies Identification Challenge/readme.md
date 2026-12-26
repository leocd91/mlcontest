# Seismic Facies Identification Challenge 2021 — 3D Facies Segmentation

**Competition:** [AIcrowd — Seismic Facies Identification Challenge](https://www.aicrowd.com/challenges/seismic-facies-identification-challenge), organised by SEAM AI

**Rounds:** Round 1: 14 Sep – 27 Oct 2020 · Round 2: 18 Nov – 15 Dec 2020 · Round 3: 25 Jan – 8 Mar 2021 (community contribution round) · Round 4: 20 Sep – 20 Nov 2021

**Scale:** 1,056 participants, 1,623 submissions

**Result:** 🏅 **Community Contribution Prize**, under the handle `leocd`. Prize: hardware (drone and Oculus VR headset).

**Author:** Leo Dinendra

## The task

Pixel-level, multi-class segmentation of a 3D seismic volume into **6 geologic facies**, scored with
weighted F1 (Round 2 weighted classes 5 and 6 twenty times more than the rest; Round 4 required F1 > 0.857 to
be leaderboard-eligible). The training cube is 1006 × 782 × 590 from the public-domain **Parihaka** survey in
the Taranaki Basin, offshore New Zealand; test cubes border it to the north and east.

Full statement and the six facies definitions: [challenge_overview.md](challenge_overview.md).

## Approach

**1. Seismic attributes as extra input features** — the contribution that won the prize
(`SEAM_Facies_Challenge_Explainer_Leo.ipynb`)

Human facies interpretation is subjective, especially where signal-to-noise is low. Instead of feeding the
raw amplitude cube, derive attributes that make the boundaries explicit:

- **GLCM** (Gray-Level Co-Occurrence Matrix, fast implementation) — texture/co-occurrence statistics of
  neighbouring greyscale values.
- **RMS** — root-mean-square amplitude in a window; good for stratigraphic events and reservoir properties.
- **MPA** — maximum peak amplitude within the window.

**2. End-to-end explainer** (`Final_Explainer_Seismic_Facies_Identification_Challenge_Leo_V2.ipynb`)

- Amplitude processing: **gain + RMS** beat quantile scaling in the experiments; the processed cube can also
  be added as an extra channel.
- **Model:** PSPNet (`segmentation-models-pytorch`) with an **EfficientNet-B3** encoder, trained from
  scratch — pretrained ImageNet weights scored *worse* on this data.
- Adam + cross-entropy, Albumentations augmentation (flip, rotate, scale, elastic transform, noise) to
  counter the severe class imbalance.
- Careful test-split selection: picking a test region that contains no class-5 samples inflates the score —
  the notebook shows why the split region matters.
- Inference by tile prediction: resize slices to 320 × 640, predict inline by inline, write the `.npz`
  submission. Further reading cited in the notebook: Hann-window tiling (Pielawski et al., PLOS ONE 2022)
  to reduce patch edge effects.

## Figures

| Figure | What it shows |
|---|---|
| ![label distribution](assets/label_distribution_rescaled.png) | Facies class distribution in the training cube — heavily imbalanced |
| ![region with class 5](assets/label5_region_selection.png) | Choosing a test region that actually contains class 5 |
| ![bad split](assets/label5_missing_test_split.png) | What a careless split drops: no class-5 samples at all |

## Contents

| Path | What it is |
|---|---|
| `README.md` | This entry |
| `challenge_overview.md` | Official problem statement, data, scoring, rounds |
| `SEAM_Facies_Challenge_Explainer_Leo.ipynb` | Attributes explainer (GLCM, RMS, MPA) |
| `Final_Explainer_Seismic_Facies_Identification_Challenge_Leo_V2.ipynb` | Full PSPNet training + submission explainer |
| `assets/` | Figures extracted from the notebooks |
| `LICENSE` | MIT + No Capture (full text at repo root) |
