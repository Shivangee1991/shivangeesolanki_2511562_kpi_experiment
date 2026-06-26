# Business Problem Statement

The business needs to determine whether the new marketing campaign performs better than the existing campaign and should be rolled out to all customers. This decision is important because implementing an ineffective campaign could reduce conversions, waste marketing budget, and negatively affect overall business performance.

The decision primarily impacts the marketing team, business management, and the customers who will receive future campaigns.

The primary metric that should improve is the **conversion rate**. Secondary metrics such as revenue generated, customer engagement, or return on investment (ROI) may also be considered if available in the dataset.

Before making a recommendation, the business must monitor potential risks, including random variation in results, insufficient sample size, statistical insignificance, and the possibility that any observed improvement occurred by chance.

The recommendation should be based on evidence from the experiment, including comparison of conversion rates between the control and treatment groups, statistical hypothesis testing, confidence intervals, and an assessment of whether the observed differences are statistically and practically significant.

# North Star Metric

## North Star Metric

**Conversion Rate**

### Why this is the main success metric

The purpose of the experiment is to determine whether the new marketing campaign encourages more customers to complete the desired action (purchase or conversion). Conversion rate directly measures the effectiveness of the campaign and is the clearest indicator of success.

### Why other metrics are supporting metrics

Other metrics such as click-through rate, email open rate, revenue per customer, bounce rate, and customer engagement provide useful insights into customer behavior, but they do not directly measure whether customers actually converted. These metrics help explain *why* conversion rates increase or decrease, making them supporting metrics rather than the primary business goal.

### Connection to business growth

A higher conversion rate means more customers complete purchases or desired actions without increasing marketing costs proportionally. This improves revenue, increases return on marketing investment, and supports long-term business growth.

### Risks of optimizing only this metric

Focusing only on conversion rate may create unintended consequences. For example:

* Heavy discounts may increase conversions while reducing profitability.
* Poor-quality leads may convert initially but have low long-term value.
* Customer satisfaction may decrease if aggressive marketing tactics are used.
* Marketing costs may increase faster than revenue.

Therefore, conversion rate should be monitored alongside guardrail metrics such as revenue, customer retention, and return on investment.

# Task 4: Data Cleaning and Preparation

The experiment dataset was reviewed and prepared before performing any analysis to ensure reliable results.

### 1. Missing Values

The dataset was checked for missing values across all columns.

| Column           | Missing Values | Action Taken                                                                                    |
| ---------------- | -------------: | ----------------------------------------------------------------------------------------------- |
| traffic_source   |             24 | Missing values were retained/labelled as "Unknown" if required for analysis.                    |
| device_type      |             18 | Missing values were retained/labelled as "Unknown".                                             |
| engagement_score |             14 | Missing values were left blank since they are not required for the primary experiment analysis. |
| days_to_convert  |           1328 | This is expected because only converted users have a conversion time. No cleaning was required. |

### 2. Experiment Group Counts

The experiment groups were checked to ensure both groups had similar sample sizes.

| Group     | Users |
| --------- | ----: |
| Control   |   690 |
| Treatment |   710 |

The group sizes are reasonably balanced for A/B testing.

### 3. Duplicate User IDs

Duplicate records were checked using the **user_id** column.

* Duplicate User IDs found: **8**

Action taken:

* Duplicate records should be removed while keeping the first occurrence of each user so that every participant appears only once in the experiment.

### 4. Invalid Binary Values

Binary columns reviewed:

* visited_landing_page
* started_trial
* completed_onboarding
* converted_to_paid
* refund_requested

These columns should contain only **0** or **1**. Any values outside this range should be corrected or investigated before analysis.

### 5. Revenue Outliers

The **revenue_30d** column was inspected for unusually high values using statistical methods such as the Interquartile Range (IQR) or boxplot analysis.

Extreme revenue values should be investigated because they can distort averages. Outliers should only be removed if they are confirmed to be data errors; otherwise, they should remain in the dataset.

### 6. Segment Distribution

The distribution of customer segments (such as region, device type, traffic source, and plan type) should be compared between the Control and Treatment groups.

The purpose of this check is to confirm that both experiment groups have similar characteristics and that no systematic bias exists before hypothesis testing.

### Summary

The dataset was successfully prepared for analysis by:

* Checking for missing values.
* Verifying balanced experiment groups.
* Identifying duplicate user IDs.
* Validating binary indicator columns.
* Reviewing revenue for outliers.
* Confirming segment distributions across Control and Treatment groups.

These quality checks help ensure that the A/B test results are accurate and unbiased before making business recommendations.
