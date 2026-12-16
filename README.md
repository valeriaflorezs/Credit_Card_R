# Credit Card Default Risk: R Bookdown Edition

**English** · [Español](README.es.md)

Interactive book with the exploratory analysis and the model comparison for predicting credit card payment default. It reproduces the full [Jupyter Book of the project](https://github.com/valeriaflorezs/Credit_Card_Project) (the source of truth) in R with Bookdown.

**Read the book:** <https://valeriaflorezs.github.io/Credit_Card_R/> · **Dashboard:** <https://dash-credit-kv.onrender.com/>

## Overview

Predicting which credit card clients will stop paying is central to credit-risk management: lending to clients who later default erodes the portfolio, and restricting credit too much loses revenue. Metrics such as accuracy can also hide that a model misses the clients who are actually at risk.

The project uses the *Default of Credit Card Clients* dataset (Taiwanese bank, 2005) and covers the whole workflow: ETL, EDA, a logistic regression baseline and a systematic comparison of 112 model configurations, plus an original model (CS-FOF).

- The **EDA (notebook 00) is recomputed in R** from `data/raw/`, with interactive Plotly charts.
- Notebooks 01 to 12 were written in Python and their experiments (GPU, Colab) were very long, so they are **not re-run**: each chapter shows the text, the Python code (folded, not executed) and the outputs saved in the notebook.

## Chapters

| File | Chapter |
|---|---|
| `index.Rmd` | Cover: summary, key figures, main results and contents |
| `01_marco.Rmd` | Project framework (references in `references.bib`) |
| `02_nb00_eda.Rmd` | Notebook 00: EDA (R + Plotly) |
| `03_nb01_baseline_logistic.Rmd` | Notebook 01: logistic regression baseline |
| `04_nb02_setup_check.Rmd` | Notebook 02: protocol check |
| `05_nb03_pipeline_dev.Rmd` | Notebook 03: pipeline development |
| `06_nb04_run_experiments.Rmd` | Notebook 04: experiment run |
| `07_nb05_results_analysis.Rmd` | Notebook 05: results analysis |
| `08_nb06_interpretability.Rmd` | Notebook 06: interpretability (SHAP and LIME) |
| `09_nb07_svm_gpu_colab.Rmd` | Notebook 07: SVM on GPU (Colab) |
| `10_nb08_tabla_maestra_svm.Rmd` | Notebook 08: master table and SVM comparability |
| `11_nb09_anytime_multifidelidad.Rmd` | Notebook 09: anytime curves and multi-fidelity |
| `12_nb10_modelo_original_cs_fof.Rmd` | Notebook 10: original model (CS-FOF), LightGBM and CatBoost |
| `13_nb12_colab_5x5.Rmd` | Notebook 12: 5 × 5 run on Colab |

## Tech stack

R · Bookdown · tidyverse · readxl · plotly · htmltools · htmlwidgets · jsonlite · e1071 · knitr · skimr · GitHub Pages

## Data

[Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) (UCI Machine Learning Repository). The file is already included in `data/raw/`.

## Getting started

Requirements: R 4.x and RStudio (Pandoc ships with RStudio).

```bash
git clone https://github.com/valeriaflorezs/Credit_Card_R.git
```

Open `Credit_Card_R.Rproj` in RStudio, then:

```r
options(timeout = 600)
install.packages(c("bookdown", "tidyverse", "readxl", "plotly", "htmltools",
                   "htmlwidgets", "jsonlite", "e1071", "knitr", "skimr"))
bookdown::render_book("index.Rmd", "bookdown::gitbook")
browseURL("docs/index.html")
```

The full book takes several minutes (the EDA page is about 19 MB because of the interactive charts). To work on one chapter, open it and use *Knit*.

## Project structure

```
index.Rmd, 01_marco.Rmd … 13_nb12_colab_5x5.Rmd   # chapters
R/eda_widgets.R        # palette and interactive chart helpers
R/portar_notebook.R    # helpers to show notebook tables and figures
data/raw/              # source dataset
data/results/, data/outputs/   # saved tables from the Python project
figures/               # saved figures from the Python project
docs/                  # built book (GitHub Pages)
```

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
