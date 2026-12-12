# Sepsis: early warning and treatment timing

Code for a thesis on sepsis in intensive care. One notebook, `sepsis_analysis.ipynb`, answers
four research questions and one sub-question:

| | Question | Data |
|---|---|---|
| RQ1 | Can an interpretable early-warning model match a black box and raise fewer false alarms? | MIMIC-IV |
| RQ2 | What does explanation quality look like at the level of a single alert? | MIMIC-IV |
| RQ3 | Does the causal effect of early versus delayed vasopressors vary across patients? | MIMIC-IV |
| RQ4 | Can that variation be estimated well enough to guide timing? | MIMIC-IV |
| Sub-question | Do nurses' and doctors' notes warn earlier than the numbers do? | MIMIC-III |
| External validation | Does the finding that measurement timing alone predicts the label hold elsewhere? | eICU-CRD |

This repository contains code only. It holds no patient data and no results.

## Data access

The notebook downloads what it needs from PhysioNet and asks for your PhysioNet username and
password in a hidden box when it runs. Nothing about the login is stored. You need, for each
database, credentialed PhysioNet access, the required human-subjects training, and a signed data
use agreement:

- MIMIC-IV 3.1: https://physionet.org/content/mimiciv/3.1/
- MIMIC-III 1.4: https://physionet.org/content/mimiciii/1.4/
- eICU-CRD 2.0: https://physionet.org/content/eicu-crd/2.0/

Do not share the `data` or `cache` folders the notebook creates, and do not commit a copy of the
notebook with its outputs: both can contain patient-level information covered by those agreements.

## Running it

The notebook is written for Google Colab with Google Drive.

1. Open `sepsis_analysis.ipynb` in Colab and choose a high-memory runtime.
2. In the settings cell, set `PROJECT_ROOT` if you want a folder other than
   `MyDrive/sepsis_thesis`.
3. Run Part 0. It mounts Drive, downloads the data (once) and loads the helpers.
4. Run the parts in order: variable screening, A, B, C, D, E, F.

A full run takes many hours and several sessions. Run Part 0 at the start of each session and
continue with the next part. Downloads, long table scans and long analyses are cached in
`cache/`, so a finished step is read back instead of repeated. Saved early warning results are
tied to a fingerprint of the prediction points and are recomputed if the points change. Set `RESUME = False` to force
recomputation.

Two sections need a GPU runtime and say so at their top: the sequence models in Part A and the
transformer models in Part C. A section cached on one runtime is read back on another.

| Part | Content |
|---|---|
| 0 | settings, environment, data download |
| Variable screening | which MIMIC-IV variables are usable |
| A | early warning: tuned models, calibration, ablations, bedside scores, sequence models, published methods, explanations, repeated and temporal splits |
| B | vasopressor timing: cohort, features, covariate selection, effect, heterogeneity, targeted policy, detection power with calibrated p-values, covariate sets, validation |
| C | clinical notes: cohort, text, bag-of-words models, transformer setups |
| D | external validation on eICU-CRD |
| E | clinical review pack |
| F | cohort tables, software versions, export |

## Outputs

```
sepsis_thesis/
    data/       the downloaded databases
    cache/      intermediate files, some patient-level; never share
    results/
        figures/    every figure, one named image each
        tables/     every results table as a LaTeX file
```

Part F zips `figures` and `tables` and downloads both. They hold aggregate results only.

## Reproducibility

Every setting is in the settings cell. Patient-level splits are fixed by hashing the patient
identifier. Part F writes `results/requirements_used.txt` with the exact package versions of the
session that produced the results.

## Licence

MIT. See `LICENSE`.
