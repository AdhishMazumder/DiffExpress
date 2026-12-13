# DiffExpress

**A reproducible Python workflow for two-group gene-expression comparisons, effect-size estimation, multiple-testing correction, and exploratory visualisation.**

[![Open in Colab](https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/AdhishMazumder/DiffExpress/blob/main/notebooks/DiffExpress_Colab.ipynb)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Analysis](https://img.shields.io/badge/Analysis-Differential%20Expression-168B83)](#features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Notebook validation](https://github.com/AdhishMazumder/DiffExpress/actions/workflows/notebook-check.yml/badge.svg)](https://github.com/AdhishMazumder/DiffExpress/actions/workflows/notebook-check.yml)

## Overview

DiffExpress is a notebook-based exploratory workflow for comparing two independent groups using an appropriately normalised and transformed gene-expression matrix. It calculates group summaries, log2 fold changes, Welch's unequal-variance t-tests, Mann-Whitney U tests, and Benjamini-Hochberg adjusted p-values. It includes volcano plots, ranked-feature visualisations, expression heatmaps, PCA, and downloadable result tables.

> **Important methodological boundary:** DiffExpress is not a count-based RNA-seq differential expression method. It does not replace DESeq2, edgeR, or limma-voom. Do not apply ordinary t-tests directly to raw RNA-seq counts and interpret them as definitive differential expression results.

## Features

- Gene-by-sample expression matrix and metadata import.
- Sample identifier and group-label validation.
- Sample distribution boxplots and density plots.
- Per-feature group means, standard deviations, and sample counts.
- Log2 fold change using a configurable input-scale interpretation.
- Welch's unequal-variance t-test.
- Mann-Whitney U test.
- Benjamini-Hochberg false discovery rate correction.
- Configurable effect-size and FDR thresholds.
- Volcano plot with direction-aware categories.
- Ranked-feature effect-size plot.
- Heatmap of top-ranked features.
- PCA of selected samples with group annotations.
- Comparison of Welch and Mann-Whitney test results.
- Export of complete statistics, thresholded results, PCA coordinates, and analysis parameters.
- Synthetic demonstration data for testing the workflow.

## Workflow

```mermaid
flowchart TD
    A[Normalised and transformed expression matrix] --> B[Input and metadata validation]
    B --> C[Select two independent groups]
    C --> D[Per-feature group summaries]
    D --> E[Welch t-test and Mann-Whitney U]
    E --> F[Benjamini-Hochberg correction]
    F --> G[Effect size and FDR review]
    G --> H[Volcano plot and ranked features]
    G --> I[Heatmap and PCA]
    H --> J[Export results]
    I --> J
```

## Repository structure

```text
DiffExpress/
├── .github/
│   └── workflows/
│       └── notebook-check.yml
├── examples/
│   ├── example_expression_matrix.csv
│   └── example_sample_metadata.csv
├── notebooks/
│   └── DiffExpress_Colab.ipynb
├── CITATION.cff
├── LICENSE
├── README.md
└── requirements.txt
```

## Getting started

### Google Colab

Open the notebook using the **Open in Colab** badge. Run cells sequentially. The first installation cell installs the dependencies.

### Local installation

```bash
git clone https://github.com/AdhishMazumder/DiffExpress.git
cd DiffExpress
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/DiffExpress_Colab.ipynb`.

## Input format

The expression matrix should contain a feature identifier column followed by sample columns. The metadata file should contain a `Sample` column matching the expression matrix column names and a `Group` column containing the experimental group labels.

Example expression matrix:

| Gene | S01 | S02 | S03 | S04 |
|---|---:|---:|---:|---:|
| Gene_A | 7.4 | 7.1 | 8.5 | 8.2 |
| Gene_B | 5.2 | 5.5 | 4.1 | 4.4 |

Example metadata:

| Sample | Group |
|---|---|
| S01 | Control |
| S02 | Control |
| S03 | Treatment |
| S04 | Treatment |

The notebook includes synthetic demonstration data. To analyse your own data, set `USE_DEMO_DATA = False`, then configure the input file paths, group names, and expression scale.

## Statistical methods

### Effect size

For log2-transformed expression values:

\[
\log_2 FC = \overline{x}_{B} - \overline{x}_{A}
\]

For positive linear-scale values, the notebook calculates the log2 ratio of group means. This is descriptive and may be unstable near zero.

### Hypothesis tests

- **Welch's t-test:** compares group means without assuming equal variances.
- **Mann-Whitney U:** compares the rank distributions of two independent groups.

Both p-values are provided. The selected test determines the p-values used for Benjamini-Hochberg correction and result ranking.

### Multiple testing

The Benjamini-Hochberg procedure is applied across valid feature-level p-values. The adjusted values are reported as FDR.

## Visual analytics

| Visualisation | Purpose |
|---|---|
| Sample distribution boxplots | Inspect expression distributions across samples |
| Density plots | Compare sample-wise expression distributions |
| Volcano plot | View effect size against statistical evidence |
| Ranked-feature bar plot | Review effect direction and magnitude |
| Top-feature heatmap | Explore relative sample patterns |
| PCA | Explore overall sample variation |
| Test comparison plot | Compare Welch and Mann-Whitney p-value patterns |

## Output files

The notebook writes to `diffexpress_results/`:

- `diffexpress_all_feature_statistics.csv`
- `diffexpress_thresholded_features.csv`
- `diffexpress_pca_coordinates.csv`
- `diffexpress_analysis_parameters.csv`

The complete statistics table retains all analysed features, including those that do not meet the selected thresholds.

## Scientific scope and limitations

1. The workflow is intended for appropriately normalised and transformed continuous expression values.
2. It supports a simple two-independent-group comparison only.
3. Paired designs, repeated measures, covariates, interactions, and batch effects are not modelled.
4. Welch's t-test and Mann-Whitney U are not count-based RNA-seq models.
5. Multiple-testing correction does not correct confounding, poor normalisation, or model misspecification.
6. The selected effect-size calculation must match the expression scale.
7. The synthetic example is illustrative only and must not be used for biological conclusions.

For formal RNA-seq differential expression, use count-aware methods such as DESeq2 or edgeR. For microarray data, consider limma following appropriate preprocessing. For complex experimental designs, use a model that represents the study design and relevant covariates.

## Requirements

- Python 3.9+
- NumPy
- pandas
- SciPy
- statsmodels
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter

See [`requirements.txt`](requirements.txt).

## Citation

If you use or adapt this workflow, cite the repository version used in your analysis. For a persistent DOI, create a versioned release and archive it with Zenodo.

```bibtex
@software{mazumder_diffexpress,
  author = {Mazumder, Adhish},
  title = {DiffExpress: Exploratory Differential Expression Analysis},
  year = {2026},
  version = {0.1.0},
  url = {https://github.com/AdhishMazumder/DiffExpress}
}
```

## Author

**Adhish Mazumder**

- GitHub: [AdhishMazumder](https://github.com/AdhishMazumder)
- Google Scholar: [Profile](https://scholar.google.com/citations?user=gkdwT58AAAAJ&hl=en)
- ResearchGate: [Profile](https://www.researchgate.net/profile/Adhish-Mazumder-2)
