# AstroOmics Sentinel

A cross-species look at how spaceflight changes gene expression, and at how far that change can be predicted from the transcriptome alone.

[![Dashboard](dashboard.gif)](https://youtu.be/kHq2DnDiWSw)

**▶ [Full dashboard walkthrough — 3:42](https://youtu.be/kHq2DnDiWSw)**

## The question

Spaceflight alters gene expression, but most studies look at one species, one tissue, or one mission at a time. That makes it hard to separate a general response to spaceflight from a response particular to one experiment.

This project works across the two kinds of data NASA has released at scale — biomarker panels from human astronauts, and tissue-level transcriptomes from rodents flown on the ISS — and asks three things. Can spaceflight exposure be predicted from gene expression? Is the response the same in every tissue? And do the biomarkers that move in astronauts correspond to genes that move in mice?

## What came out of it

**The response is tissue-dependent, and strikingly so.**

| Tissue | Samples | R² | MAE |
|---|---|---|---|
| Muscle | 36 | 0.78 | 7.01 |
| Mammary gland | 43 | 0.71 | 6.51 |
| Spleen | 20 | 0.37 | 9.31 |
| Brain | 45 | −0.15 | 19.42 |

Muscle and mammary gland carry a clear signal. Spleen is weaker. Brain shows none at this sample size.

That spread is the finding. Pooled across all tissues the best model reaches only R² 0.16, which looks like failure until you split it apart and see that two tissues were carrying the signal while two were diluting it. Modelling tissues separately is not a refinement here — it is the difference between seeing something and seeing nothing.

**Three independent methods point the same way.** Clustering within muscle separates genes into response types that match the regression. Anomaly detection flags individual mice rather than whole tissues. A co-expression network over the muscle signature genes shows structure exactly where the regression says signal lives. Each was run on its own, and they agree.

**The human data behaves differently.** On the astronaut biomarker panel, ridge regression reaches R² 0.75 against 0.59 for random forest — one of those cases where the simpler and more interpretable model simply wins.

## A correction worth mentioning

An early version of the rodent regression leaked information across the train/test boundary. It surfaced during validation, was corrected, and the pipeline was rerun.

Every number above comes from the corrected run. The original figures are still in the notebook beside them, so the size of the correction is visible rather than tidied away.

## Still open

The direct marker-level comparison — mapping astronaut biomarkers onto their mouse orthologs — hasn't yet produced a correspondence I'd stand behind. The ortholog mapping is being rechecked before any conclusion is drawn from it.

## Dashboard

An eighteen-page application covering the mission overview, dataset provenance, per-astronaut analysis, a duration-based risk simulator, plain-language explainers for each method, the rodent cross-species analysis, a muscle tissue explorer, gene biology and co-expression network views, a triangulated confidence score, ortholog mapping, a Mars mission projector, and model performance.

The Mars projector extends the observed response curve from the 0–42 day missions in the data out to 200, 400, 600 and 900 days. It reaches well past anything that has been measured, and is there to frame the question rather than answer it.

## Data

Ten studies from the [NASA Open Science Data Repository](https://osdr.nasa.gov/): OSD-99, OSD-104, OSD-105, OSD-173, OSD-420, OSD-511, OSD-569, OSD-571, OSD-575 and OSD-656, together with their GLDS equivalents.

The rodent side covers 150 mice across four tissues, with roughly 20,700 genes measured per sample. The human side is a panel of 1,090 clinical and molecular measurements across 28 samples from four astronauts.

Those accessions are the authoritative record of what was used. The files below are the tables this analysis produced, kept here so the results can be read without rerunning anything.

### Result tables

| File | Contents |
|---|---|
| `tissue_regression_results.csv` | Per-tissue R² and MAE — the headline result |
| `rodent_model_comparison.csv` | Random forest, XGBoost and ridge across pooled tissues |
| `human_model_comparison.csv` | Ridge against random forest on the astronaut panel |
| `human_results.csv` | Astronaut biomarker panel, 28 samples across 1,090 measurements |
| `mars_projection.csv` | Observed and projected response magnitude by mission duration |
| `gene_interpretation.csv` | Ensembl IDs mapped to gene symbols and descriptions |
| `ortholog_mapping.csv` | Human biomarkers mapped to mouse orthologs |
| `gene_network.png` | Muscle gene co-expression network |

### Expression matrices

The full matrices are large, and GitHub caps browser uploads at 25 MB, so they are stored as separate archives:

| Archive | Contents | Shape |
|---|---|---|
| `rodent_gene_response zip.zip` | Rodent expression matrix, all genes | 151 × 20,756 |
| `rodent_gene_response 1.zip` | Rodent expression matrix, reduced gene set | 151 × 16,384 |
| `muscle_results.zip` | Muscle expression matrix and confidence scores | 37 × ~20,760 |

Unzip before use. Everything in them regenerates from the OSDR accessions above if you would rather pull the data fresh.

## Where this goes next

The tissue-dependence result deserves replication across more missions — four tissues from ten studies is a start, not a general claim, and spleen in particular is thin at n=20.

The cross-species side needs a cleaner ortholog mapping before it can say anything, and more comparable collection conditions between the human and rodent datasets than currently exist.

And all of it is computational. The natural next step is the bench.
