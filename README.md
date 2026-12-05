# aou-sleep-efficiency-race-ses
Code for a cross-sectional All of Us study of racial differences in Fitbit-derived sleep efficiency and the role of education and income (regression, interaction, mediation). No participant data included.


# Racial Differences in Wearable-Derived Sleep Efficiency: The Role of Education and Income

Analysis code for the manuscript:

> Salman B, Khasawneh M, Yassin E, Yassin M, Rodriguez J, Padilla E, Oyervidez D.
> **Racial Differences in Wearable-Derived Sleep Efficiency Are Not Explained by Educational Attainment or Household Income: A Cross-Sectional Analysis of the All of Us Research Program.**
> School of Engineering, Texas A&M International University, Laredo, TX, USA.

## Overview

This cross-sectional study uses Fitbit-derived sleep efficiency from 46,276 White, Black or African American, and Asian adults in the NIH *All of Us* Research Program. It tests whether educational attainment and household income explain racial differences in device-measured sleep efficiency.

Analyses:

- **Sequential linear regression**
  - Model 1: race + age + sex assigned at birth
  - Model 2: Model 1 + educational attainment + household income
  - Model 3: Model 2 + race × education interaction terms
- **Mediation analysis** through educational attainment (product of coefficients, 1,000-resample percentile bootstrap), for the Black vs. White and Asian vs. White contrasts
- **Sensitivity analyses**: heteroscedasticity-consistent (HC3) standard errors, and logistic regression of good sleep efficiency (≥ 85%)
- **Diagnostics**: Breusch–Pagan test, variance inflation factors, Cook's distance, and residual plots

**Main finding:** adjusting for education and income moved the racial differences further from zero rather than attenuating them. Education acted as a weak suppressor, not a mediator, and all differences were small (standardized differences ≤ 0.14).

## Data access

**This repository contains code only. It contains no participant-level data.**

The data are available to registered researchers through the [*All of Us* Researcher Workbench](https://www.researchallofus.org) (Registered Tier) under the program's data access policies. Individual-level data cannot be shared outside the Workbench.

All results derived from this code must follow the *All of Us* Data and Statistics Dissemination Policy, which does not allow participant counts between 1 and 20 to be displayed. Review every output before it leaves the Workbench.

## Requirements

- Python 3
- `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `networkx`, `scikit-learn`

Install inside a Workbench notebook or terminal:

```bash
pip install pandas numpy scipy statsmodels matplotlib networkx scikit-learn
```

## How to run

1. Open a Jupyter environment in the *All of Us* Researcher Workbench.
2. Build the person-level analysis file `sleep_dataset.csv` in `/home/jupyter/workspace/`. It needs one row per participant with these columns: `sleep_efficiency`, `race`, `age`, `sex_at_birth`, `education`, `income`.
3. Run the analysis script:

```bash
python AnalysisCode_v5.py
```

## Outputs

The script writes CSV tables and PNG figures to the working directory, including:

| File | Content |
|---|---|
| `table1_participant_characteristics.csv` | Characteristics of the cohort by race |
| `table2_missing_data_summary.csv` | Missing data by variable |
| `table3_model1_results.csv` | Model 1 coefficients |
| `table4_model2_results.csv` | Model 2 coefficients |
| `table5_model3_results.csv` | Model 3 (interaction) coefficients |
| `table6_attenuation.csv` | Change in race coefficients, Model 1 vs. Model 2 |
| `table7_model_comparison.csv` | R², AIC, BIC, nested F-tests |
| `table8_regression_diagnostics.csv` | Breusch–Pagan, VIF, Cook's distance |
| `table9_mediation_summary.csv` | Total, direct, and indirect effects with bootstrap CIs |
| `table10_logistic_odds_ratios.csv` | Logistic regression odds ratios |
| `table11_sensitivity_summary.csv` | Sensitivity analyses |
| `figure*.png` | Distribution, interaction, forest, residual, and mediation figures |

## Citation

If you use this code, please cite the manuscript above. A full citation and DOI will be added here after publication.

## Acknowledgments

This study used data from the *All of Us* Research Program's Registered Tier Dataset, available to authorized users on the Researcher Workbench. We gratefully acknowledge *All of Us* participants for their contributions, without whom this research would not have been possible. We also thank the National Institutes of Health's *All of Us* Research Program for making available the participant data examined in this study.

## Contact

Bakhita Salman, School of Engineering, Texas A&M International University — bakhita.salman@tamiu.edu
