# ROI Decoded: Marketing Campaign Performance Analysis

## Overview

An Excel analysis of 200,000 marketing campaigns from 2021, asking one question: **where did the money work?**

**[View the dashboard (PDF)](Marketing%20Campaign%20Dashboard.pdf)**

## Objectives

1. Compare return on investment (ROI) across channels.
2. See how the budget is split across campaign types.
3. Compare click-through rate (CTR) across customer segments.
4. Track the number of campaigns launched each month.

## Dataset

Source: [Marketing Campaign Performance Dataset (Kaggle)](https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset)

200,000 rows. It covers company, campaign type, target audience, duration, channel, conversion rate, acquisition cost, ROI, location, language, clicks, impressions, engagement score, customer segment and date.

## Process

1. **Cleaning:** converted acquisition cost from text to numbers and duration to number of days.
2. **New fields:** added CTR (clicks divided by impressions) and month.
3. **Summaries:** used `COUNTIF`, `SUMIF` and `AVERAGEIF`.
4. **Dashboard:** built KPI cards and four charts.

## Key findings

| Measure | Value |
|---|---|
| Campaigns | 200,000 |
| Total acquisition cost | $2.50 billion |
| Average ROI | 5.00 |
| Overall CTR | 9.98% |

- **Facebook** has the highest average ROI (5.02), but all six channels fall between 4.99 and 5.02.
- Each of the five campaign types takes about 20% of the budget.
- CTR is almost the same across segments (9.96% to 10.00%).
- February has the fewest campaigns, in line with it being the shortest month.

## Recommendations

- Do not move large budgets between channels based on these averages alone.
- Test audience, message and timing within each channel.

## Limitations

- The values are very evenly spread, which suggests the data may be simulated. Treat the findings as a demonstration of method.
- The dataset has no revenue column, and it does not define how ROI was calculated.

## Files

| File | Description |
|---|---|
| `Marketing_Campaign_Analysis.xlsx` | Dashboard, summaries and data |
| `Marketing Campaign Dashboard.pdf` | One-page dashboard |
| `marketing_campaign_cleaned.zip` | Cleaned dataset (CSV) |

## Tools

Microsoft Excel

## Author

**Vaibhavi Thakur**
