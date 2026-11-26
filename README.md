# Did NerdWallet's 2025 Super Bowl Ad Raise Search Interest?

**Business question:** How much extra branded search interest did the ad cause, once normal weekly and holiday patterns are removed?

## Key findings

- The preferred model estimates +24.9 Google Trends points a day over February 10 to 12, 2025, about 54% above the no-ad counterfactual.
- The formal 95% interval is 17.0 to 32.8. A wider, exploratory placebo-scaled interval is 15.7 to 34.1. Both exclude zero.
- Most of the rise is on day one (about +58 points, roughly double a normal Monday). Days two and three are inside normal variation.
- Event study (24.5) and two synthetic controls (25.6 and 25.7) agree. The estimate held between 22.8 and 26.5 across pre-periods of 28 to 101 days.
- Interrupted time series, with no control group, gave a smaller result (13.7) whose cautious interval includes zero. It was biased upward on fake dates, so I ruled it out.

## What I did

- Compared NerdWallet searches with three related searches: credit card points, travel credit card, best savings account.
- Fit interrupted time series, difference-in-differences, event study and Lasso synthetic control models on a 90-day pre-period.
- Found the simple difference-in-differences fails on weekday patterns, so I added weekday effects.
- Re-ran every method on 66 fake event dates. I chose the model with the lowest placebo error (RMSE 4.76).
- Tested sensitivity to window length, dropped controls and the ad's online pre-release.
- Stated limits: a three-day window, three controls, and an unexplained one-day shift in the spike date.

## Tools

Python, pandas, statsmodels, scikit-learn, matplotlib.

## Files

| File | What it is |
|---|---|
| `Super_Bowl_Ad_Causal_Impact/nerdwallet_project-students.ipynb` | Completed notebook with outputs, charts and executive summary |
| `Super_Bowl_Ad_Causal_Impact/nerdwallet.csv` | Daily Google Trends data, provided by Udacity |
| `Super_Bowl_Ad_Causal_Impact/README.md` | Original run notes |
| `NOTICE.md` | Terms of use |

## How to view

Open the notebook on GitHub, or in Jupyter. Outputs are saved. The executive summary is at the top.

## About this project

Completed for the Udacity Applied Statistics Nanodegree (passed project review, November 2026). Starter materials and project specifications belong to Udacity. The analysis and write-up are my own. See NOTICE.md. If you are a current Udacity student, do not copy this work; submitting it is a violation of the Udacity Honor Code.
