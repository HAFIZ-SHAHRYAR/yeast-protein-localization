# Protein Subcellular Localization Prediction
### Comparative machine learning in *Saccharomyces cerevisiae*

**Hafiz Shahryar** · Computational biology · Protein bioinformatics

![Python](https://img.shields.io/badge/Python-3776AB)
![Bioinformatics](https://img.shields.io/badge/Bioinformatics-008080)

## Abstract
This educational study compares five supervised classifiers using 1,484 yeast protein records, eight precomputed biological descriptors and ten localization categories from the UCI Yeast dataset. Models were selected using four-fold stratified cross-validation and macro F1. The selected support vector machine achieved 59.60% accuracy and 0.5434 macro F1 on the held-out test set.

## Recorded cross-validation results

| Model | Accuracy | Macro F1 | Balanced accuracy | MCC |
|---|---:|---:|---:|---:|
| Support Vector Machine | 0.6015 | 0.5931 | 0.5888 | 0.4885 |
| K-Nearest Neighbors | 0.5729 | 0.5511 | 0.5645 | 0.4483 |
| Logistic Regression | 0.5956 | 0.5423 | 0.5439 | 0.4774 |
| Random Forest | 0.6285 | 0.4848 | 0.4800 | 0.5176 |
| Decision Tree | 0.5687 | 0.4297 | 0.4289 | 0.4437 |
| Majority baseline | 0.3117 | 0.0475 | 0.1000 | 0.0000 |

## Held-out evaluation

| Metric | Score |
|---|---:|
| Accuracy | 0.5960 |
| Macro precision | 0.6057 |
| Macro recall | 0.5330 |
| Macro F1 | 0.5434 |
| Weighted F1 | 0.5879 |
| Balanced accuracy | 0.5330 |
| MCC | 0.4759 |

Random forest achieved higher cross-validation accuracy, but SVM achieved the highest macro F1, the chosen metric for imbalanced classes. The membrane-spanning descriptor (alm) had the highest recorded mean permutation importance (0.1672), which does not establish biological causality.

## Limitations
Historical, imbalanced dataset; no raw sequences, homology-aware split or external validation. Reused tuning folds may yield optimistic cross-validation estimates. Exploratory analysis included the full dataset. This model does not predict antigenicity, immunogenicity or vaccine efficacy.

## Dataset and references
- [UCI Yeast dataset](https://doi.org/10.24432/C5KG68), CC BY 4.0.
- [Horton and Nakai, 1996](https://pubmed.ncbi.nlm.nih.gov/8877510/)
- [Horton and Nakai, 1997](https://pubmed.ncbi.nlm.nih.gov/9322029/)
- [Huh et al., Nature, 2003](https://doi.org/10.1038/nature02026)

## Publication status
This overview reports results from the author's saved project archive. Full notebook, data, figures and model files are pending transfer.
