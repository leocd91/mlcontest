# Challenge Overview — Seismic Facies Identification Challenge

Archived copy of the official problem statement (AIcrowd / SEAM AI), reformatted for readability.

**Organiser:** SEAM AI, on AIcrowd
**Rounds:** Round 1: 14 Sep – 27 Oct 2020 · Round 2: 18 Nov – 15 Dec 2020 · Round 3: 25 Jan – 8 Mar 2021 · Round 4: 20 Sep – 20 Nov 2021
**Prizes:** Round 1 — drones for the top four leaderboard teams and the top four community contributions.
Round 2 — cash for the top three. Round 3 (community round) — eight Oculus Quest 2 headsets for the top eight
contributions. Round 4 — Oculus Quest 2 headsets for the top three on the leaderboard and the top three
community contributions.

## Task

Create a machine-learning algorithm that, from the raw 3D seismic image, reproduces an expert's
pixel-by-pixel facies identification.

Seismic images are built by sending sound waves into the ground and recording the returning echoes; the
interfaces between rocks with different properties show up as reflectors. A typical 3D seismic volume
covers ~25 × 25 km horizontally and ~10 km in depth, with each voxel representing roughly 25 × 25 m
horizontally and 10 m in depth — on the order of a billion pixels. Classifying such a volume by hand takes
hundreds of work-hours of geologist time.

**Facies** are regions of rock with similar composition deposited in a common environment — for example a
deltaic fan of sand, silt and mud; coarse sand in a meandering river channel; or fine-grained sediment in a
shallow lakebed. Six such facies are labelled in this challenge.

## Data

The competition volume comes from the public-domain **Parihaka** seismic survey in the Taranaki Basin,
offshore northwest New Zealand, interpreted by expert geologists.

| File | Contents |
|---|---|
| `data_train.npz` | 1006 × 782 × 590 float array, ordered (Z, X, Y) |
| `labels_train.npz` | Same shape, integers 1–6 |
| `data_test_1.npz` | Round 1 test: 1006 × 782 × 251, borders the training volume to the north |
| `data_test_2.npz` | Round 2 test: 1006 × 334 × 841, borders the training volume to the east |
| `sample_submission_*.npz` | Format examples |

### The six facies

| Label | Facies | Description |
|---|---|---|
| 1 | Basement / Other | Low S/N, few internal reflections, may contain volcanics |
| 2 | Slope Mudstone A | Slope to basin-floor mudstones; high-amplitude upper and lower boundaries, low-amplitude continuous/semi-continuous internal reflectors |
| 3 | Mass Transport Deposit | Mix of chaotic facies and low-amplitude parallel reflections |
| 4 | Slope Mudstone B | Slope to basin-floor mudstones and sandstones; high-amplitude parallel reflectors, low-continuity scour surfaces |
| 5 | Slope Valley | High-amplitude incised channels/valleys, relatively low relief |
| 6 | Submarine Canyon System | U-shaped erosional base with high local relief; low-amplitude internal fill of parallel inclined surfaces and chaotic disrupted reflectors; mostly deformed slope mudstone with isolated sinuous sand-filled channels near the basal surface |

## Submission

A numpy array of labels 1–6 for every pixel of the test cube, saved as an `.npz` with key `prediction`.
5 submissions per day.

## Evaluation

F1 score and accuracy are the primary metrics. During a round, the leaderboard is computed on 60% of the
test data; at the end it is recomputed on the whole test set. In Round 2, classes 5 and 6 carry **20× the
weight** of the other classes.
