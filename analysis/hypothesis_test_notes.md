# Hypothesis Test Notes

## Metric Being Tested

The primary metric selected for this experiment is **Paid Conversion Rate**.

This metric was chosen because the main objective of the new onboarding campaign is to increase the number of users who become paying customers. It is also the North Star Metric for this analysis.

## Null Hypothesis (H₀)

There is no significant difference in the Paid Conversion Rate between the Control group and the Treatment group.

## Alternative Hypothesis (H₁)

The Treatment group has a higher Paid Conversion Rate than the Control group.

## Type of Test

A **One-tailed Two-Proportion Z-Test** was used because the objective of the experiment is to determine whether the new onboarding campaign performs better than the existing onboarding experience.

## Significance Level

The significance level used for this test is **0.05 (5%)**.

## Reason for Choosing This Metric

Paid Conversion Rate directly measures the percentage of users who become paying customers after completing the onboarding process. Since the business goal is to increase subscriptions, this metric is the most suitable measure of success.

## Interpretation Logic

* If the p-value is less than 0.05, the null hypothesis will be rejected.
* If the p-value is greater than or equal to 0.05, the null hypothesis will not be rejected.

Rejecting the null hypothesis indicates that the Treatment group performed significantly better than the Control group.

## Hypothesis Test Results

### Test Inputs

* Control Group: 693 users with 22 paid conversions
* Treatment Group: 715 users with 50 paid conversions
* Primary Metric: Paid Conversion Rate
* Test Used: One-tailed Two-Proportion Z-Test
* Significance Level: 0.05

### Test Output

* Control Conversion Rate: 3.17%
* Treatment Conversion Rate: 6.99%
* Pooled Proportion: 5.11%
* Standard Error: 0.0117
* Z-Statistic: 3.252
* P-value: 0.00057

## Decision Rule

If the p-value is less than 0.05, reject the null hypothesis. Otherwise, fail to reject the null hypothesis.

## Decision

The p-value (0.00057) is less than the significance level of 0.05. Therefore, the null hypothesis is rejected.

## Business Interpretation

The statistical test shows that the Treatment group achieved a significantly higher Paid Conversion Rate than the Control group. This indicates that the new onboarding campaign was more effective at converting users into paying customers.

Although the primary metric improved, the final recommendation should also consider guardrail metrics such as Refund Rate, Support Ticket Rate, Average Days to Convert, and Average Engagement Score before deciding on a full rollout.
