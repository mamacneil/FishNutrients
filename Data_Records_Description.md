# Data Records

## Overview

The data records associated with this work comprise three categories: (1) input data used for model fitting, (2) model output files containing MCMC posterior samples, and (3) derived summary statistics and predictions. All records are stored in a structured repository with the following organization.

## Repository Structure

```
├── Input_Data/
│   ├── all_nutrients_active_2025.xlsx
│   ├── Predictions_all_traits_active_2025.csv
│   └── fish_shark_phylo_distances.csv
│
├── Traces/
│   ├── {Nutrient}_idata_TP.nc
│   └── {Nutrient}_idata_HI.nc
│
├── Posterior_Summaries/
│   ├── {Nutrient}_posterior_summary.csv
│   └── all_nutrients_posterior_summary.csv
│
├── Tables/
│   ├── Table1_TP_model_fit_statistics.csv
│   ├── Table2_LOO_model_comparison.csv
│   ├── Table3_calibration_outside_HPD.csv
│   └── Data_Records_Table.csv
│
├── Predictions/
│   └── fishbase_predictions_2025.csv
│
└── Figures/
    ├── Figure2_posterior_predictive_check.{png,pdf}
    ├── Figure3_LOO_model_comparison.{png,pdf}
    ├── Figure4_observed_vs_expected_all.{png,pdf}
    └── FigureS_phylogenetic_covariance.{png,pdf}
```

## Input Data Records

### D1: Observed Nutrient Concentrations
**File:** `all_nutrients_active_2025.xlsx`
**Format:** Microsoft Excel (.xlsx)
**Description:** Observed nutrient concentrations from fish tissue samples compiled from published literature and databases. Each record represents a single nutrient measurement from a fish sample.

| Variable | Description | Type |
|----------|-------------|------|
| species | Binomial species name (Genus_species) | String |
| nutrient | Nutrient type (Selenium, Zinc, Protein, etc.) | String |
| value | Measured concentration | Numeric |
| sample_size | Number of individuals in sample | Integer |
| variance | Reported variance of measurement | Numeric |
| sample_form | Tissue type (muscle, whole, whole_parts, etc.) | Categorical |
| prep_form | Sample preparation method (wet, dry, etc.) | Categorical |

### D2: Species Trait Data
**File:** `Predictions_all_traits_active_2025.csv`
**Format:** Comma-separated values (.csv)
**Description:** Species-level trait data extracted from FishBase (www.fishbase.org) for all ray-finned fishes and elasmobranchs with available data.

| Variable | Description | Type |
|----------|-------------|------|
| species | Binomial species name | String |
| trophic_level | Estimated trophic level | Numeric |
| DepthRangeDeep | Maximum reported depth (m) | Numeric |
| Lmax | Maximum reported length (cm) | Numeric |
| K | von Bertalanffy growth coefficient (yr⁻¹) | Numeric |
| tm | Age at maturity (years) | Numeric |
| BodyShape | Body shape category | Categorical |
| DemersPelag | Habitat type (demersal, pelagic, etc.) | Categorical |
| EnvTemp | Climate zone (tropical, temperate, etc.) | Categorical |
| Feeding_path | Feeding mode | Categorical |
| environment | Salinity regime (marine, freshwater, mixed) | Categorical |

### D3: Phylogenetic Distance Matrix
**File:** `fish_shark_phylo_distances.csv`
**Format:** Comma-separated values (.csv), square matrix
**Description:** Pairwise phylogenetic distances derived from the Fish Tree of Life (fishtreeoflife.org). Distances represent evolutionary divergence times scaled to maximum distance.

## Model Output Records

### M1-M12: MCMC Posterior Samples
**Files:** `{Nutrient}_idata_TP.nc` (one per nutrient)
**Format:** NetCDF-4 (.nc), ArviZ InferenceData format
**Description:** Full MCMC posterior samples from the Trophic-Phylogenetic (TP) Bayesian model for each nutrient. Each file contains:

- **posterior**: Parameter draws from 4 chains × 1000 post-warmup iterations
- **posterior_predictive**: Posterior predictive samples for model checking
- **log_likelihood**: Pointwise log-likelihood for LOO-CV computation
- **observed_data**: Original response variable values

Nutrients modeled: Selenium, Zinc, Protein, Omega-3, Calcium, Iron, Phosphorus, Magnesium, Vitamin A, Vitamin B12, Vitamin D, Vitamin B9 (Folate)

## Derived Summary Records

### S1: Combined Posterior Summary
**File:** `all_nutrients_posterior_summary.csv`
**Format:** Comma-separated values (.csv)
**Description:** Summary statistics for all model parameters across all nutrients.

| Variable | Description |
|----------|-------------|
| nutrient | Nutrient name |
| parameter | Model parameter name |
| mean | Posterior mean |
| sd | Posterior standard deviation |
| hdi_2.5% | 2.5% quantile of 95% HDI |
| hdi_97.5% | 97.5% quantile of 95% HDI |
| mcse_mean | Monte Carlo standard error of mean |
| mcse_sd | Monte Carlo standard error of SD |
| ess_bulk | Bulk effective sample size |
| ess_tail | Tail effective sample size |
| r_hat | Gelman-Rubin convergence diagnostic |

### S2: Model Fit Statistics
**File:** `Table1_TP_model_fit_statistics.csv`
**Format:** Comma-separated values (.csv)
**Description:** Summary of model fit statistics for the TP model across all nutrients, including sample sizes, key parameter estimates with 95% credible intervals, convergence diagnostics, and LOO-CV statistics.

### S3: Model Comparison Results
**File:** `Table2_LOO_model_comparison.csv`
**Format:** Comma-separated values (.csv)
**Description:** Leave-one-out cross-validation comparison between the Trophic-Phylogenetic (TP) model and the Hicks et al. (2019) hierarchical taxonomic (HI) model.

| Variable | Description |
|----------|-------------|
| Nutrient | Nutrient name |
| TP ELPD | Expected log pointwise predictive density (TP model) |
| TP SE | Standard error of ELPD (TP model) |
| HI ELPD | Expected log pointwise predictive density (HI model) |
| HI SE | Standard error of ELPD (HI model) |
| ELPD Diff (TP-HI) | Difference in ELPD (positive = TP preferred) |
| Better Model | Model with higher ELPD |

### S4: Model Calibration Assessment
**File:** `Table3_calibration_outside_HPD.csv`
**Format:** Comma-separated values (.csv)
**Description:** Assessment of posterior predictive calibration based on the proportion of observations falling outside 95% highest posterior density intervals.

### S5: Species Predictions
**File:** `fishbase_predictions_2025.csv`
**Format:** Comma-separated values (.csv)
**Description:** Predicted nutrient concentrations for all FishBase species with available trait data and phylogenetic information. Predictions are made for standardized conditions (muscle tissue, wet weight basis).

| Variable | Description |
|----------|-------------|
| species | Binomial species name |
| [trait variables] | Species trait values used as predictors |
| {Nutrient}_median | Posterior median predicted concentration |
| {Nutrient}_l90 | Lower 90% credible interval bound |
| {Nutrient}_u90 | Upper 90% credible interval bound |

## Technical Validation

Model convergence was assessed using the Gelman-Rubin diagnostic (R̂ < 1.01 for all parameters) and effective sample size (ESS > 400 for all parameters). Posterior predictive checks confirmed that the TP model adequately captured the observed data distribution for all nutrients. Leave-one-out cross-validation using Pareto-smoothed importance sampling (PSIS-LOO) demonstrated superior out-of-sample predictive performance for the TP model compared to the HI model for most nutrients.

## Data Citation

When using these data records, please cite:

[Authors]. (Year). Fish nutrient prediction data from Trophic-Phylogenetic Bayesian models. [Repository]. https://doi.org/[DOI]

## Code Availability

The code used to generate these data records is available at [repository URL]. The analysis was performed using Python 3.11 with PyMC 5.x for Bayesian inference and ArviZ for posterior analysis.
