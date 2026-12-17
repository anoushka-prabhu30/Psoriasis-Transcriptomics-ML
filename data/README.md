# Data access

The raw GEO series matrix is deliberately not stored in this repository. Retrieve the public source directly from NCBI GEO.

## Manual download

1. Open [GSE13355](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE13355).
2. Under **Series Matrix File(s)**, download the series matrix archive.
3. Decompress it and place `GSE13355_series_matrix.txt` in your chosen analysis working directory (the submitted Quarto code initially expects it in the current working directory).

## Programmatic download in R

```r
dir.create("data/raw", recursive = TRUE, showWarnings = FALSE)
download.file(
  "https://ftp.ncbi.nlm.nih.gov/geo/series/GSE13nnn/GSE13355/matrix/GSE13355_series_matrix.txt.gz",
  destfile = "data/raw/GSE13355_series_matrix.txt.gz",
  mode = "wb"
)
R.utils::gunzip("data/raw/GSE13355_series_matrix.txt.gz", remove = FALSE)
```

The GEO matrix is public data. Do not commit it here: it is reproducibly retrievable and may exceed the repository's intended scope. The analysis expects 54,675 probe sets and 180 columns before the documented exclusion of GSM337287.
