# Image Impeccable 2024 — Seismic Volume Denoising

**Competition:** [ThinkOnward — Image Impeccable: Journey to Clarity](https://web.archive.org/web/20260814092544/https://thinkonward.com/app/c/challenges/image-impeccable) (Computer Vision)

**Result:** 🥉 3rd place + Honorable Mention

**Scale:** 241 teams · ran 26 Jun – 18 Oct 2024

**Author:** Leo Dinendra

## The task

Denoise 3D seismic volumes. 250 noisy/target pairs are provided as NumPy arrays of shape
`(1259, 300, 300)`; the submission is six 2D slices per test volume, scored with **mean SSIM**
(`scikit-image`), min/max dropped. Final judging re-ran the code on an AWS SageMaker `g5.12xlarge`
with a 24-hour inference budget. Full problem statement: [challenge_overview.md](challenge_overview.md).

## Approach

1. **Data inspection first.** Nine volume pairs with mismatched seismic/label files were identified and
   excluded. Axes of inconsistently ordered volumes were re-oriented to `(1259, 300, 300)`.
2. **Anchor-based normalisation.** Plain min-max scaling is unsafe because the extremes may be noise,
   so values are scaled against anchors instead.
3. **Noise characterisation via FFT.** Two noise types show up: high-frequency random noise and
   low/mid-frequency coherent noise that overlaps the clean signal band.
4. **Seismic stacking (domain knowledge).** Following conventional seismic processing, four cube
   variants are stacked to raise SNR before the model sees anything. Slices are taken every 10
   inline/crossline plus diagonals; augmentation is applied in the training pipeline.
5. **Model:** UNet (`segmentation-models-pytorch`) with a **ResNet34 encoder trained from scratch**
   (`encoder_weights=None`), encoder depth 4, channels 128/64/32/16, batch-norm in the decoder and
   **scSE attention**. Data augmentation experiments (rotation/zoom, frequency-domain transforms,
   seismic attributes) were tried; plain normalised 2D slices with horizontal flipping worked best.
6. **Training:** Adam, lr 1e-3 with Cosine Annealing to 1e-6, combined **MSE + SSIM** loss (SSIM alone
   optimises poorly), 30 epochs, batch 4, seed 83355, split by volume so slices from the same volume
   never leak between train and validation.
7. **Inference:** predictions are masked with a `0.008` threshold so only the section below the water
   column is predicted, then packaged with ThinkOnward's submission generator.

**Validation SSIM ≈ 0.9965** (3441 training / 186 validation slices, ~22 min per epoch).

## Contents

| Path | What it is |
|---|---|
| `1_Data_Exploration_Analysis_Preparation_V3.ipynb` | Exploration, normalisation, stacking, preprocessing → writes `training_data_processed/` |
| `2_Training.ipynb` | Trains the UNet from scratch → checkpoints in `checkpoint/` |
| `3_Test_Prediction.ipynb` | Inference on hold-out volumes + `.npz` submission generation |
| `requirements.txt` | Pinned dependencies (PyTorch 2.3.0+cu118, smp 0.3.3, torchmetrics, scikit-image) |
| `challenge_overview.md` | Archived problem statement, rules, metric, prizes |
| `assets/` | Figures extracted from the exploration notebook |
| `LICENSE` | MIT + No Capture (full text at repo root) |

## Figures

| Figure | What it shows |
|---|---|
| ![noise and frequency analysis](assets/noise_and_frequency_analysis.jpg) | Stacking prediction to supress noise |
| ![preprocessing slices](assets/preprocessing_slices.jpg) | Stacking and slice selection (every 10 inline/crossline plus diagonals) before training |

## How to run

```bash
pip install -r requirements.txt          # Python >= 3.9, CUDA 11.8 wheels
```

1. Put the training dataset in `./image-impeccable-train-data` and run
   `1_Data_Exploration_Analysis_Preparation_V3.ipynb` (writes `./training_data_processed`).
2. Run `2_Training.ipynb` — checkpoints are saved to `./checkpoint/`.
3. Put the hold-out test volumes in `./test_data/`, set `checkpoint_path` to
   `./checkpoint/unet_checkpoint_best.pth`, and run `3_Test_Prediction.ipynb`.
   The submission lands in `./submission_files/` (e.g. `Final_Submission_Leo.npz`).

Optional: uncomment the reconstruction cells to render solution images.

**Hardware:** experiments ran on a machine with 32 GB RAM and a 6 GB VRAM GPU; training took roughly
11 hours for 30 epochs.

