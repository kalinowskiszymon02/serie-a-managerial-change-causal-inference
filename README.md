# Does Firing the Coach Help? Causal Inference on Serie A

Estimating the short-term effect of a managerial change on team performance in Italian Serie A (2004/05–2017/18), comparing five estimators: naive difference, adjusted OLS, Post-Double-Selection Lasso, Double Machine Learning and Propensity Score Weighting.

**Notebook:** [`notebooks/managerial_dismissal_analysis.ipynb`](notebooks/managerial_dismissal_analysis.ipynb) (all outputs and charts are visible on GitHub, no setup needed)

## Question
Clubs dismiss coaches when results are already bad, so a simple before/after comparison is biased by selection. After accounting for the crisis that triggered the change, does a new coach improve points per match?

## Data
- 10,344 club-match observations, 38 clubs, seasons 2004/05–2017/18
- 157 treated observations (a new coach appointed, ~1.5% of the sample)
- Outcomes: average points per match over the next 5, 10 and 37 matches
- 9 pre-treatment confounders: recent form, league position, relegation pressure, team ability, recent losses and others
- Source: [add link/citation]. See [`data/README.md`](data/README.md).

## Methods
| Method | Idea |
|---|---|
| Naive difference | Outcome on treatment only (baseline) |
| Adjusted OLS | Adds the nine confounders |
| Post-Double-Selection Lasso | Selects controls from both the outcome and treatment models |
| Double ML | Cross-fitted residualisation (Lasso outcome model, logistic treatment model) |
| Propensity Score Weighting | Stabilised inverse-probability weights, clipped at [0.01, 0.99] |

Standard errors are clustered at club level. Covariate balance is checked with standardised mean differences.

## Key results (effect on points per match)
| Method | next 5 | next 10 | next 37 |
|---|---|---|---|
| Naive difference | -0.125* | -0.149** | -0.148** |
| Adjusted OLS | 0.133*** | 0.127*** | 0.138*** |
| PDS-Lasso | 0.132*** | 0.126*** | 0.137*** |
| Double ML | 0.150*** | 0.135*** | 0.133*** |
| PSW | 0.095 | 0.100** | 0.096* |

\*\*\* p<0.01, \*\* p<0.05, \* p<0.10

**Takeaway:** the raw comparison suggests a coach change hurts performance, but this is selection: dismissed teams were already in crisis (0.55 vs 1.40 points per game over their previous four matches). After adjustment the effect turns positive, at about +0.10 to +0.15 points per match, or roughly 4–5 extra points over a season. PSW is smaller and not significant over the shortest horizon, which matches the pattern in Narita, Tena & Detotto (2023).

## Limitations
- Selection on observables only: unobserved confounders (e.g. dressing-room conflict, board pressure) are not controlled for
- Few treated observations, so estimates are sensitive to overlap and specification
- The short-horizon PSW estimate is not statistically significant

## Run it
```bash
pip install -r requirements.txt
# put the data files in data/ (see data/README.md)
jupyter notebook notebooks/managerial_dismissal_analysis.ipynb
```
Tested with Python 3.13.

## Authors
Group project (team of 3), University of Padova (MSc Applied Economics). Published here as a portfolio piece with the agreement of all team members.

## Reference
Narita, K., Tena, J. D., & Detotto, C. (2023). Causal inference with observational data: A tutorial on propensity score analysis. *The Leadership Quarterly*, 34(2), 101678.
