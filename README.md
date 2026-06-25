# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business Context

The company introduced a new onboarding and activation campaign for its subscription-based digital product. Users were divided into two groups: the Control group, which received the existing onboarding experience, and the Treatment group, which received the new onboarding campaign.

The main objective of this analysis is to determine whether the new onboarding campaign should be launched based on its impact on user conversion and early engagement. The final recommendation is based on experiment results, guardrail metrics, and statistical testing.

## Dataset Description

The dataset contains user-level experiment data for both the Control and Treatment groups. It includes information related to user behaviour, onboarding progress, paid conversion, revenue, engagement score, support tickets, refund requests, and user segments such as region, device type, and plan type.

## North Star Metric

The selected North Star Metric for this experiment is **Paid Conversion Rate (converted_to_paid)**.

This metric was selected because the main objective of the new onboarding campaign is to increase the number of users who become paying customers. A higher paid conversion rate directly contributes to business growth through increased subscriptions and revenue.

Other metrics such as landing page visits, trial starts, onboarding completion, engagement score, refund rate, and support ticket rate were used as supporting metrics to better understand the experiment results.

Improving only the Paid Conversion Rate without monitoring other metrics could lead to poor customer experience. Therefore, guardrail metrics were also considered before making the final recommendation.

## KPI Tree Summary

A KPI Tree was created to show how the North Star Metric is influenced by key business drivers.

The primary KPI drivers included:

* User Activation
* User Engagement
* Onboarding Experience

Each driver was further divided into supporting sub-drivers to understand the factors affecting paid conversion.

The KPI Tree also included the following guardrail metrics:

* Refund Rate
* Support Ticket Rate
* Revenue per User

This structure helped evaluate both business growth and customer experience.

## Data Preparation

The dataset was reviewed before analysis to ensure data quality.

The following checks were performed:

* Missing values were identified using Excel filters.
* Group counts were verified for both Control and Treatment groups.
* Duplicate user IDs were identified using Conditional Formatting.
* Binary fields were checked for invalid values.
* Revenue outliers were reviewed using the IQR method.
* Region distribution was compared across both experiment groups.

Missing values and duplicate records were documented but retained to preserve the original dataset.

## Experiment Summary

An experiment summary was created to compare the Control and Treatment groups using key business metrics.

The analysis included:

* User Count
* Landing Page Visit Rate
* Trial Start Rate
* Onboarding Completion Rate
* Paid Conversion Rate
* Average Revenue per User
* Average Revenue per Converted User
* Refund Rate
* Support Ticket Rate
* Average Engagement Score
* Average Days to Convert

Additional segment analysis was performed using Region, Device Type, and Plan Type.

PivotTables were used to support the calculations and summary tables were created for easier comparison.

## Experiment Analysis Approach

The analysis started with data quality checks followed by KPI comparison between the Control and Treatment groups.

Paid Conversion Rate was selected as the primary metric. Supporting metrics and guardrail metrics were then reviewed to understand the overall impact of the new onboarding campaign.

Segment analysis was performed using Region, Device Type, and Plan Type to compare experiment performance across different user groups.

Finally, a one-tailed Two-Proportion Z-Test was performed to determine whether the improvement in Paid Conversion Rate was statistically significant.

## Hypothesis Testing

A one-tailed Two-Proportion Z-Test was performed using Paid Conversion Rate as the primary metric.

The Control group achieved a Paid Conversion Rate of **3.17%**, while the Treatment group achieved **6.99%**.

The test produced:

* Z-statistic: **3.252**
* P-value: **0.00057**

Since the p-value was less than 0.05, the null hypothesis was rejected. This indicates that the improvement in Paid Conversion Rate is statistically significant.

## Guardrail Metrics Considered

The experiment was not evaluated using Paid Conversion Rate alone.

The following guardrail metrics were also reviewed:

* Refund Rate
* Support Ticket Rate
* Average Days to Convert
* Average Engagement Score

The Treatment group showed better engagement and faster conversion. However, Support Ticket Rate increased and Refund Rate showed a small increase. These metrics were considered before making the final recommendation.

## Final Recommendation

Based on the experiment results, the recommendation is to **launch the new onboarding campaign for selected user segments**.

The Treatment group showed a statistically significant improvement in Paid Conversion Rate, improved engagement, and faster conversion. However, the higher Support Ticket Rate suggests that a phased rollout is a safer approach while monitoring customer experience.

## Assumptions and Limitations

* The analysis is based on the provided experiment dataset.
* The experiment represents only the available users and observation period.
* Missing values and duplicate user IDs were documented but retained to preserve the original dataset.
* Results may vary if the experiment is repeated with a different user population or over a longer period.

## Screenshots Included

The repository includes the following screenshots:

* KPI Tree Preview
* Summary Metrics
* Hypothesis Test Output
