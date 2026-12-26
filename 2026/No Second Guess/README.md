# No Second Guessing 2026 — Agentic Petrophysics from Raw Well Logs

**Competition:** [ThinkOnward — No Second Guessing](https://web.archive.org/web/20260814090042/https://thinkonward.com/app/c/challenges/no-second-guessing)

**Timeline:** 17 Jun – 1 Jul 2026 (closes early if anyone reaches 100 on the predictive leaderboard), winners announced 15 Jul 2026

**Result:** 🥇 **Winner** — cash prize ([announcement](https://lnkd.in/p/gv_FDsnd)); best public leaderboard score **38.63**

**Team:** Leo Dinendra (PGEO_GNS)

## The task

Build an **agentic workflow** that ingests raw, unconditioned LAS well logs and produces a complete
petrophysical suite — `VSH`, `PHIT`, `PHIE`, `SW`, `PERM`, `PAY_FLAG` — for every well.

The dataset is booby-trapped: **800 wells, 75% real and 25% honeypots** with physics violations baked
into the measurements so they *look* like pay zones but are rock bottom. There is no starter notebook,
no benchmark model and no pre-processed training data — the headers are obfuscated, so the signal has
to come from the curves themselves.

**Scoring:** geometric mean of four axes (0–100 each), so a zero on any axis zeros the whole score:

| Axis | What it measures |
|---|---|
| 1. Gate compliance | 25 physics-based gates per well (bounded porosity, saturation, non-negative permeability…) |
| 2. Pay accuracy | Net pay footage error (50%) + Jaccard overlap of flagged depths (50%) on real wells |
| 3. Honeypot rejection | Binary per honeypot, **squared** penalty — missing 3 of 30 costs 19 points, not 10 |
| 4. Petrophysical accuracy | RMSE vs answer key inside the pay interval: PHIE τ 0.03, SW τ 0.10, log₁₀ PERM τ 0.50 |

Final evaluation = 80% private (holdout) score + 10% approach + 10% interpretability of code and skills.
Python ≥ 3.11, open-source licence required.

## Approach

A **two-pass, deterministic pipeline** (seeded models, no randomness in the outputs):

**Pass 1 — conditioning and physics (per well)**
1. Ingest and normalise the LAS: 219 mnemonics mapped to 9 canonical curves (PWLS-aligned), alias/unit/null handling.
2. Gap-fill without dropping any depth row (documented in a conditioning report).
3. `VSH` from linear gamma-ray with P5/P95 endpoints — linear beat Clavier's exponential form, which systematically undershot the answer key.
4. `PHIT` density-first hierarchy (density → neutron → sonic), `PHIE = PHIT × (1 − VSH)`.
5. `SW` from Archie (a = m = n = 2), with `Rw` taken as the P10 of apparent water resistivity in clean conductive zones — P10 avoids clay-bound samples while staying robust.
6. `PERM` from Timur–Cocconi, coefficients calibrated on Volve core data (Coates was tried and lost).
7. Rule-based honeypot score and a preliminary `PAY_FLAG`.

**Pass 2 — unsupervised decoy ranking**
- 153 features per well → Isolation Forest (200 trees) → keep candidates above the P65 anomaly threshold.
- A depth-8 decision tree of seven conjunctive rules (anomaly score, porosity residual, SP NaN fraction, PEF range) separates real from decoy.
- Surviving wells keep "ConfPlus" pay (`VSH ≤ 0.35`, `PHIE ≥ 0.08`, `SW ≤ 0.50`, `PERM ≥ −2.0`, minimum bed thickness 10 samples); the flagged honeypots are zeroed.

**Agent orchestration:** an opencode-based workflow — a `no-second-guess` primary agent delegating to
five subagents (ingest, petrophysics, honeypot detection, validation, pipeline orchestrator) plus a
`petropy` reference skill for the physics.

## Results

- **Best public score: 38.63** — 86 pay wells (82 from the confident rule set + 4 from deep-consensus review).
- Experiment progression (from the report): 32.09 → 33.05 rule-based → **37.06 from a zero-pay honeypot diagnostic** → 37.30 / 37.83 / 37.93 as the unsupervised ranking tightened → 38.18 → 38.61 → 38.63. Broad pay-flagging (34.33) actively hurt.
- Leaderboard score deltas were used as weak labels for 96 pay wells (33 inferred real, 63 inferred honeypot); gradient boosting on 105 labelled wells reached CV AUC ≈ 0.925.
- **External validation** on Volve well `15_9-F-1C` (8,445 samples, 99.7% coverage): R² — VSH 0.479, PHIT 0.717, PHIE 0.895, SW 0.445, PERM 0.780.
- Honeypot signatures found in the raw curves: GR mean 96.8 vs 62.0 for real wells, clipped RHOB = 1.5 / RT = 20,000 / NPHI = 0.6, flat SW.

## Contents

| Path | What it is |
|---|---|
| `README.md` | This entry |
| `challenge_overview.md` | Official problem statement, data description and scoring |
| `solution_report.md` | Full write-up: architecture, experiments, results, reproduction notes |
| `assets/` | Figures used in the report (anomaly distribution, PCA scatter, Volve comparison, progress, agent screenshots) |

