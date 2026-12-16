# LSABD group project 26: age-related differences in the plasma proteome

Group project for *Large Scale Analysis of Biomedical Data* (Ghent University, 2026–2027).
Authors: Balder Derycke, Charles Ballaux, Emma Vandecasteele, Xuan De Clercq.

Dataset: Olink Explore 1536 plasma proteomics (1,472 proteins, 867 samples, 96 donors: 49 young adults aged 25–35 and 47 older adults aged 55–65) from the Sound Life cohort of Gong et al. (2025), *Nature* 648, 696–706, https://doi.org/10.1038/s41586-025-09686-5.

## Research questions

1. **Hypothesis test (Part 2):** is plasma IL-6 higher in older than in young adults at baseline (Flu Year 1 Day 0), independent of BMI, sex and Olink batch?
2. **Multiple testing (Part 3):** which of all measured proteins differ between the age groups at baseline (limma, Benjamini-Hochberg FDR 5%)?
3. **Machine learning (Part 4):** can the plasma proteome predict whether a sample comes from a young or an older adult?

## Files

| File | What it does |
|---|---|
| `Part1_preprocessing_group_V2.Rmd` | Data exploration, quality control and preprocessing (merging renamed proteins, missing values, LOD filter, batch effect, PCA outlier check). Writes the cleaned data used by all later parts. |
| `Part2_hypothesis_IL6_V2.Rmd` | Multivariable linear regression of IL-6 on age group, BMI, sex and batch, with diagnostics and sensitivity analyses. |
| `Part3_multiple_testing_V2.Rmd` | Proteome-wide limma analysis with BH correction, volcano plot, comparison with the paper and sensitivity checks. |
| `Part4_machine_learning_V2.ipynb` | Logistic regression, random forest and kNN with a donor-grouped 70/30 train/test split, reduced-feature models and evaluation. |
| `*.html` | Knitted / exported versions of the files above, with all output. Open these to read the analysis without running it. |
| `data/` | Input data: `proteins_npx_raw.csv`, `sample_metadata.csv`, `protein_annotation.csv`. Part 1 writes the cleaned data here (`npx_clean.csv`, `metadata_clean.csv`, `removed_proteins.csv`, `flagged_samples.csv`). |
| `results/`, `figures/` | Created when the parts are run: result tables and the figures used in the report. |

## How to reproduce

Run the parts **in order**, from the repository root (each part reads files written by the previous one):

1. Knit `Part1_preprocessing_group_V2.Rmd`
2. Knit `Part2_hypothesis_IL6_V2.Rmd`
3. Knit `Part3_multiple_testing_V2.Rmd`
4. Run all cells of `Part4_machine_learning_V2.ipynb` (Kernel > Restart & Run All)

**R** (Parts 1–3): R 4.4.1 with `dplyr`, `tidyr`, `readr`, `ggplot2`, `ggrepel`, `patchwork`, `scales`, `car` (CRAN) and `limma` (Bioconductor):

```r
install.packages(c("dplyr", "tidyr", "readr", "ggplot2", "ggrepel", "patchwork", "scales", "car"))
install.packages("BiocManager"); BiocManager::install("limma")
```

**Python** (Part 4): Python 3.13 with `numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn` and `scikit-learn` 1.10.0:

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn==1.10.0
```

## Main results

- IL-6 is 0.50 NPX higher in older adults after adjustment for BMI, sex and batch (95% CI 0.17–0.83, p = 0.0037), about 42% more.
- 272 of 1,316 proteins differ between the age groups at FDR 5% (229 higher, 43 lower in older adults); strongest: CXCL17, LTBP2, WNT9A.
- Logistic regression on all proteins classifies 96.9% of test samples correctly (28 of 29 test donors; 95% CI 82–100%).
