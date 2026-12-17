# Gene Expression Profiling and Classification of Healthy, Lesional and Non-Lesional Skin

An R/Quarto analysis of psoriasis skin transcriptomes from GEO accession [GSE13355](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE13355). The project combines paired-sample differential expression analysis, patient-grouped machine learning, discriminant-gene interpretation, and DAVID functional annotation.

**Author:** Anoushka Prabhu, MS Bioinformatics, Johns Hopkins University. This independent student project does not imply institutional endorsement.

## Research question

Psoriasis is an immune-mediated inflammatory skin disease marked by altered epidermal differentiation. This project asks whether expression profiles distinguish healthy skin (NN), non-lesional skin from people with psoriasis (PN), and lesional psoriatic skin (PP), and which genes and functional themes contribute to the separation.

## Dataset

GSE13355 contains Affymetrix Human Genome U133 Plus 2.0 (GPL570) profiles from 180 biopsies: 64 NN, 58 PN, and 58 PP. PN and PP samples are paired within 58 psoriasis participants; 64 healthy participants contribute one biopsy each. The source investigators supplied RMA-normalized, log-scale values adjusted for batch and sex effects. One PN sample (GSM337287) was removed after statistical outlier assessment, leaving 179 samples.

Citation: Nair RP, Duffin KC, Helms C, et al. *Genome-wide scan reveals association of psoriasis with IL-23 and NF-kappaB pathways.* Nature Genetics. 2009;41:199-204. [PMID: 19169254](https://pubmed.ncbi.nlm.nih.gov/19169254/). Dataset: [NCBI GEO GSE13355](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE13355).

## Workflow

```mermaid
flowchart LR
  A[GEO GSE13355] --> B[Metadata parsing and QC]
  B --> C[Outlier assessment<br/>remove GSM337287]
  C --> D[Variability filter<br/>41,006 probes]
  D --> E[Exploratory PCA and clustering]
  E --> F[Patient-blocked limma<br/>BH FDR control]
  F --> G[Top 1,000 features]
  G --> H[Confirmatory PCA and clustering]
  C --> I[Patient-level train/test split]
  I --> J[Fold-specific filtering, limma, feature selection, PCA]
  J --> K[Grouped 5-fold CV<br/>LDA, linear SVM, random forest]
  K --> L[Held-out LDA evaluation]
  L --> M[Probe annotation and DAVID enrichment]
```

## Statistical and machine-learning methods

- Probe sets below the first quartile of sample-wise standard deviation were filtered; 41,006 of 54,675 were retained.
- Differential expression used `limma` linear models with `duplicateCorrelation` and patient ID as a blocking variable. Empirical-Bayes moderated statistics were adjusted using Benjamini-Hochberg FDR control.
- For classification, the 70:30 partition and five cross-validation folds were formed at the patient level, so paired PN/PP biopsies did not cross partitions. Each fold independently repeated variability filtering, differential feature selection (up to 1,000 probes), and PCA before prediction.
- Candidate classifiers were LDA, linear SVM (`cost = 1`), and random forest (500 trees), each evaluated using 2, 5, and 10 PCs. Accuracy, Cohen's kappa, and one-vs-rest balanced accuracy were recorded.

## Key results

| Finding | Result |
|---|---:|
| Samples retained after QC | 179 |
| BH-significant probes, overall moderated F-test | 32,306 / 41,006 |
| Best grouped-CV configuration | LDA, 5 PCs |
| Mean grouped-CV accuracy | 77.20% |
| Held-out internal test accuracy | 80.36% (45/56) |
| Held-out balanced accuracy | 85.07% |
| Held-out Cohen's kappa | 0.7036 |
| Lesional samples correctly classified in held-out set | 18 / 18 |

The primary classification errors were between NN and PN (8 PN predicted as NN; 3 NN predicted as PN), consistent with their observed transcriptional overlap. These are internal estimates only and are not evidence of clinical utility.

### Model comparison

LDA with five PCs had the highest observed mean grouped-CV accuracy (77.20%), kappa (0.6565), and balanced accuracy (82.78%) among the reported configurations. The comparison was not designed to establish statistically significant superiority.

![Grouped cross-validation model comparison](figures/cross_validation_model_comparison.png)

![Held-out LDA discriminant space](figures/heldout_lda_discriminant_space.png)

## Biological interpretation

The strongest positively weighted LDA genes included **SERPINB4, S100A9, PI3, S100A7**, and **SERPINB3**; the strongest negative weights included **IL37, BTC, SERPINA12, WIF1**, and **SCEL**. They contextualize the classifier around inflammation, antimicrobial defense, epidermal biology, and protease regulation. LDA weights are contributions to a classification axis, not fold changes, causal effects, or validated biomarkers.

DAVID analysis of ten discriminant genes returned 11 Benjamini-significant terms among 34 reported terms. Extracellular localization and serine protease inhibition/serpin-related terms predominated; annotations overlap substantially and derive from a small, platform-backgrounded gene list.

![DAVID functional-enrichment terms](figures/david_enrichment_terms.png)

![Top discriminant genes](figures/top_discriminant_genes.png)

## Repository layout

```text
analysis/        Canonical Quarto analysis and local checkpoint copies
data/            Data-access documentation; raw GEO matrix is not versioned
figures/         Selected figures extracted from the submitted presentation
results/david/   Original DAVID reports and exports
reports/         Final presentation and analytical PDF
docs/            Reproducibility, environment, and repository notes
```

## Reproduce or inspect

This repository preserves the submitted analysis but does **not** claim independent computational reproduction. The original work ran in Posit Cloud under memory constraints with staged checkpoints; package versions and the exact runtime lockfile were not captured. See [docs/reproducibility.md](docs/reproducibility.md) before running.

1. Install R (tested workflow used R in Posit Cloud), Quarto, and the packages listed in [docs/environment.md](docs/environment.md).
2. Download the GSE13355 series matrix directly from GEO; instructions are in [data/README.md](data/README.md).
3. Place `GSE13355_series_matrix.txt` in the working directory used by the Quarto analysis, or update the input path in `analysis/psoriasis_transcriptomics_ml.qmd`.
4. Render with `quarto render analysis/psoriasis_transcriptomics_ml.qmd` after reviewing memory requirements and paths.

## Limitations

- Single study and microarray platform; no external validation cohort.
- Dataset-level processing and statistical outlier assessment preceded the held-out split, which may influence internal performance estimates.
- The 1,000-feature threshold was analyst-selected, not independently optimized.
- Input values were already adjusted, precluding a conventional absolute-expression filter.
- DAVID enrichment used only ten genes and a platform-specific background.

## Reports and provenance

The submitted [presentation](reports/Prabhu_AS410671_Final_Project.pptx) and [analytical code PDF](reports/Prabhu_AS410671_Final_ProjectCode.pdf) are retained without scientific alteration. Original DAVID exports are under `results/david/`; local Quarto checkpoints are retained but intentionally excluded from Git to avoid committing transient working copies.

## License and use

No license has been selected. Please contact the author before reuse beyond normal GitHub viewing and citation. GEO and DAVID resources remain subject to their respective terms and attribution requirements.
