# Replication package: Percentile and Percentile-t Bootstrap Confidence Intervals

This repository contains the code and simulation results for:

> Elias, Christopher J. (2015). "Percentile and Percentile-*t* Bootstrap Confidence Intervals: A Practical Comparison." *Journal of Econometric Methods*, 4(1), 153–161. https://doi.org/10.1515/jem-2013-0015

This package is archived at Harvard Dataverse: https://doi.org/10.7910/DVN/E3DF4T. The archive holds the content of this repository at tag `v1.1.0`.

The paper is a Monte Carlo study comparing the empirical coverage of asymptotic, bootstrap percentile, equal-tailed percentile-*t* and symmetric percentile-*t* confidence intervals, using the XY (pairs) and wild bootstrap, in a heteroscedastic linear model and a heteroscedastic random effects panel model.

## Requirements

- MATLAB with the Statistics and Machine Learning Toolbox.
- No other toolboxes or external packages are needed.

Tested with MATLAB R2025a on Windows 11. See [Verification](#verification) for what was tested.

## Contents

| File | Purpose |
|---|---|
| `model_linear.m` | Main script for the heteroscedastic linear model (Section 3.1). One run gives the coverage rates for one sample size. |
| `model_re.m` | Main script for the heteroscedastic random effects model (Section 3.2). One run gives the coverage rates for one cross-section size. |
| `figures.m` | Draws Figures 1–4 from the two results files. |
| `boot_xy.m`, `boot_wild.m` | XY and wild bootstrap for the linear model. |
| `boot_xy_re.m`, `boot_wild_re.m` | XY and wild bootstrap for the random effects model. |
| `percentile.m` | Percentile confidence interval. |
| `percentile_t.m` | Equal-tailed percentile-*t* confidence interval. |
| `percentile_t_2.m` | Symmetric percentile-*t* confidence interval. |
| `hccme.m` | Heteroscedasticity-consistent covariance matrix estimator (Appendix B.1). |
| `crcme.m` | Clustered robust covariance matrix estimator (Appendix B.2). |
| `boot_residual.m`, `boot_residual_re.m` | Residual bootstrap. Not called by the main scripts and not used for the published results. |
| `xdata.csv` | Independent variable data used in every simulation. |
| `results_linear.csv` | Published coverage rates for the linear model (Figures 1 and 2). |
| `results_re.csv` | Published coverage rates for the random effects model (Figures 3 and 4). |

## Data

No external data are used. `xdata.csv` has 5,000 rows and two columns: a constant, and one regressor drawn from the standard lognormal distribution. The same draws are used in every simulation; a run with sample size *n* uses the first *n* rows. The code that generated `xdata.csv` is not included.

## How to replicate

All scripts are run from the repository folder.

### Figures 1–4 from the published results

Run `figures.m`. It has four sections, one per figure, and each section draws over the previous plot. To view each figure, run the script one section at a time (in the MATLAB editor, *Run Section*).

| Figure | Section of `figures.m` | Input |
|---|---|---|
| 1. Linear model, XY bootstrap | Linear Model - XY Bootstrap | `results_linear.csv` |
| 2. Linear model, wild bootstrap | Linear Model - Wild Bootstrap | `results_linear.csv` |
| 3. Random effects model, XY bootstrap | RE Model - XY Bootstrap | `results_re.csv` |
| 4. Random effects model, wild bootstrap | RE Model - Wild Bootstrap | `results_re.csv` |

### The results files

Each row of a results file comes from one run of the corresponding main script. After a run, the coverage rates are in the workspace variable `empiricalcoverage`. The results files were assembled by recording these values run by run; the scripts do not write the files themselves.

**Linear model (`results_linear.csv`, 59 rows).** In `model_linear.m`, set `n` to the sample size and `criticalvalue` to the 0.95 quantile of the *t* distribution with `n - 2` degrees of freedom (`tinv(0.95, n-2)`), then run. The published results use `n = 10, 15, ..., 300`.

**Random effects model (`results_re.csv`, 56 rows).** In `model_re.m`, set `i` to the cross-section size and `criticalvalue` to `tinv(0.95, 5*i - 2)`, then run. The number of time periods is fixed at 5. The published results use `i = 5, 6, ..., 60`.

All other settings are left as they are in the scripts: standard normal errors, heteroscedasticity, the Rademacher wild bootstrap, 999 bootstrap replications, 1,000 Monte Carlo repetitions, a 90% confidence level, and random number seed 7.

Columns of both results files:

| Column | Content | Field of `empiricalcoverage` |
|---|---|---|
| 1 | Sample size *n* (linear) or cross-section size *i* (random effects) | `n` or `i` |
| 2 | Nominal coverage (0.9) | |
| 3 | Asymptotic interval | `asymptotic` |
| 4 | XY bootstrap, percentile | `xy_percentile` |
| 5 | XY bootstrap, equal-tailed percentile-*t* | `xy_percentile_t` |
| 6 | XY bootstrap, symmetric percentile-*t* | `xy_percentile_t_2` |
| 7 | Wild bootstrap, percentile | `wild_percentile` |
| 8 | Wild bootstrap, equal-tailed percentile-*t* | `wild_percentile_t` |
| 9 | Wild bootstrap, symmetric percentile-*t* | `wild_percentile_t_2` |

### Run time

On a 2020s desktop, one run of `model_linear.m` at `n = 180` takes about 1 minute, and one run of `model_re.m` at `i = 26` takes about 1.5 minutes. Run time grows with the sample size.

## Verification

Checked on 18 December 2026 with MATLAB R2025a:

- `model_linear.m` at its default setting (`n = 180`) reproduces the `n = 180` row of `results_linear.csv` exactly.
- `model_re.m` at its default setting (`i = 26`) reproduces the `i = 26` row of `results_re.csv` exactly.
- `figures.m` runs without error.

The other 113 rows of the results files were not re-run.

## Versions

- **v1.0.0** is the code as it was when the paper was published.
- **v1.1.0** is the replication package as archived at Harvard Dataverse: https://doi.org/10.7910/DVN/E3DF4T.
- Changes since v1.0.0:
  - `RandStream.setDefaultStream` was replaced with `RandStream.setGlobalStream` in the two main scripts. The original call was removed from MATLAB and stops the scripts in current releases. The seed and generator are unchanged.
  - Editor backup files (`*.m~`) were removed.
  - Third-party files that the scripts do not call were removed: `matlab2tikz.m`, `matlab2tikzInputParser.m`, `updater.m` and `plotTickLatex2D.m`.
  - `Workbook1.txt`, which no script reads, was removed.
  - This README, a license and a citation file were added.

## Citation

If you use this code, please cite the paper above. Citation metadata is in `CITATION.cff`.

## License

The code is released under the MIT License; see `LICENSE`.
