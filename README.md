# Volatile phenols in kombucha

Data and R code for:

> Navarro R, Tomasino E, Curtin C. *Occurrence of volatile phenols in retail samples of
> North American kombucha and factors that influence their formation during primary
> fermentation.* Journal of the Science of Food and Agriculture (in preparation).

The analysis has two parts:

- **Retail survey.** Concentrations of four volatile phenols (4-ethylguaiacol,
  4-ethylphenol, 4-vinylguaiacol and 4-vinylphenol) in 56 North American kombucha
  products, compared against sensory thresholds and between soft and hard kombucha.
- **Fermentation experiment.** De-novo SCOBY fermentations with *Komagataeibacter
  intermedius* and combinations of *Brettanomyces bruxellensis*, *Zygosaccharomyces
  bisporus* and *Meyerozyma guilliermondii*, with and without added hydroxycinnamic acids.
  Microbial populations, pH, pellicle weight and volatile phenol formation were measured.

## Repository contents

| Path | Description |
|---|---|
| `kombucha_VP_JSFA_analysis.Rmd` | All figures and statistical analyses |
| `data/` | Data files (CSV) |
| `data/README.md` | Data dictionary: columns, codes, units and detection limits |

## Running the analysis

Open `kombucha_VP_JSFA_analysis.Rmd` in RStudio and click **Knit**, or run:

```r
rmarkdown::render("kombucha_VP_JSFA_analysis.Rmd")
```

This produces an HTML report with all statistical output. It also writes the following
files to `output/`:

| File | Content |
|---|---|
| `Figure_1.pdf`, `Figure_1.tiff` | Volatile phenols in retail kombucha |
| `Figure_2.pdf`, `Figure_2.tiff` | pH and pellicle weight |
| `Figure_3.pdf`, `Figure_3.tiff` | Microbial populations (heatmap) |
| `Figure_4.pdf`, `Figure_4.tiff` | Volatile phenols in fermentations |
| `Figure_S1.pdf`, `Figure_S1.tiff` | Correlations among volatile phenols in retail kombucha |
| `ph_over_time.pdf`, `pellicle_weight.pdf` | Single panels of Figure 2 |
| `interaction_screen_*.csv` | Interaction screening for each model (Table S3) |

Manuscript figures are saved as PDF and as 600 dpi LZW-compressed TIFF, with the
figure number printed underneath each one.

### Requirements

R (tested with 4.3.2) and the following packages:

```r
install.packages(c("tidyverse", "scales", "patchwork", "ggcorrplot", "car",
                   "emmeans", "circlize", "rmarkdown"))

# ComplexHeatmap is distributed through Bioconductor
install.packages("BiocManager")
BiocManager::install("ComplexHeatmap")
```

The versions used are listed at the end of the knitted report (`sessionInfo()`).

## License

Copyright (c) 2026 Roxana Navarro, Elizabeth Tomasino and Chris Curtin.

Code and data are licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
If you use them, please cite the paper above.
