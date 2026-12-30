# Viral etiology and TCGA-LIHC — historical exploration

Early exploratory notebooks comparing HBV- and HCV-associated liver tumors. The original research question was whether molecular risk signatures and survival differ by viral etiology. The saved work includes expression comparisons, FDR correction, volcano visualization and preliminary survival analyses.

**Status: historical and incomplete.** No causal counterfactual model, validated survival predictor or clinical result is established.

## Preserved notebooks

- [Original survival idea](notebooks/pre-version/01_counterfactual_survival_idea.ipynb)
- [Differential expression exploration](notebooks/pre-version/02_differential_expression_analysis.ipynb)
- [Original notes](notebooks/pre-version/notes.txt)

The notebooks use fixed Kaggle input paths; this repository does not contain the original source dataset, exact data receipt or a pinned environment. They are not a clean-checkout reproduction package.

## Why the results are not ready for use

- In the first notebook, last follow-up is substituted for death time and treated as a regression target. That does not correctly handle right censoring.
- In the second notebook, variance selection, scaling and PCA are fit before the classification split. Its held-out classification result therefore is not a leakage-free evaluation. A Mann–Whitney comparison of observed durations does not account for censoring.
- A difference between the HBV and HCV cohorts is not an identified individual causal counterfactual. Confounding, stage, treatment, follow-up, selection, event counts, and independent validation would need to be addressed.

To revive the study, first obtain authorized source data and provenance, freeze a patient-level design using survival-aware endpoints, perform preprocessing within training folds, and document causal assumptions. The historical notebooks and their outputs are retained unchanged, not endorsed as results. No new experimental or clinical claim is made here.
