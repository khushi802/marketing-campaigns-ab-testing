# A/B Testing Marketing Campaigns: Facebook vs AdWords

> A data-driven analysis to compare Facebook and AdWords advertising campaigns based on clicks, conversions, cost-effectiveness, and campaign performance.

---

## 📌 Overview

This project analyzes the performance of two digital advertising campaigns — **Facebook Ads** and **AdWords Ads** — using daily campaign data from 2019.

The objective is to identify which platform performs better in terms of **clicks, conversions, and overall cost-effectiveness**. The analysis combines exploratory data analysis, statistical testing, correlation analysis, linear regression, and time-based analysis to generate actionable marketing insights.

---

## 🎯 Problem Statement

As a marketing agency, the goal is to maximize the **Return on Investment (ROI)** of clients' advertising campaigns.

Two advertising campaigns were conducted on Facebook and AdWords. The objective is to determine:

- Which platform generates more conversions?
- How strongly are clicks related to conversions?
- Is the difference in conversions statistically significant?
- How does campaign performance change over time?
- How does the cost per conversion vary over time?
- Which platform provides better overall campaign performance?

The findings can help marketing teams make better decisions about **budget allocation and campaign optimization**.

---

## 📊 Dataset

The dataset contains **365 daily observations** covering the period from **January 1, 2019 to December 31, 2019**.

It contains performance metrics for both Facebook and AdWords campaigns.

### Key Features

| Feature | Description |
|---|---|
| `Date` | Date of the campaign |
| `Facebook Ad Views` | Number of Facebook ad views |
| `Facebook Ad Clicks` | Number of clicks on Facebook ads |
| `Facebook Ad Conversions` | Number of conversions from Facebook ads |
| `Cost per Facebook Ad` | Cost associated with the Facebook campaign |
| `Facebook Click-Through Rate` | Ratio of clicks to ad views |
| `Facebook Conversion Rate` | Ratio of conversions to clicks |
| `Facebook Cost per Click` | Average cost per Facebook click |
| `AdWords Ad Views` | Number of AdWords ad views |
| `AdWords Ad Clicks` | Number of clicks on AdWords ads |
| `AdWords Ad Conversions` | Number of conversions from AdWords ads |
| `Cost per AdWords Ad` | Cost associated with the AdWords campaign |
| `AdWords Click-Through Rate` | Ratio of clicks to ad views |
| `AdWords Conversion Rate` | Ratio of conversions to clicks |
| `AdWords Cost per Click` | Average cost per AdWords click |

---

## 🛠️ Tools and Technologies

### Programming Language

- Python

### Libraries

- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **SciPy** — Statistical analysis and hypothesis testing
- **Scikit-learn** — Linear regression and model evaluation
- **Statsmodels** — Time-series and cointegration analysis

### Environment

- Jupyter Notebook

---

## 🔬 Methods

The project follows a structured data analysis workflow:

### 1. Data Loading and Preparation

- Loaded the marketing campaign dataset using Pandas
- Inspected the dataset structure and dimensions
- Checked data types
- Converted the `Date` column into datetime format
- Generated descriptive statistics

### 2. Exploratory Data Analysis

Analyzed the distribution and performance of Facebook and AdWords campaigns using:

- Histograms
- Scatter plots
- Descriptive statistics
- Conversion category analysis

### 3. Campaign Performance Comparison

Compared Facebook and AdWords based on:

- Ad views
- Ad clicks
- Ad conversions
- Conversion rates
- Cost-related metrics

### 4. Correlation Analysis

Analyzed the relationship between **ad clicks and conversions** for both platforms.

The observed correlations were:

| Campaign | Clicks vs Conversions |
|---|---:|
| Facebook | **0.87** |
| AdWords | **0.45** |

### 5. Hypothesis Testing

An independent two-sample t-test using Welch's method was performed to determine whether Facebook generated significantly more conversions than AdWords.

**Null Hypothesis (H₀):**

> Facebook does not generate more conversions than AdWords.

**Alternative Hypothesis (H₁):**

> Facebook generates more conversions than AdWords.

### 6. Linear Regression

A linear regression model was developed to analyze whether Facebook ad clicks can be used to predict Facebook conversions.

The model achieved an **R² score of approximately 76.35%**.

### 7. Time-Based Analysis

Facebook conversion trends were analyzed based on:

- Day of the week
- Month
- Monthly conversion trends

### 8. Cost per Conversion Analysis

The cost per conversion was analyzed over time to evaluate campaign cost-effectiveness and identify periods with relatively lower advertising costs per conversion.

### 9. Cointegration Analysis

A cointegration test was performed using Statsmodels to examine the long-term relationship between advertising cost and Facebook conversions.

---

## 💡 Key / Business Insights

- **Facebook generated higher average conversions** than AdWords in the analyzed dataset.
- Facebook had a much stronger relationship between clicks and conversions, with a correlation of **0.87**, compared with **0.45** for AdWords.
- The hypothesis test indicated that the difference in average conversions between Facebook and AdWords was statistically significant.
- The Facebook regression model achieved an **R² of approximately 76.35%**, indicating that clicks explain a substantial portion of the variation in conversions.
- Facebook conversions remained relatively consistent throughout the week, with **Monday and Tuesday generally showing higher conversion levels**.
- Overall Facebook conversions showed an increasing trend across the year, although some months showed lower conversion levels than their neighboring months.
- Cost per conversion varied across months, helping identify periods of comparatively better advertising efficiency.
- The analysis provides evidence of a long-term relationship between advertising expenditure and Facebook conversions.

---

## ▶️ How to Run This Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/marketing-campaigns-ab-testing.git
```
### 2. Navigate to the Project Directory
```bash
cd marketing-campaigns-ab-testing
```
### 3. Install Required Libraries
```bash
pip install -r requirements.txt
```
### 4. Launch Jupyter Notebook
```bash
jupyter notebook
```
### 5. Open the Notebook
```bash
AB_Testing_Marketing_Campaigns.ipynb
```
Make sure the dataset is placed in the same directory as the notebook:
```bash
marketing_campaign.csv
```