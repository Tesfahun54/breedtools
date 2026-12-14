# breedtools

**Simple, reproducible R tools for plant-breeding data analysis.**

`breedtools` collects functions I use in plant breeding and quantitative genetics research: cleaning field-trial data, building genomic relationship matrices, and estimating genomic predictive ability by cross-validation. It is aimed at breeders and students who want transparent, well-documented code rather than a black box.

## Features
| Function | What it does |
|---|---|
| `filter_outliers()` | Removes outlying BLUEs with Tukey's boxplot (IQR) rule |
| `vanraden_grm()` | Builds a genomic relationship matrix from a 0/1/2 marker matrix (VanRaden 2008) |
| `cv_gblup()` | k-fold cross-validation of GBLUP; returns predictive ability per fold |

## Installation
```r
# install.packages("remotes")
remotes::install_github("Tesfahun54/breedtools")
```

## Quick start
```r
library(breedtools)

data(example_wheat)                       # small example dataset
blues <- filter_outliers(example_wheat$pheno, trait = "yield")
G     <- vanraden_grm(example_wheat$markers, min_maf = 0.05)
res   <- cv_gblup(y = blues$yield, G = G, k = 5, reps = 10, seed = 123)
summary(res)                              # mean predictive ability ± SD
```

## Input formats
- **Phenotypes:** data frame with one row per accession (`id`, trait columns).
- **Markers:** numeric matrix, accessions in rows, markers in columns, coded 0/1/2; row names = accession IDs.

## Repository structure

breedtools/
├── R/ # function code
├── tests/ # unit tests (testthat)
├── data/ # small example data
├── man/ # documentation (roxygen2)
└── DESCRIPTION
## Roadmap
- [x] Outlier filtering (Tukey rule)
- [x] VanRaden genomic relationship matrix
- [x] k-fold cross-validation for GBLUP
- [ ] Combining relationship matrices from different genotyping platforms (CovCombR wrapper)
- [ ] Multi-environment (G×E) prediction helpers
- [ ] Python version

## Background
These tools grew out of my work on genomic prediction in wheat (T3/WheatCAP, Cornell University) and 15+ years of cereal breeding. Methods follow standard references, e.g. VanRaden (2008) for the GRM.

## Contributing
Issues and suggestions are welcome; please open an issue first.

## License
MIT © Tesfahun Alemu Setotaw