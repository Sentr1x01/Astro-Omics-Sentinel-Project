# AstroOmics Sentinel

A cross-species analysis of how spaceflight alters gene expression, and of how far that alteration can be predicted from the transcriptome.

[![Dashboard](dashboard.gif)](https://youtu.be/kHq2DnDiWSw)

**▶ [Full dashboard walkthrough — 3:42](https://youtu.be/kHq2DnDiWSw)**

---

## Overview

AstroOmics Sentinel examines spaceflight transcriptomics across two species. The rodent side covers 150 mice flown on the ISS, measured across four tissues. The human side covers 28 samples from four astronauts, spanning a panel of 1,090 clinical and molecular measurements.

Three questions drive the analysis: whether spaceflight exposure can be recovered from gene expression at all, whether the response is consistent between tissues, and whether the biomarkers that shift in astronauts correspond to genes that shift in mice.

## Problem

Spaceflight datasets are small and expensive to produce, so analyses tend to pool whatever is available — across tissues, across studies, sometimes across species — on the assumption that the underlying response is shared. Where that assumption fails, pooling does not merely add noise. It can suppress a signal that is genuinely present in part of the data.

Whether the assumption holds across tissues is answerable with what NASA has released, and that is where this analysis begins.

## Approach

Mission duration in days serves as the regression target, predicted from gene expression. Every model is fitted twice, once per tissue and once on the pooled data, which makes the cost of pooling measurable rather than assumed.

A single regression can mislead, so the tissue result is then put to three methods resting on different assumptions:

- **Clustering** of gene response types within muscle
- **Anomaly detection** across individual mice
- **Co-expression network analysis** over the genes carrying the signal

Each was run separately, and none was tuned against the others. Convergence between them is treated as corroboration; divergence would have been informative in its own right.

## Results

### Tissue dependence

Rodent regression, per tissue:

| Tissue | Samples | R² | MAE |
|---|---|---|---|
| Muscle | 36 | **0.78** | 7.01 |
| Mammary gland | 43 | **0.71** | 6.51 |
| Spleen | 20 | 0.37 | 9.31 |
| Brain | 45 | −0.15 | 19.42 |

Muscle and mammary gland carry a clear signal. Spleen is weak. Brain falls below zero, meaning the model performs worse than predicting the sample mean, on the largest of the four sample sets.

Pooled across all tissues, the best model reaches R² 0.16 (random forest), with XGBoost at 0.06 and ridge regression at −0.05. The per-tissue figures above are not a refinement of that result; they are its explanation. Two tissues carry the signal and two dilute it, so the pooled estimate understates both.

The three corroborating methods are consistent with this. Clustering within muscle separates genes into response types matching the regression, anomaly detection flags individual mice rather than whole tissues, and the co-expression network shows structure among the muscle signature genes.

### Human biomarker panel

On the astronaut data, ridge regression reaches R² 0.75 (MAE 1.32) against 0.59 (MAE 1.62) for random forest — a case in which the simpler and more interpretable model performs better.

### Cross-species comparison

The direct marker-level comparison, mapping astronaut biomarkers onto mouse orthologs, has not produced a correspondence that can be reported. The ortholog mapping is under verification and no conclusion is drawn from it here.

## Dashboard

An eighteen-page application covering mission overview, dataset provenance, data exploration, per-astronaut analysis, a duration-based risk simulator, method explainers for regression, clustering and anomaly detection, the rodent cross-species analysis, a muscle tissue explorer, gene biology and co-expression network views, a triangulated confidence score, ortholog mapping, a Mars mission projector and model performance.

The Mars projector extends the observed response curve from the 0–42 day missions in the data to 200, 400, 600 and 900 days. This extrapolates well beyond the observed range and is presented as illustrative.

## Data

Ten studies from the [NASA Open Science Data Repository](https://osdr.nasa.gov/): OSD-99, OSD-104, OSD-105, OSD-173, OSD-420, OSD-511, OSD-569, OSD-571, OSD-575 and OSD-656, together with their GLDS equivalents.

The rodent data covers 150 mice across four tissues, with approximately 20,700 genes measured per sample. The human data is a panel of 1,090 clinical and molecular measurements across 28 samples from four astronauts.

These accessions are the authoritative record of what was used.

## Repository contents

### Result tables

| File | Contents |
|---|---|
| `tissue_regression_results.csv` | Per-tissue R² and MAE |
| `rodent_model_comparison.csv` | Random forest, XGBoost and ridge across pooled tissues |
| `human_model_comparison.csv` | Ridge against random forest on the astronaut panel |
| `human_results.csv` | Astronaut biomarker panel, 28 samples across 1,090 measurements |
| `mars_projection.csv` | Observed and projected response magnitude by mission duration |
| `gene_interpretation.csv` | Ensembl identifiers mapped to gene symbols and descriptions |
| `ortholog_mapping.csv` | Human biomarkers mapped to mouse orthologs |
| `gene_network.png` | Muscle gene co-expression network |

### Expression matrices

GitHub caps browser uploads at 25 MB, so the full matrices are stored as separate archives:

| Archive | Contents | Shape |
|---|---|---|
| `rodent_gene_response zip.zip` | Rodent expression matrix, all genes | 151 × 20,756 |
| `rodent_gene_response 1.zip` | Rodent expression matrix, reduced gene set | 151 × 16,384 |
| `muscle_results.zip` | Muscle expression matrix and confidence scores | 37 × ~20,760 |

Unzip before use. All of it regenerates from the OSDR accessions above.

## Limitations

Sample sizes are small, particularly spleen at n=20. Four tissues drawn from ten studies is insufficient to establish the tissue-dependence result as general.

Human and rodent data were collected under different protocols, durations and conditions, which constrains what any cross-species comparison can establish independently of the ortholog mapping.

The Mars projection extrapolates far beyond the observed 0–42 day range.

All work is computational. Nothing reported here has been validated experimentally.

## Future work

Replication of the tissue-dependence result across additional missions would be the strongest next test, particularly for spleen and brain where the current samples are least informative.

The ortholog mapping requires verification before the cross-species comparison can be completed.
