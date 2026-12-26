# Detect Text on Crossplots 2022 — OCR for Legacy Crossplot Images

**Competition:** [ThinkOnward / Shell Xeek — Detect Text on Crossplots](https://web.archive.org/web/20260712115315/https://thinkonward.com/app/c/challenges/text-on-crossplots)

**Series:** 2nd of 4 document-retrieval challenges (after *Identify and Extract Axes Values*)

**Scale:** 126 teams 

**Result:** 🥇 **1st place**

**Team:** SSODA Gembira (Leo C.)

## The task

Pull the plot title, x-axis label, x-axis unit, y-axis label and y-axis unit out of images of old
crossplots — different sizes, formats, noise and orientations, and some plots missing the text
entirely. A huge amount of reservoir knowledge is locked in these figures; the goal was to turn it
into a structured table.

**Metric:** Levenshtein distance against the answer key (final score = 90% accuracy + 10%
interpretability, judged on the top 10 submissions). Details: [challenge_overview.md](challenge_overview.md).

## Approach

![Workflow](code/assets/flow.png)

1. **Pre-process the image** — colour filtering to remove stains and enhance the plot grid, then Hough
   transform to detect grid lines and separate plot content from background.
2. **Handle orientation** — the pipeline runs OCR on both horizontal and vertical renderings of the
   plot so rotated scans still read correctly.
3. **OCR** — EasyOCR extracts raw text regions from the cleaned image.
4. **Normalise the text** — a fine-tuned **BART** seq2seq model (`bart-olisp-spelling-ennotokenv9legwnoisev4`,
   trained on noisy/misspelled oilfield text) corrects OCR spelling and maps the fragments onto the
   five target fields. `run_summarization.py` is the Hugging Face fine-tuning script used for that step.
5. **Score locally** with a weighted Levenshtein implementation (insertion/deletion/substitution)
   matching the organiser's metric.

## Contents

| Path | What it is |
|---|---|
| `README.md` | This entry |
| `challenge_overview.md` | Official problem statement and scoring |
| `code/assets/` | `tldr_solution.png`, `flow.png` (referenced by the submission notebook), Xeek logo |
| `code/detect-text-submission-nbv5.ipynb` | The submission notebook (v5) |
| `code/requirements.txt`, `code/other-requirements.txt` | PyTorch (CUDA 11.6) wheels and the rest of the environment |
| `code/pip_freeze.txt` | Full pinned environment snapshot (Python 3.7.6, Windows) |
| `code/run_summarization.py` | Hugging Face BART fine-tuning script (Apache-2.0, third-party) |
| `code/slb_lib/` | Schlumberger curve-mnemonic / unit dictionaries used to canonicalise axis labels |
| `LICENSE` | MIT-NC |

## Running it

```bash
pip install -r code/requirements.txt
pip install -r code/other-requirements.txt
# open code/detect-text-submission-nbv5.ipynb, set TEST_ROOT to the hold-out data, run all cells
```

