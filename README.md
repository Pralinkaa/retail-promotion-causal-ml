# Causal Machine Learning for Retail Promotion Effectiveness & Incremental Sales Estimation

**Author:** Paulina Lange

## Project Overview

Do retail coupons generate incremental sales, or are they simply
distributed to customers who would have spent more anyway?

This project investigates retail promotion effectiveness using
observational customer-level panel data, applied econometrics,
causal inference and machine learning.

It evaluates both treatment effect identification and the
commercial potential of alternative coupon targeting strategies.

## Key Results

| Metric | Result |
|---|---:|
| Customer-period observations | 50,624 |
| Unique customers | 1,582 |
| Campaign periods | 32 |
| Mean absolute SMD before weighting | 0.4131 |
| Mean absolute SMD after overlap weighting | 0.0009 |
| Overlap-weighted treatment effect | +59.93 |
| Estimated relative spending lift | +32.35% |
| ATO 95% confidence interval | [42.84, 77.36] |
| Bootstrap replications | 400 |
| High vs Low uplift contrast p-value | 0.523 |

The positive treatment effect estimates are sensitive to assumptions
regarding unobserved customer heterogeneity. The advanced targeting
model does not establish statistically significant superiority
over simpler alternatives.

## Business Questions

- Do coupon campaigns generate incremental customer spending?
- How does selection bias affect naive promotion performance metrics?
- Which treatment effect estimands are supported by the available data?
- Can causal machine learning identify more responsive customers?
- Do advanced targeting models outperform simple business rules
  under an equal allocation constraint?

## Dataset

The analysis uses the publicly available `couponsretailer` dataset
from the R package `causalweight`.

- 50,624 customer-period observations
- 1,582 retail customers
- 32 campaign periods
- 27 original variables
- Treatment: exposure to at least one coupon
- Outcome: average daily customer spending

Periods 1–24 constitute the development sample.
Periods 25–32 are reserved for out-of-time policy evaluation.

[Dataset documentation](https://search.r-project.org/CRAN/refmans/causalweight/html/couponsretailer.html)

[Original retail dataset on Kaggle](https://www.kaggle.com/datasets/vasudeva009/predicting-coupon-redemption)

## Methodology

1. SQL-based data preparation and validation
2. Exploratory analysis of selection bias
3. Pooled OLS and two-way fixed effects
4. Customer-grouped propensity score cross-fitting
5. Positivity and overlap diagnostics
6. ATE, ATT and overlap weighting diagnostics
7. Effective sample size and covariate balance
8. Customer-clustered bootstrap inference
9. Double Machine Learning with orthogonal scores
10. Identification and specification sensitivity
11. Causal Forest and heterogeneous treatment effects
12. Customer-level uplift validation
13. Out-of-time promotion policy evaluation

## Covariate Overlap and Weighting

The propensity score model achieves a cross-fitted ROC AUC
of 0.9799, revealing substantial treatment assignment separation.

Standard ATE weighting reduces the control-group effective
sample size to only 7.76 observations.

Overlap weighting is therefore selected as the primary
weighting specification, targeting the overlap population
rather than the entire customer population.

![Propensity scores](figures/propensity_overlap.png)

![Covariate balance](figures/covariate_balance.png)

## Treatment Effect Estimation

| Model | Estimated Effect |
|---|---:|
| Naive OLS | 54.91 |
| Two-Way Fixed Effects | -0.35 |
| Overlap Weighting | 59.93 |
| DML: Logistic + Ridge | 60.08 |
| DML: Logistic + Gradient Boosting | 50.73 |
| DML: Gradient Boosting + Gradient Boosting | 55.99 |
| DML with Demographic Controls | 47.67 |
| Overlap-Weighted TWFE | 14.76 |

The sizeable divergence between overlap-weighted estimators
and customer fixed effects highlights sensitivity to
identification assumptions.

These specifications do not necessarily estimate identical
causal parameters.

![Econometric baselines](figures/econometric_baselines.png)

![DML comparison](figures/dml_comparison.png)

## Heterogeneous Treatment Effects

A Causal Forest is trained to investigate variation in
potential coupon responsiveness.

Previous-period spending accounts for 62.56% of the
model's heterogeneity feature importance.

However, independent customer-level validation does not
confirm statistically significant separation between the
highest and lowest predicted uplift groups.

![Causal Forest feature importance](figures/cate_feature_importance.png)

![Uplift validation](figures/gate_validation.png)

## Out-of-Time Policy Evaluation

Three targeting strategies are evaluated over eight held-out
campaign periods under an equal allocation constraint of
316 customers per period.

| Strategy | Estimated Incremental Value | 95% CI |
|---|---:|---|
| Historical Spending | 14.90 | [2.44, 27.37] |
| Random Allocation | 12.38 | [8.46, 16.29] |
| Causal Forest | 7.63 | [-1.23, 16.48] |

Historical spending achieves the highest point estimate.

Causal Forest does not demonstrate statistically significant
superiority over historical spending or random allocation.

![Policy evaluation](figures/policy_evaluation.png)

## Business Recommendations

- Validate promotion incrementality through randomized experiments.
- Prioritize causal identification over predictive accuracy.
- Benchmark complex algorithms against simple targeting rules.
- Incorporate campaign costs, margin and cannibalization before
  making profitability recommendations.
- Avoid extrapolation to customer populations with limited overlap.

## Limitations

- Observational data and potential unmeasured confounding.
- Severe treatment assignment separation.
- Substantial demographic missingness.
- Persistent coupon exposure across campaign periods.
- Potential intertemporal purchasing effects.
- Sensitivity to customer fixed effects.
- Limited evidence of treatment effect ranking performance.
- No direct campaign cost or contribution margin information.

The reported spending effects are expressed in the monetary units
of the source data. They should not be interpreted as verified
incremental profit or population-wide causal revenue.

## Technology Stack

Python, SQL, DuckDB, pandas, NumPy, scikit-learn,
statsmodels, linearmodels, EconML, SciPy and Matplotlib.

## Repository Structure

- Notebook: complete analysis and methodology.
- `figures/`: selected analytical visualizations.
- `results/`: aggregated results and diagnostic tables.
- `requirements.txt`: Python environment dependencies.

## References

- Langen, H. & Huber, M. (2023).
  How causal machine learning can leverage marketing strategies:
  Assessing and improving the performance of a coupon campaign.
  PLOS ONE.
  https://doi.org/10.1371/journal.pone.0278937

- Li, F., Morgan, K. L. & Zaslavsky, A. M. (2018).
  Balancing Covariates via Propensity Score Weighting.
  Journal of the American Statistical Association.
  https://arxiv.org/abs/1609.07494

- Chernozhukov, V. et al. (2018).
  Double/debiased machine learning for treatment and structural parameters.
  The Econometrics Journal.
  https://arxiv.org/abs/1608.00060

- Athey, S. & Wager, S. (2021).
  Policy Learning With Observational Data.
  Econometrica.
  https://doi.org/10.3982/ECTA15732
