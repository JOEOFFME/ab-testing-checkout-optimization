# A/B Testing — E-commerce Checkout Optimization

An end-to-end experimentation and statistical inference project evaluating the impact of a redesigned e-commerce checkout experience on conversion, revenue and user experience.

## Project Objectives

- Design a statistically rigorous A/B experiment.
- Determine sample size using statistical power analysis.
- Validate randomization and data quality.
- Estimate treatment effects and quantify uncertainty.
- Investigate heterogeneous treatment effects.
- Translate statistical findings into actionable business decisions.

## Methodology

| Stage | Methods |
|---|---|
| Experiment Design | Statistical power, MDE, Cohen's h, sample size estimation |
| Data Validation | Sample Ratio Mismatch, chi-square test, data quality audit |
| Primary Analysis | Two-proportion Z-test, confidence intervals |
| Revenue Analysis | Welch's t-test, bootstrap confidence intervals |
| Guardrail Analysis | One-sided non-inferiority testing |
| Subgroup Analysis | Logistic regression, interaction terms, Wald test, likelihood ratio test |
| Decision Making | Business impact projection, risk assessment, rollout strategy |

## Key Results

| Metric | Result |
|---|---|
| Experimental population | 24,000 users |
| Control conversion rate | 9.75% |
| Treatment conversion rate | 11.13% |
| Absolute conversion lift | +1.373 percentage points |
| Relative conversion lift | +14.08% |
| Conversion p-value | 0.000502 |
| Conversion lift 95% CI | [0.600, 2.147] pp |
| Revenue per user lift | +16.53% |
| Checkout duration increase | +0.071 seconds |
| Guardrail margin | 0.15 seconds — Passed |
| Device interaction p-value | 0.0113 — Exploratory |

## Business Impact

For 100,000 future eligible users, the estimated incremental impact is:

- **1,373 additional conversions**
- **119,193 additional monetary units in revenue**
- Conversion impact 95% confidence interval: [600, 2,147]

These projections assume stable treatment effects and a representative future population.

## Final Recommendation

Gradual rollout of treatment B, supported by a statistically significant conversion improvement, positive revenue impact and a successful non-inferiority guardrail test.

The recommendation remains conditional on operational validation and implementation costs.

## Limitations

- The planned sample size of 29,490 users was not reached.
- Statistical power was below the original 80% target.
- Subgroup findings are exploratory.
- Multiple testing adjustments were not performed.
- Long-term effects and incremental profitability require further evaluation.

## Technology Stack

Python, NumPy, Pandas, SciPy, Statsmodels, Matplotlib, Seaborn and Jupyter Notebooks.

## Getting Started

Clone the repository, install the dependencies from requirements.txt and execute the notebooks in sequential order.