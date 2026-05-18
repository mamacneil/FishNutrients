# Data Records

## Overview

The data records associated with this work comprise three categories: (1) input data used for model fitting, (2) model output files containing MCMC posterior samples, and (3) derived predictions for all species with available trait and phylogenetic data. All records are stored in a GitHub repository (https://github.com/mamacneil/FishNutrients) with the following organization.

## Repository Structure

```
├── data/
│   ├── all_nutrients_active_2025.xlsx
│   ├── Predictions_all_traits_active_2025.csv
│   ├── fish_shark_phylo_distances_updated.csv
│   └── fishbase_predictions_2026.csv
│
├── model/
│   ├── fit_all_nutrients_full_pipeline.ipynb
│   ├── predict_from_traces.ipynb
│   ├── generate_figures.ipynb
│   ├── model_comparison_all_nutrients.csv
│   │
│   ├── Traces/
│   │   ├── {Nutrient}_idata_TP.nc
│   │   └── {Nutrient}_idata_T.nc
│   │
│   └── Figures/
│       ├── Figure2_observed_vs_expected_all.{png,pdf}
│       ├── Figure3_posterior_predictive_check.{png,pdf}
│       ├── FigureS1_LOO_model_comparison.{png,pdf}
│       ├── FigureS2_phylogenetic_covariance.{png,pdf}
│       ├── {Nutrient}_obs_vs_exp_TP.png
│       ├── {Nutrient}_obs_vs_exp_T.png
│       └── {Nutrient}_LOO_comparison.png
│
└── Data_Records_Description.md
```

## Data Records Summary

Table 1 provides an overview of all data records, linking study inputs through analytical steps to archived outputs.

**Table 1.** Summary of data records, their provenance, and the analytical steps producing each output.

| Record | File | Description | Provenance / Analytical Step | Format | Rows / Files |
|--------|------|-------------|------------------------------|--------|--------------|
| D1 | `data/all_nutrients_active_2025.xlsx` | Observed nutrient concentrations | Compiled from Web of Science literature search, FAO/INFOODS databases, and grey literature sources (see Data Collection) | xlsx | 5,759 measurements from 731 species |
| D2 | `data/fish_shark_phylo_distances_updated.csv` | Pairwise phylogenetic distances | Derived from the Fish Tree of Life (fishtreeoflife.org); scaled to maximum divergence | csv | Square matrix (5,588 × 5,588) |
| M1 | `model/Traces/{Nutrient}_idata_TP.nc` | TP model posterior samples | Bayesian MCMC fitting of TP model to D1, using phylogenetic distances from D2 | NetCDF-4 | 12 nutrients |
| M2 | `model/Traces/{Nutrient}_idata_T.nc` | T model posterior samples | Bayesian MCMC fitting of T model to D1 | NetCDF-4 | 12 nutrients |
| M3 | `model/model_comparison_all_nutrients.csv` | Model comparison results | LOO-CV computed from M1 and M2 posterior samples | csv | 12 nutrients |
| P1 | `data/fishbase_predictions_2026.csv` | Species-level nutrient predictions | Posterior predictions from M1, applied to FishBase trait data | csv | 5,588 species, 12 nutrients |

## Input Data Records

### D1: Observed Nutrient Concentrations

**File:** `data/all_nutrients_active_2025.xlsx`
**Format:** Microsoft Excel (.xlsx)
**Records:** 5,759 measurements from 731 species across 12 nutrients

**Description:** Observed nutrient concentrations from wild-caught fish tissue samples. Data were compiled from three sources: (1) a Thompson Reuters Web of Science search for published fish nutrient values between 1979 and 2022, using the search terms 'content' or 'compos\*', and 'nutrition\* NEAR content NEAR fish\* AND Marine\*'; (2) the FAO/INFOODS food composition for biodiversity databases produced by the Food and Agriculture Organization (FAO) of the United Nations; and (3) additional key informant sources of robust grey literature, developed through snowball questioning of nutrition researchers. Sources were retained where analyses were in English, from wild-caught fish, fully traceable, conducted on fresh samples, and reported as whole body, fillet, muscle, or edible portion. Values were standardized to appropriate units per 100 g (ug, mg, or g depending on nutrient), and differences in sample characteristics (wet, dry, whole, etc.) were recorded for subsequent modelling of potential bias. This dataset expands on the marine samples used in Hicks et al. (2019) (367 species) to include freshwater species and new nutrient analyses of tropical coral reef species.

**Table 2.** Variables in the observed nutrient concentration database (D1).

| Variable | Description | Type | Example values |
|----------|-------------|------|----------------|
| species | Binomial species name (Genus_species) | String | Gadus_morhua |
| spec_code | FishBase species code | Numeric | 69 |
| nutrient | Nutrient type | String | Selenium, Zinc, Protein, Omega_3, Calcium, Iron, Phosphorus, Magnesium, Vitamin_A, Vitamin_B12, Vitamin_D, Vitamin_B9 |
| value | Measured concentration (standardized units per 100 g) | Numeric | |
| sample_size | Number of individuals in sample | Numeric | |
| variance | Reported variance of measurement | Numeric | |
| sample_form | Tissue type analysed | Categorical | muscle, whole, whole_parts, unknown |
| prep_form | Sample preparation method | Categorical | wet, dry, unknown |
| environment | Salinity regime | String | marine, freshwater, mixed |
| author | Lead author of source study | String | |
| year | Publication year of source | Numeric | 1979--2022 |
| title | Title of source publication | String | |
| source | Source database or journal | String | |
| citation | Full citation | String | |

**Table 3.** Sample sizes per nutrient in the observed data (D1) and in the fitted models (from M3).

| Nutrient | Observations (D1) | Species (D1) | Observations (modelled) | Species (modelled) |
|----------|-------------------|--------------|-------------------------|--------------------|
| Protein | 1,038 | -- | 948 | 436 |
| Iron | 895 | -- | 740 | 311 |
| Zinc | 854 | -- | 704 | 296 |
| Calcium | 777 | -- | 643 | 305 |
| Selenium | 537 | -- | 432 | 210 |
| Phosphorus | 433 | -- | 367 | 179 |
| Magnesium | 416 | -- | 355 | 176 |
| Omega-3 | 393 | -- | 329 | 183 |
| Vitamin A | 288 | -- | 263 | 145 |
| Vitamin B12 | 78 | -- | 69 | 59 |
| Vitamin D | 25 | -- | 20 | 13 |
| Vitamin B9 (Folate) | 25 | -- | 20 | 13 |
| **Total** | **5,759** | **731** | **4,890** | -- |

Note: Modelled sample sizes are smaller than the raw data because observations are excluded when species lack phylogenetic or trait data required by the models. The Omega-3 nutrient values represent total omega-3 fatty acid content as reported in source studies.

### D2: Phylogenetic Distance Matrix

**File:** `data/fish_shark_phylo_distances_updated.csv`
**Format:** Comma-separated values (.csv), square matrix (5,588 × 5,588)
**Description:** Pairwise phylogenetic distances derived from the Fish Tree of Life (fishtreeoflife.org) for ray-finned fishes and elasmobranchs. Distances represent evolutionary divergence times, scaled to a maximum distance of 1. Row and column labels are binomial species names. This matrix provides the phylogenetic covariance structure for the Gaussian Process component of the TP model.

## Model Output Records

### M1: MCMC Posterior Samples (TP Model)

**Files:** `model/Traces/{Nutrient}_idata_TP.nc`
**Format:** NetCDF-4 (.nc), ArviZ InferenceData format
**Records:** 12 trace files (all nutrients)

**Description:** Full MCMC posterior samples from the Trophic-Phylogenetic (TP) Bayesian model for each nutrient. The TP model combines species-level continuous traits (trophic level, depth, body size, growth rate, age at maturity), categorical traits (body shape, habitat type, climate zone, feeding mode, salinity regime), sample covariates (tissue type, preparation method), and a Matern 3/2 Gaussian Process over phylogenetic distance (from D2). Each trace file contains:

- **posterior**: Parameter draws from 4 chains x 1000 post-warmup iterations
- **posterior_predictive**: Posterior predictive samples for model checking
- **log_likelihood**: Pointwise log-likelihood for LOO-CV computation
- **observed_data**: Original response variable values

Nutrients: Selenium, Zinc, Protein, Omega-3, Calcium, Iron, Phosphorus, Magnesium, Vitamin A, Vitamin B12, Vitamin D, Vitamin B9 (Folate).

### M2: MCMC Posterior Samples (T Model)

**Files:** `model/Traces/{Nutrient}_idata_T.nc`
**Format:** NetCDF-4 (.nc), ArviZ InferenceData format
**Records:** 12 trace files (all nutrients)

**Description:** Full MCMC posterior samples from the Traits (T) Bayesian model with taxonomic random effects (Order/Family/Genus hierarchy) in place of the phylogenetic Gaussian Process. Otherwise uses the same covariates as the TP model. File structure is identical to TP traces.

Nutrients: Selenium, Zinc, Protein, Omega-3, Calcium, Iron, Phosphorus, Magnesium, Vitamin A, Vitamin B12, Vitamin D, Vitamin B9 (Folate).

### M3: Model Comparison Results

**File:** `model/model_comparison_all_nutrients.csv`
**Format:** Comma-separated values (.csv)
**Records:** 12 rows (one per nutrient)

**Description:** Leave-one-out cross-validation (LOO-CV) comparison between the Trophic-Phylogenetic (TP) model and the Traits (T) model, computed from the posterior samples in M1 and M2. Includes calibration statistics (percentage of observations within 95% highest posterior density intervals) and model fitting metadata.

**Table 4.** Variables in the model comparison results (M3).

| Variable | Description |
|----------|-------------|
| nutrient | Nutrient name |
| n_obs | Number of observations used in model fitting |
| n_species | Number of species used in model fitting |
| TP_pct_in_95 | Percentage of observations within 95% HPD (TP model) |
| TP_loo_elpd | Expected log pointwise predictive density (TP model) |
| TP_loo_se | Standard error of ELPD (TP model) |
| TP_p_loo | Effective number of parameters (TP model) |
| T_pct_in_95 | Percentage of observations within 95% HPD (T model) |
| T_loo_elpd | Expected log pointwise predictive density (T model) |
| T_loo_se | Standard error of ELPD (T model) |
| T_p_loo | Effective number of parameters (T model) |
| loo_diff | Difference in ELPD (positive favours TP) |
| better_model | Model with higher ELPD (TP or T) |
| fit_time_min | Total model fitting time (minutes) |
| status | Fitting status (success/failure) |

## Derived Prediction Records

### P1: Species Predictions

**File:** `data/fishbase_predictions_2026.csv`
**Format:** Comma-separated values (.csv)
**Records:** 5,588 species, 12 nutrients

**Description:** Posterior predicted nutrient concentrations from the TP model (M1) for all FishBase species with available trait data and phylogenetic information. Predictions are for standardized conditions (muscle tissue, wet weight basis). All 12 nutrients are included; predictions for Vitamin B9 (Folate) and Vitamin D, which have only 13 training species each, should be interpreted with caution as they rely on broader phylogenetic extrapolation.

**Table 5.** Variables in the species prediction file (P1).

| Variable | Description | Type |
|----------|-------------|------|
| species | Binomial species name | String |
| Genus | Taxonomic genus | String |
| Family | Taxonomic family | String |
| Order | Taxonomic order | String |
| Class | Taxonomic class (Actinopterygii or Elasmobranchii) | String |
| spec_code | FishBase species code | Integer |
| DemersPelag | Habitat type (demersal, pelagic, etc.) | Categorical |
| EnvTemp | Climate zone (tropical, temperate, etc.) | Categorical |
| environment | Salinity regime (marine, freshwater, mixed) | Categorical |
| Feeding_path | Feeding mode (benthic, pelagic) | Categorical |
| BodyShape | Body shape category | Categorical |
| DepthRangeDeep | Maximum reported depth (m) | Numeric |
| Lmax | Maximum reported length (cm) | Numeric |
| trophic_level | Estimated trophic level | Numeric |
| K | von Bertalanffy growth coefficient (yr-1) | Numeric |
| tm | Age at maturity (years) | Numeric |
| gen_code | Genetic/phylogenetic code | Integer |
| {Nutrient}_median | Posterior median predicted concentration (units per 100 g) | Numeric |
| {Nutrient}_l90 | Lower bound of 90% credible interval | Numeric |
| {Nutrient}_u90 | Upper bound of 90% credible interval | Numeric |

Nutrient predictions included: Selenium, Zinc, Protein, Omega-3, Calcium, Iron, Phosphorus, Magnesium, Vitamin A, Vitamin B12, Vitamin B9 (Folate), Vitamin D.

## Figures

**Table 6.** Summary and per-nutrient diagnostic figures archived in `model/Figures/`.

| File | Description | Generated by |
|------|-------------|--------------|
| Figure2_observed_vs_expected_all.{png,pdf} | Observed vs predicted concentrations (TP model, 12 panels) with calibration bar chart sub-panel | generate_figures.ipynb |
| Figure3_posterior_predictive_check.{png,pdf} | Posterior predictive distributions vs observed data for all TP-modelled nutrients (12 panels) | generate_figures.ipynb |
| FigureS1_LOO_model_comparison.{png,pdf} | LOO-CV comparison of TP vs T models: ELPD values and model preference | generate_figures.ipynb |
| FigureS2_phylogenetic_covariance.{png,pdf} | Posterior decay of phylogenetic covariance (Matern 3/2 kernel) across nutrients | generate_figures.ipynb |
| {Nutrient}_obs_vs_exp_TP.png | Observed vs predicted scatter plot for individual nutrient (TP model) | fit_all_nutrients_full_pipeline.ipynb |
| {Nutrient}_obs_vs_exp_T.png | Observed vs predicted scatter plot for individual nutrient (T model) | fit_all_nutrients_full_pipeline.ipynb |
| {Nutrient}_LOO_comparison.png | LOO-CV comparison between TP and T for individual nutrient | fit_all_nutrients_full_pipeline.ipynb |

## Technical Validation

Model convergence was assessed using the Gelman-Rubin diagnostic (R-hat < 1.01 for all parameters) and effective sample size (ESS > 400 for all parameters). Posterior predictive checks (Figure 3) confirmed that the TP model adequately captured the observed data distribution for all nutrients. Model calibration was assessed by the proportion of observations falling outside 95% highest posterior density intervals (Figure 2, Table 3 in M3); a well-calibrated model should have approximately 5% of observations outside these intervals. Leave-one-out cross-validation using Pareto-smoothed importance sampling (PSIS-LOO) demonstrated superior out-of-sample predictive performance for the TP model compared to the T model for all 12 nutrients (Figure S1, M3).

## Data Citation

When using these data records, please cite:

[Authors]. (Year). Fish nutrient prediction data from Trophic-Phylogenetic Bayesian models. [Repository]. https://doi.org/[DOI]

## Code Availability

The code used to generate these data records is available at https://github.com/mamacneil/FishNutrients. The analysis pipeline is implemented in three Jupyter notebooks: `fit_all_nutrients_full_pipeline.ipynb` (model fitting, comparison, and per-nutrient diagnostics), `predict_from_traces.ipynb` (loads the saved `.nc` traces and generates posterior-predictive nutrient predictions for all FishBase species), and `generate_figures.ipynb` (publication figures and tables). The analysis was performed using Python 3.11.6 with PyMC 5.10 for Bayesian inference and ArviZ 0.16.1 for posterior analysis. Claude Code Opus 4.6 was used to annotate and streamline code for production upload to GitHub.
