# Reproducibility and checkpointing notes

## What is preserved

- `analysis/psoriasis_transcriptomics_ml.qmd` is a preserved copy of the final submitted Quarto analysis.
- DAVID outputs, the presentation, and the submitted analytical PDF are retained as source artifacts.
- Local intermediate QMD copies are retained in `analysis/checkpoints/` but ignored by Git because they are working checkpoints rather than a controlled version history.

## Posit Cloud execution pattern

The analysis was executed in Posit Cloud because of local R compatibility issues and cloud-memory limits. The source uses staged object cleanup (`rm()` and `gc()`) and saves an intermediate cleaned workspace (`cleaned_expression_working.RData`) after quality control. The intended operational sequence was:

1. import and inspect the GEO matrix;
2. perform QC/outlier assessment and save the cleaned checkpoint;
3. reload or continue from the checkpoint for downstream filtering, differential expression, and modeling;
4. render/report only after the required results are available.

This is a pragmatic execution strategy, not a substitute for an environment lockfile. Checkpoints are excluded from version control because they can be large, binary, machine-specific, and may embed objects that should be regenerated from public GEO data.

## Important path note

The preserved QMD references `GSE13355_series_matrix.txt` and generated objects by relative filename. It was written for the original Posit Cloud working directory. Before rerunning locally, set a project-relative input path or run from a directory containing the downloaded matrix. Do not assume that the submission will render unchanged on a new machine.

## Verification boundary

The figures and metrics displayed in this repository are extracted from submitted project outputs and source code. They have not been recomputed independently in this repository. Interpretation and performance claims are intentionally limited to the submitted internal analysis.
