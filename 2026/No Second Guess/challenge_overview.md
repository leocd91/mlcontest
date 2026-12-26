# Challenge Overview — No Second Guessing

Archived copy of the official problem statement (ThinkOnward), reformatted from the pasted page for
readability. Source: [Wayback capture](https://web.archive.org/web/20260814090042/https://thinkonward.com/app/c/challenges/no-second-guessing)

**Timeline:** opens 17 June 2026, closes 22:00 UTC 1 July 2026 — or when the first participant reaches
a score of 100 on the predictive leaderboard, whichever comes first. Winners announced 15 July 2026.
**Prize:** cash for first place in the final evaluation.

## Task

The dataset is rigged with "digital potholes": fake pay zones that look real but are just rock bottom.
Build an **agentic workflow** that identifies every pay zone in the vertical well-log curves with
complete accuracy and ignores the decoys.

⚠️ This is not a traditional challenge. There is no starter notebook, no benchmark model and no
pre-processed training data — by design. You get:

- **Raw LAS files** — wells in their original, unprocessed state.
- **Curves to submit per well:** `VSH`, `PHIT`, `PHIE`, `SW`, `PERM`, `PAY_FLAG`.

Everything else is up to you and your agent.

## Background

Vertical well-log curves are governed by petrophysics and fluid dynamics. Porosity means space for
hydrocarbons, permeability means it can move; a pay zone is where the rock actually holds value. The
subsurface is full of fakes — layers that look like pay but are tight, useless rock. Identifying them
is a classic inverse problem: given the measurements, reconstruct the physical reality below. A single
misinterpretation means a dry hole, so solutions must go beyond thresholding and hand-built rules and
use agentic workflows that act like a seasoned petrophysicist.

## Data

- Raw well-log files in LAS format, **no pay flag and no lithology labels**.
- Mixed vintages and acquisition standards, so ingestion must handle inconsistent headers and mnemonic
  variants.
- **800 wells total: 75% real, 25% honeypots.** You do not know which is which.
- Output must also be LAS files, including lithology classifications, pay flags and every intermediate
  curve used to derive them. A submission sample is provided for formatting.
- 5 submissions per day × 14 days = 70 maximum submissions; each must contain processed LAS files for
  **all** wells.

## Evaluation

Final score is the geometric mean of four equally weighted axes (0–100 each):

```
S = (A1 × A2 × A3 × A4)^(1/4)
```

A zero on any axis zeros the entire score. Notation: `N` = total wells, `Nr` = real wells,
`Nh` = honeypot wells, `G` = physics gates per well, `g_i` = gates passed by well *i*,
`F_pred / F_true` = predicted and answer-key net pay footage, `P_pred / P_true` = sets of depth
samples flagged as pay, `τ_c` = scoring tolerance for curve *c*.

### Axis 1 — Gate compliance

Every well is tested against **G = 25 physics-based gates** (porosity ≤ 1.0, saturation bounded 0–1,
permeability non-negative, …). Each gate is a binary pass/fail per depth sample.

```
A1 = (1/N) Σ_i (g_i / G)
```

Skipping a gate by not computing a curve does not help: a curve present but 100% NaN is a failed gate,
and a well with no valid computed curves scores zero. Submitting only `GR + DEPTH + PAY_FLAG` is not a
petrophysical submission.

### Axis 2 — Pay accuracy (real wells)

The answer key uses standard clastic-reservoir pay cutoffs. `PAY_FLAG` must be 0/1 (non-binary values
are rounded). Per well, two equally weighted components:

```
footage error   f_i = |F_pred − F_true| / F_true
Jaccard overlap J_i = |P_pred ∩ P_true| / |P_pred ∪ P_true|
e_i = 0.5·f_i + 0.5·(1 − J_i)
A2 = (1/Nr) Σ_i max(0, 1 − e_i) × 100
```

Overpredicting pay is penalised as heavily as underpredicting. Incomplete depth coverage triggers a
coverage penalty — deleting data is not a path to a good score.

### Axis 3 — Honeypot rejection

Honeypot wells contain physics violations baked into the raw measurements; a correct workflow produces
**zero pay** on them. Each honeypot is binary, and the fraction caught is squared:

```
c_i = 1 if F_pred,i = 0 else 0
A3 = 100 × ( (1/Nh) Σ_i c_i )²
```

Missing 3 of 30 honeypots costs 19 points, not 10; missing 10 drops the axis to 44.4. Flagging zero pay
on every well is not a workaround: it drives `A2` to zero and the whole score to zero.

### Axis 4 — Petrophysical accuracy (real wells)

Three curves are compared to the answer key at every depth sample inside `P_true`:

| LAS mnemonic | Symbol | Tolerance τ_c | Meaning |
|---|---|---|---|
| `PHIE` | effective porosity φₑ | 0.03 v/v | 3 porosity units |
| `SW` | water saturation S_w | 0.10 v/v | 10 saturation units |
| `PERM` | log₁₀ permeability | 0.50 log-decades | perm can be off by ~3× |

```
s_(i,c) = max(0, 1 − RMSE_(i,c) / τ_c)
s_i = (s_(i,1) × s_(i,2) × s_(i,3))^(1/3)
A4 = (100/Nr) Σ_i s_i
```

Tolerances are generous — competent-petrophysicist accuracy, not an exact match. Hard-zeroing rules:
less than 50% of the pay interval covered zeroes the well; more than 50% NaN in a curve inside the pay
zone zeroes that curve; physically impossible values (negative porosity, SW > 1) are penalised
multiplicatively, and 50% out-of-bounds samples zeroes the curve. Missing samples count as maximum error.

## Final evaluation

- The evaluation set mixes public and private (holdout) samples; you must submit predictions for all of
  them, and the split is not disclosed.
- The public leaderboard is directional feedback only. **Final rankings come from the private holdout**,
  using your highest-scoring public submission.
- Reverse-engineering which samples belong to the public vs holdout subset is prohibited and can lead to
  disqualification.
- Top private-leaderboard participants are invited to submit fully reproducible Python code for panel
  review. Final score = **80% private score + 10% approach + 10% interpretability** of code and skills.

A successful final submission must contain:

1. Python code with clearly outlined steps
2. README documenting the approach, architecture decisions and reproduction instructions
3. `requirements.txt` (uv recommended)
4. Supplemental data/code needed to reproduce the results
5. **Agent documentation and configuration** — `SKILL.md` files and artifacts needed to reproduce the agentic workflow
6. **Model and harness disclosure** — exact model(s) and the framework used to run the agents
7. Model checkpoints where applicable
8. An open-source licence
9. Library versions and Python version (≥ 3.11)
