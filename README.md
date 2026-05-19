# FishNutrients

Bayesian models and predictions of nutrient content for the world's fishes.

Companion code and data for **MacNeil et al.** *Nutrient content estimation of the world's fishes*. Posterior-predictive estimates of 12 essential nutrients are produced for **5,588 marine and freshwater fish species** from a database of **5,759 observed measurements across 731 species**, combining FishBase trait data with a Matérn 3/2 phylogenetic Gaussian Process over the Fish Tree of Life.

Predictions are also browseable directly on FishBase: <https://www.fishbase.se/Nutrients/NutrientSearch.php>.

---

## Models

Two Bayesian hierarchical models are fitted to each of 12 nutrients (Selenium, Zinc, Protein, Omega-3, Calcium, Iron, Phosphorus, Magnesium, Vitamin A, Vitamin B12, Vitamin D, Vitamin B9):

- **TP — Trophic-Phylogenetic Model:** trait covariates + a Matérn 3/2 Gaussian Process over phylogenetic distance.
- **T — Traits Model:** trait covariates + a taxonomic Order/Family/Genus random-effect hierarchy (no phylogenetic GP).

The TP model outperforms the T model for all 12 nutrients by LOO-CV. Predictions are then generated from the TP posterior for every FishBase species with sufficient trait and phylogenetic information.

---

## Repository layout

```
.
├── README.md
├── Data_Records_Description.md          # Detailed metadata + variable schemas
│
├── data/
│   ├── all_nutrients_active_2025.xlsx          # D1 — observed nutrient measurements
│   ├── Predictions_all_traits_active_2025.csv  # FishBase traits for fitting
│   ├── fish_shark_phylo_distances_updated.csv  # D2 — phylogeny (hosted on Dropbox, see below)
│   └── fishbase_predictions_2026.csv           # P1 — final species-level predictions
│
└── model/
    ├── fit_all_nutrients_full_pipeline.ipynb   # MCMC fitting + model comparison
    ├── predict_from_traces.ipynb               # Posterior-predictive generation
    ├── generate_figures.ipynb                  # Publication figures
    ├── model_comparison_all_nutrients.csv      # M3 — LOO-CV results
    ├── Traces/
    │   ├── {Nutrient}_idata_TP.nc              # M1 — TP model posterior
    │   └── {Nutrient}_idata_T.nc               # M2 — T model posterior
    └── Figures/
        ├── Figure2_observed_vs_expected_all.{png,pdf}
        ├── Figure3_posterior_predictive_check.{png,pdf}
        ├── FigureS1_LOO_model_comparison.{png,pdf}
        ├── FigureS2_phylogenetic_covariance.{png,pdf}
        └── {Nutrient}_*.png                    # per-nutrient diagnostics
```

See [`Data_Records_Description.md`](Data_Records_Description.md) for full variable schemas, sample sizes per nutrient, and detailed provenance.

---

## Large file: phylogenetic distance matrix

`data/fish_shark_phylo_distances_updated.csv` (~419 MB) exceeds GitHub's 100 MB file-size limit and is hosted on Dropbox:

> <https://www.dropbox.com/scl/fi/ye2rterorz0rwv199a8cc/fish_shark_phylo_distances.csv?rlkey=vi8wsxal9pk3zk4xhu47r94uq&dl=0>

Place the downloaded file at `data/fish_shark_phylo_distances_updated.csv` before running the notebooks. (The notebooks also contain a commented download stub for automation.)

---

## How to run

The three notebooks form a linear pipeline. Each can be re-run independently as long as its inputs are present.

### 1. Fit models — `model/fit_all_nutrients_full_pipeline.ipynb`

Loads the nutrient database, trait file, and phylogeny; fits the TP and T models for each nutrient with NUTS (PyMC); writes posterior traces (`Traces/`), per-nutrient diagnostics (`Figures/`), and the LOO-CV summary (`model_comparison_all_nutrients.csv`).

> **Runtime:** several hours on a laptop (12 nutrients × 2 models × 4 chains × 2,000 iterations). The slow nutrients are Protein (~280 min) and Zinc (~100 min); most others finish in <60 min.

### 2. Generate predictions — `model/predict_from_traces.ipynb`

Reloads the saved `.nc` traces and produces posterior-predictive nutrient values for every FishBase species. The GP is extended to new species via the standard conditional formula (computed in vectorised numpy, marginal per-species variances; ~5 s per nutrient at 200 thinned draws). Output is written in-place to `data/fishbase_predictions_2026.csv`.

> **Runtime:** ~1–2 minutes total.

### 3. Generate figures — `model/generate_figures.ipynb`

Builds the four publication figures (Figure 2, Figure 3, Figure S1, Figure S2) and summary tables directly from the saved traces.

> **Runtime:** ~1 minute.

---

## Environment

The analysis was developed and tested with:

| Package | Version |
|---|---|
| Python | 3.11.6 |
| PyMC | 5.10 |
| ArviZ | 0.16.1 |
| pandas, numpy, scipy, matplotlib, seaborn | recent |

The original phylogeny was built in R with `phytools` (Revell 2024) from `fishtree`/`shark-references` time-calibrated molecular trees (Rabosky et al. 2018; Stein et al. 2018).

A minimal conda environment:

```bash
conda create -n fish-nutrients python=3.11
conda activate fish-nutrients
pip install pymc==5.10 arviz==0.16.1 pandas numpy scipy matplotlib seaborn openpyxl
```

---

## Citation

If you use this code or the predictions, please cite the accompanying paper:

> MacNeil, M. A., Maire, E., Robinson, J. P. W., Graham, N. A. J., Cohen, P. J., Palomares, M. L. D., & Hicks, C. C. *Nutrient content estimation of the world's fishes*. (in preparation).

and the underlying data sources noted in the manuscript (FishBase, Fish Tree of Life, FAO/INFOODS).

---

## Web app

A complementary Shiny app translating predicted nutrient concentrations into contributions toward recommended daily intakes (children, adult women and men, pregnant women) is available at:

<https://james-robinson.shinyapps.io/FishNutrientsApp/>

---

## Issues

Bug reports, suggestions, and data contributions are welcome via the [GitHub issue tracker](https://github.com/mamacneil/FishNutrients/issues).
