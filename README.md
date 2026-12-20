# Code for: Percentile and Percentile-t Bootstrap Confidence Intervals

This repository contains the MATLAB code and simulation results for:

> Elias, Christopher J. (2015). "Percentile and Percentile-*t* Bootstrap Confidence Intervals: A Practical Comparison." *Journal of Econometric Methods*, 4(1), 153–161. https://doi.org/10.1515/jem-2013-0015

The paper is a Monte Carlo study comparing the empirical coverage of asymptotic, bootstrap percentile, equal-tailed percentile-*t* and symmetric percentile-*t* confidence intervals, using the XY (pairs) and wild bootstrap, in a heteroscedastic linear model and a heteroscedastic random effects panel model.

## Requirements

MATLAB with the Statistics and Machine Learning Toolbox.

## Contents

| File | Purpose |
|---|---|
| `model_linear.m` | Main script for the linear model (Section 3.1 of the paper). |
| `model_re.m` | Main script for the random effects model (Section 3.2). |
| `figures.m` | Draws Figures 1–4 from the two results files. |
| `boot_xy.m`, `boot_wild.m`, `boot_xy_re.m`, `boot_wild_re.m` | XY and wild bootstrap for the two models. |
| `percentile.m`, `percentile_t.m`, `percentile_t_2.m` | Percentile, equal-tailed percentile-*t* and symmetric percentile-*t* confidence intervals. |
| `hccme.m`, `crcme.m` | Heteroscedasticity-consistent and clustered robust covariance matrix estimators (Appendix B). |
| `boot_residual.m`, `boot_residual_re.m` | Residual bootstrap. Not used for the published results. |
| `xdata.csv` | Regressor data used in every simulation: a constant and one lognormal regressor, 5,000 rows. A run with sample size *n* uses the first *n* rows. |
| `results_linear.csv`, `results_re.csv` | Published coverage rates for the linear model (Figures 1 and 2) and the random effects model (Figures 3 and 4). |

## How to run

Run all scripts from the repository folder.

**Figures 1–4.** Run `figures.m` one section at a time (in the MATLAB editor, *Run Section*). The first section loads the results files; the other four draw one figure each, and each draws over the previous plot.

**Linear model.** In `model_linear.m`, set `n` to the sample size and `criticalvalue` to `tinv(0.95, n-2)`, then run. The paper uses `n = 10, 15, ..., 300`. A run at `n = 180` takes about one minute.

**Random effects model.** In `model_re.m`, set `i` to the cross-section size and `criticalvalue` to `tinv(0.95, 5*i - 2)`, then run. The number of time periods is fixed at 5. The paper uses `i = 5, 6, ..., 60`. A run at `i = 26` takes about a minute and a half.

After a run, the coverage rates are in the workspace variable `empiricalcoverage`. Each run gives one row of a results file; the scripts do not write the results files themselves.

The columns of both results files are: sample size (or cross-section size); nominal coverage; asymptotic interval; then percentile, equal-tailed percentile-*t* and symmetric percentile-*t* for the XY bootstrap; then the same three for the wild bootstrap.

## Notes

- The tag `v1.0.0` is the code as it was when the paper was published.
- Since then, one call in each main script was updated so that the scripts run in current MATLAB releases (`RandStream.setGlobalStream`), and files that the scripts do not use were removed.

## Citation and license

If you use this code, please cite the paper above; the details are in `CITATION.cff`. The code is released under the MIT License; see `LICENSE`.
