# Facebook vs. Google Ads: Marketing Campaign Analysis

## Project Overview

This project compares Facebook Ads and Google Ads (AdWords) to find out which platform generated conversions at a lower cost.

The analysis uses one year of daily campaign data from 2019. It compares campaign performance, checks whether the results are statistically significant, studies trends, and estimates what could happen if part of the budget is moved from Google Ads to Facebook Ads.

## Key Results

| Metric (2019) | Facebook Ads | Google Ads |
|---|---:|---:|
| Total ad spend | $32,040 | $49,266 |
| Total conversions | 4,286 | 2,183 |
| Cost per conversion | **$7.48** | **$22.57** |
| Click-through rate | 2.02% | 1.28% |
| Conversion rate | 26.7% | 9.9% |
| Average conversions per day | 11.74 | 5.98 |

### What the Results Show

- Facebook Ads generated conversions at about **one-third of the cost** of Google Ads.
- Facebook had a higher click-through rate and conversion rate.
- Facebook performed better in every month of the year.
- Statistical tests found that the difference in daily conversions was significant.
- Facebook conversions increased over the year, while Google Ads conversions stayed mostly unchanged.
- Clicks were more closely related to conversions on Facebook than on Google Ads.

## Recommendation

Based on this data, Facebook Ads appears to be the more cost-effective platform.

A business could consider moving some of its Google Ads budget to Facebook Ads. It is better to do this gradually, for example, in steps of around 10%, while checking whether Facebook's cost per conversion remains low.

The analysis estimates that moving 20% of the Google Ads budget could generate around 880 additional conversions in a year if Facebook's cost per conversion stays the same. This is an estimate, not a guaranteed result.

## Project Charts

The following charts are created by the notebook:

- `images/kpi_comparison.png` – compares the main campaign results.
- `images/monthly_cost_per_conversion.png` – compares monthly cost per conversion.
- `images/reallocation_scenarios.png` – shows possible results of moving part of the budget.

## Analysis Steps

1. **Data cleaning:** Checked the data for missing values, duplicate records, and missing dates.
2. **Performance comparison:** Compared ad spend, clicks, conversions, and campaign rates.
3. **Statistical testing:** Checked whether the difference in campaign performance was statistically significant.
4. **Correlation and regression:** Studied the relationship between clicks and conversions.
5. **Trend analysis:** Compared monthly performance and checked for weekday patterns.
6. **Budget analysis:** Explored how changes in advertising spend relate to conversions.
7. **Budget scenarios:** Estimated the possible effect of moving part of the Google Ads budget to Facebook Ads.

## Limitations

- The dataset does not include revenue, so this project compares advertising costs and conversions rather than profit or return on investment.
- The two platforms may have targeted different audiences. This could affect the results.
- The data covers only one year and does not include details about individual ads, audiences, or creatives.
- Budget reallocation results are estimates. Actual results may change if Facebook receives a larger budget.

## Dataset

The project uses `marketing_campaign.csv`, which contains 365 daily records from 1 January to 31 December 2019.

The dataset includes ad views, clicks, conversions, advertising cost, click-through rate, conversion rate, and cost per click for both platforms.

## Tools and Libraries

- Python
- Pandas and NumPy
- SciPy and Statsmodels
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/khushi802/marketing-campaigns-ab-testing.git
   ```

2. Open the project folder:

   ```bash
   cd marketing-campaigns-ab-testing
   ```

3. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook AB_Testing_Marketing_Campaigns.ipynb
   ```

5. Open and run the notebook.

**Note:** Keep `marketing_campaign.csv` in the same folder as the notebook. The charts will be saved in the `images/` folder when the notebook runs.
