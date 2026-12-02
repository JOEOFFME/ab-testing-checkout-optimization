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

![Experiment conversion results](assets/conversion-results.svg)

![Conversion lift and 95% confidence interval](assets/conversion-ci.svg)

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

```bash
git clone https://github.com/JOEOFFME/ab-testing-checkout-optimization.git
cd ab-testing-checkout-optimization
python -m venv .venv
# Activate .venv for your operating system
pip install -r requirements.txt
jupyter notebook
```

Open the notebooks in this sequence:

1. `notebooks/01_design_and_power.ipynb`
2. `notebooks/02_data_audit.ipynb`
3. `notebooks/03_primary_analysis.ipynb`
4. `notebooks/04_secondary_and_guardrails.ipynb`
5. `notebooks/05_decision.ipynb`

The experiment dataset is stored at `data/experiment.csv`. If notebook paths assume a particular working directory, adjust them accordingly. This setup has not been independently executed from a fresh clone.

**Interpretation note:** The results are conditional on the data and experiment assumptions; the forward projections do not guarantee future outcomes.