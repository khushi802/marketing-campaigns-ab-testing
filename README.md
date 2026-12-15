# Facebook vs. Google AdWords: Campaign Cost-Effectiveness Analysis

**Which ad platform delivers conversions more cost-effectively, and where should the next marketing dollar go?**

An A/B comparison of two advertising campaigns using 365 days of daily results (2019). The analysis covers cost per conversion, statistical testing, regression, trends, and a budget-reallocation scenario with a clear recommendation.

## Key findings

| Metric (2019) | Facebook | AdWords |
|---|---:|---:|
| Total spend | $32,040 | $49,266 |
| Total conversions | 4,286 | 2,183 |
| **Cost per conversion** | **$7.48** | **$22.57** |
| Click-through rate | 2.02% | 1.28% |
| Conversion rate (per click) | 26.7% | 9.9% |
| Avg. daily conversions | 11.74 | 5.98 |

- **Facebook is about 3x cheaper per conversion** and was cheaper in all 12 months. AdWords took about 54% more spend for half the conversions.
- **The difference is statistically significant and large.** Welch t-test and Mann-Whitney U both give p < 0.001. Facebook gets 5.4 to 6.1 more conversions per day (95% bootstrap CI), Cohen's d = 2.4.
- **The gap appears after the click, not before it.** Cost per click is similar ($1.99 vs. $2.24), but Facebook converts 2.7x more of its clicks.
- **Facebook is improving; AdWords is flat.** Facebook's daily conversions rise by about 2.7 over the year (p < 0.001); AdWords' do not change (p = 0.88).
- **Clicks predict Facebook conversions well.** Linear regression scores R-squared of about 0.78 on held-out days (5-fold CV about 0.74). Clicks and conversions correlate at r = 0.87 on Facebook vs. 0.45 on AdWords.
- **No weekday effect.** Facebook conversions are evenly spread across the week (ANOVA p = 0.77).

## Recommendation

Shift part of the AdWords budget to Facebook, **gradually (about 10% at a time)** while tracking Facebook's cost per conversion. Moving 20% of the AdWords budget adds about 880 conversions a year if Facebook's cost on the extra dollars stays flat, and still adds about 220 if that cost doubles. The move only stops paying off if Facebook's marginal cost per conversion rises to about 3x its current average.

![Cost comparison](images/kpi_comparison.png)
![Monthly cost per conversion](images/monthly_cost_per_conversion.png)
![Budget reallocation scenarios](images/reallocation_scenarios.png)

## Methods

1. **Data preparation:** split each platform into a tidy table, validated completeness (no missing values, duplicates or date gaps), and checked that the spend column matches the dataset's own cost-per-click.
2. **KPI analysis:** spend, conversions, cost per conversion, cost per click, click-through and conversion rates, by platform and by month.
3. **A/B hypothesis test:** Welch t-test (one-sided), with a normality check (Shapiro-Wilk), a Mann-Whitney U test because the data is not normal, a bootstrap confidence interval, and effect size.
4. **Correlation and regression:** Pearson and Spearman correlation; linear regression with a train/test split, cross-validation, residual diagnostics, and a comparison of simple vs. multi-feature models.
5. **Trend and seasonality:** weekday ANOVA, monthly totals, 30-day rolling averages, and trend significance per platform.
6. **Spend analysis:** stationarity checks (ADF) and spend-vs-conversion correlation.
7. **Scenario analysis:** net conversions from moving budget, under different assumptions about Facebook's marginal cost.

## Limitations

- **No revenue data:** this measures cost per conversion, not ROI. A conversion is only profitable if it is worth more than its cost ($7.48 on Facebook, $22.57 on AdWords).
- **Observational data:** the two campaigns may have targeted different audiences, so part of the gap may reflect targeting rather than the platform.
- **One year, daily totals only:** no ad-level, audience or creative data to explain why AdWords converts worse.
- **Reallocation estimates are scenarios,** not forecasts. The data cannot show how Facebook responds to a larger budget.

## Dataset

`marketing_campaign.csv`: 365 daily rows (1 Jan to 31 Dec 2019). For each platform: ad views, clicks, conversions, daily ad cost, click-through rate, conversion rate and cost per click.

## Tools

Python, Pandas, NumPy, SciPy, Statsmodels, Scikit-learn, Matplotlib, Seaborn, Jupyter Notebook.

## How to run

```bash
git clone https://github.com/khushi802/marketing-campaigns-ab-testing.git
cd marketing-campaigns-ab-testing
pip install -r requirements.txt
jupyter notebook AB_Testing_Marketing_Campaigns.ipynb
```

Keep `marketing_campaign.csv` in the same folder as the notebook. Charts are saved to `images/` when the notebook runs.
