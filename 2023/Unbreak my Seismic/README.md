# Unbreak my Seismic 2024 — Seismic Patch Reassembly

**Competition:** [ThinkOnward — Unbreak my Seismic](https://web.archive.org/web/20260814094019/https://thinkonward.com/app/c/challenges/unbreak-my-seismic) (part 3 of the Encoded Reality seismic series)

**Result:** 🥈 2nd place 

**Timeline:** 20 Dec 2023 – 22 Mar 2024

**Author:** Leo Dinendra

## The task

2D seismic lines are cut into offset rectangular patches, scrambled along the line and sometimes
rotated 180°. Rebuild each line in the correct order and submit a JSON file with the patch ordering.
Scoring is NCC similarity with a local-difference penalty (`W0 = 1`, `W1 = 0.1`), aggregated as a
trimmed mean. Full statement: [challenge_overview.md](challenge_overview.md).

## Approach

This solution is deliberately **CPU-only** — at the time I was abroad doing a master's degree with
no GPU available, so the pipeline had to run on a laptop-class machine.

1. **Pairwise trace comparison.** For every candidate patch pair, the adjoining edge traces are slid
   against each other (Numba-JIT) and scored with three independent measures: Pearson correlation,
   mean squared error, normalized MSE, and the implied gap position.
2. **Why one metric is not enough.** MSE finds the smallest difference even when the signal shape is
   wrong; Pearson captures shape but breaks down when amplitudes differ. A **majority vote** across the
   three metrics picks the gap, falling back to the nearest candidate when they disagree.
3. **Let ML decide the uncertain cases.** Because the scores fluctuate as the gap grows, neighbour
   prediction is learned rather than thresholded. A training table is built from 10 seismic keys
   (using all keys gave no improvement and took far too long) with features `abs_gap`, `min_mse`,
   `max_pearson`, `max_nmse` and a label of whether the two patches are true neighbours.
4. **Model:** `RandomForestClassifier`, `GroupShuffleSplit` grouped by seismic key, seed 83355 →
   **F1 ≈ 0.96** on the held-out split despite heavy class imbalance.
5. **Reconstruction.** Pick an anchor patch, find candidate neighbours, rank them by the average of
   Pearson correlation, normalized MSE and normalized predicted gap, then emit final coordinates and
   write `submission.json`.

**Runtime:** ~9 hours on an i7-12700H / 32 GB RAM — about 90% of it spent transforming the 100 keys of
the test set.

## Contents

| Path | What it is |
|---|---|
| `Final_Submission_Leo_v4.ipynb` | Single end-to-end notebook: exploration → dataset building → training → prediction → reconstruction → submission |
| `requirements.txt` | Pinned dependencies (NumPy, pandas, scikit-learn, SciPy, Numba, ijson) |
| `challenge_overview.md` | Archived problem statement, metric and rules |
| `assets/` | Figures extracted from the notebook |
| `LICENSE` | MIT + No Capture (full text at repo root) |

## How to run

```bash
pip install -r requirements.txt
```

1. Put the training file `train.json` in the same folder as the notebook.
2. Put the hold-out test file next to it and set `test_file` in **Part 0 — Getting Ready**
   (default: `test_patches.json`).
3. Run all cells. `submission.json` is generated at the end.

Intermediate artifacts written by the run: `train_unbreak_dataset.csv`, `testdf_raw/`, `testdf_predicted/`.

Optional: to render reconstructed images, create a `constructed_image/` folder and uncomment line 38 of
*Part 4 — Prediction & Reconstruction* before running.
