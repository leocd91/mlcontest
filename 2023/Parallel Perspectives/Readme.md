# Parallel Perspectives 2023 — Unscrambling Seismic Traces

**Competition:** [Onward — Parallel Perspectives](https://web.archive.org/web/20260814092017/https://thinkonward.com/app/c/challenges/parallel-perspectives) (part 2 of the Encoded Reality series)

**Timeline:** 13 Dec 2023 – 15 Mar 2024

**Result:** Got into final submission phase, but not in the big 3, forgot what rank I got.

**Author:** Leo Dinendra

> Ideas from this entry were carried forward into *Unbreak my Seismic* (2024), where the same
> pairwise-correlation approach won 2nd place.

## The task

2D seismic lines are scrambled as shuffled 1D vertical trace columns. Recover the original trace order.
Scoring is NCC similarity with a local-difference penalty (`w0 = 1`, `w1 = 0.1`), trimmed-mean
aggregated. Full statement: [challenge_overview.md](challenge_overview.md).

## Approach

1. **Pairwise Pearson correlation** between all traces of a slice gives a strong signal about which
   traces were adjacent in the original line.
2. **Corner/edge detection.** A trace at the corner of the line has only *one* strongly correlated
   neighbour; an interior trace has *two*, and the gap between its top two correlation scores is small.
   These differences are the discriminative features.
3. **Feature table per trace:** `delta_db1` (datum trace vs its 1st-best correlation), `delta_db2`
   (vs its 2nd-best), `delta_b1b2` (between the 1st- and 2nd-best traces); label `edge = 1` if the trace
   is at a corner. `idkey`, `tracenum`, `solution` are identifiers only.
4. **Model:** `ExtraTreesClassifier` (50 trees), `GroupShuffleSplit` grouped by `idkey`, seed 83355.
   On the held-out split: **accuracy 0.999, precision 0.831 — corner traces
   are a small minority class, so recall is the limiting factor.
5. **Reconstruction:** take the highest-probability edge trace per slice as the anchor, then greedily
   attach each remaining trace by its largest pairwise Pearson correlation. Constant-amplitude
   anomaly/padding traces cannot be placed reliably, so they are appended at the end of the slice.
6. Output `submission.json`.

**Scale:** 620 training slices, 250 test keys. CPU-only, runs in a few minutes after the datasets are
built.

## Contents

| Path | What it is |
|---|---|
| `Final_Submission_Leo_v1.ipynb` | End-to-end notebook: exploration → dataset building → training → prediction → reconstruction → submission |
| `requirements.txt` | NumPy, matplotlib, tqdm, pandas, scikit-learn |
| `challenge_overview.md` | Archived problem statement, metric and rules |
| `assets/` | Figures extracted from the notebook |
| `LICENSE` | MIT + No Capture (full text at repo root) |

## How to run

```bash
pip install -r requirements.txt
```

1. Put the training file `train.json` in the same folder as the notebook.
2. Put the hold-out test file next to it and set `test_file` in **Part 0 — Getting Ready**
   (default: `test_traces_250.json`).
3. Run all cells — `submission.json` is generated at the end.

Optional: create an `outputpic/` folder and uncomment line 37 of *Part 4 — Prediction & Submission
(Reconstruction)* to render the restored slices as images.
