# Computational environment and dependencies

## Execution context

The submitted work was developed in **R** using **Posit Cloud** and rendered with **Quarto**. Posit Cloud was used because of local R compatibility constraints and available cloud-memory limits. Exact R, Quarto, operating-system, and package versions were not exported with the final submission; this repository therefore records package names and reported settings, not a locked environment.

## R packages used by the submitted analysis

| Source | Packages | Purpose |
|---|---|---|
| R / CRAN | `stats`, `MASS`, `gplots`, `caret`, `e1071`, `randomForest` | PCA, clustering, LDA, visualization, resampling, SVM, random forest |
| Bioconductor | `limma`, `AnnotationDbi`, `hgu133plus2.db` | Patient-blocked differential expression and Affymetrix U133 Plus 2 annotation |
| External web resource | DAVID | Functional annotation and enrichment |
| Reporting | Quarto | PDF rendering of the QMD |

Install packages in a fresh R environment:

```r
install.packages(c("gplots", "caret", "e1071", "randomForest"))
if (!requireNamespace("BiocManager", quietly = TRUE)) install.packages("BiocManager")
BiocManager::install(c("limma", "AnnotationDbi", "hgu133plus2.db"))
```

`MASS` and `stats` are distributed with standard R installations. Quarto is installed separately; see [Quarto's installation documentation](https://quarto.org/docs/get-started/).

## Resource expectations

The analysis imports a 54,675 × 180 numeric matrix and performs correlations, PCA, repeated patient-blocked `limma` models, and five fold-specific preprocessing runs. It can require multiple gigabytes of RAM during peak steps. Cloud checkpointing was used to mitigate memory pressure; local execution should use a 64-bit R build and adequate available memory.
