# KPI Framework & Business Experiment Analysis

## Business Context

A subscription-based digital product company conducted an A/B experiment to evaluate a new onboarding and activation campaign. Users were randomly assigned to either the Control group (existing onboarding experience) or the Treatment group (new onboarding experience). The objective was to determine whether the new onboarding experience improves user conversion and early engagement without negatively affecting important business metrics.

## Dataset Description

The dataset contains user-level experiment data with the following information:

* User ID
* Signup Date
* Experiment Group (Control/Treatment)
* Region
* Device Type
* Traffic Source
* Plan Type
* Landing Page Visit
* Trial Start
* Onboarding Completion
* Paid Conversion
* Revenue
* Refund Request
* Support Ticket
* Engagement Score
* Days to Convert

## North Star Metric

**Paid Conversion Rate**

This is the primary metric because it directly measures the percentage of users who become paying customers, which is the main objective of the onboarding campaign.

## KPI Tree Summary

### North Star Metric

* Paid Conversion Rate

### Primary KPI Drivers

* Landing Page Visit Rate
* Trial Start Rate
* Onboarding Completion Rate

### Guardrail Metrics

* Refund Rate
* Support Ticket Rate
* Average Days to Convert

## Experiment Analysis Approach

The dataset was checked for:

* Missing values
* Duplicate User IDs
* Control vs Treatment group counts
* Invalid binary values
* Revenue outliers
* Segment distribution by Region, Device Type and Plan Type

Summary metrics were calculated separately for the Control and Treatment groups.

## Hypothesis Test Summary

**Null Hypothesis (H₀):**
There is no significant difference in Paid Conversion Rate between the Control and Treatment groups.

**Alternative Hypothesis (H₁):**
The Treatment group has a higher Paid Conversion Rate than the Control group.

**Significance Level:**
0.05

A statistical hypothesis test was performed to evaluate whether the Treatment onboarding experience significantly improved conversion.

## Guardrail Metrics Considered

* Refund Rate
* Support Ticket Rate
* Average Days to Convert
* Engagement Score

These metrics were evaluated to ensure that improvements in conversion did not negatively impact user experience or business performance.

## Final Recommendation

Based on the experiment results, the Treatment onboarding experience showed better overall performance on the primary business metric while maintaining acceptable guardrail metrics. Therefore, the recommendation is to **launch the Treatment onboarding experience**, while continuing to monitor refund rate, support tickets, and engagement after deployment.

## Assumptions and Limitations

* Users were randomly assigned to experiment groups.
* The dataset accurately represents user behaviour.
* The experiment duration is sufficient for analysis.
* External business factors were not considered.

## Screenshots Included

* summary_metrics.png
* hypothesis_test_output.png
* kpi_tree_preview.png
