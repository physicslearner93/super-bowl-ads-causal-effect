# Touchdowns and Trendlines: Estimating the Effect of Super Bowl Ads

Files
- `nerdwallet_project-students.ipynb`: the fully executed notebook (all outputs and charts visible).
- `nerdwallet.csv`: the Google Trends data provided in the workspace.

Environment: the Udacity project workspace (Python 3, pandas, numpy, statsmodels, scikit-learn, scipy, patsy, matplotlib, seaborn). No extra packages are installed.

Headline result: the preferred weekday-adjusted difference-in-differences estimates +24.9 Google Trends points a day over Feb 10 to 12, 2025 (formal 95% interval 17.0 to 32.8; exploratory placebo-scaled interval 15.7 to 34.1), about 54% above the no-ad counterfactual.

Run order: top to bottom. The placebo cell re-runs every estimator on 66 fake dates and takes about a minute.
