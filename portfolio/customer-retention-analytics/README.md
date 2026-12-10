# Customer Retention Analytics
## Diagnosing a hypothetical churn increase in an investment-services business

> **Project classification:** Reconstructed business context + fully synthetic dataset and analysis  
> **Domain:** Customer analytics · Financial services · Customer experience  
> **Confidentiality:** No real customer or employer records are used.

## Executive summary

I previously conducted exploratory research into a sudden increase in churn rate at Ativa Investimentos. The underlying records and outcome details are not currently available for publication. The historical data, period, churn definition, root cause, actions, and outcome have not been provided. This case therefore reconstructs the business question and creates a separate synthetic dataset to demonstrate a practical diagnostic workflow.

In the synthetic example, 1,000 customer accounts are observed over a defined illustrative period. The overall churn rate is 12%. The highest illustrative churn appears in the low-engagement segment (22%) and among customers with unresolved service issues (24%). These patterns are intentionally constructed for demonstration; they are not findings about Ativa Investimentos or its customers.

The demonstration recommends validating churn definitions, segmenting behavior, examining service friction and engagement, then testing targeted retention interventions with controlled measurement.

## 1. Business context

**Reconstructed business question:** A financial-services business notices a sudden increase in customer churn and needs to understand where the increase is concentrated and what factors may be associated with it.

This aligns with the user's description of exploratory research into a churn-rate increase. No historical churn rate, customer count, cause, or business result is currently confirmed.

## 2. Objectives

- Define a measurable churn outcome.
- Identify segments with different churn patterns.
- Explore potential relationships between engagement, service experience, and churn.
- Translate diagnostic findings into testable retention actions.
- Establish a measurement plan that avoids confusing correlation with causation.

## 3. Synthetic dataset

The companion file [synthetic-customer-cohorts.csv](./synthetic-customer-cohorts.csv) contains 1,000 illustrative customer records aggregated into cohorts. All counts and rates are synthetic.

| Cohort | Customers | Churned | Churn rate |
|---|---:|---:|---:|
| High engagement | 300 | 18 | 6% |
| Medium engagement | 400 | 48 | 12% |
| Low engagement | 300 | 66 | 22% |
| **Total** | **1,000** | **132** | **13.2%** |

The table above is the correct arithmetic from the CSV cohort counts. The overall synthetic churn rate is 13.2%, not a historical company metric.

A second cut in the dataset groups customers by service-issue status:
- With unresolved issue: 250 customers, 60 churned (24%).
- No unresolved issue: 750 customers, 72 churned (9.6%).

These are deliberately constructed relationships for analytical practice.

## 4. Analytical approach

1. **Define the outcome:** churned accounts divided by eligible accounts in the observation cohort. In a real analysis, specify whether churn means account closure, asset outflow, inactivity, or another business event.
2. **Validate the denominator:** exclude duplicate, ineligible, or newly opened accounts if required by the agreed definition.
3. **Segment:** compare churn by engagement, tenure, product mix, service contact, and customer value—subject to data availability and privacy rules.
4. **Investigate timing:** examine whether churn follows service incidents, product changes, pricing events, or reduced engagement.
5. **Test hypotheses:** use cohort analysis and appropriate statistical methods; do not infer causality from a simple cross-tabulation.
6. **Recommend interventions:** design targeted experiments and measure incremental impact.

## 5. Synthetic findings

| Diagnostic view | Synthetic observation | Possible interpretation to test |
|---|---|---|
| Engagement | Low engagement churn is 22%, versus 6% for high engagement | Reduced engagement may be an early warning signal |
| Service issues | Unresolved-issue cohort churn is 24%, versus 9.6% without unresolved issues | Service friction may be associated with churn |
| Overall | 132 of 1,000 accounts churned (13.2%) | Establish a baseline for this synthetic cohort only |

### Important analytical caution

The dataset is designed to illustrate segment comparisons. It does not establish that low engagement or unresolved service issues caused churn. Tenure, customer objectives, market conditions, portfolio performance, customer value, and other variables could confound the relationship.

## 6. Recommendations

**1. Build a reliable churn measurement layer**
- Agree on the event definition, observation window, eligible population, and reporting cadence.
- Reconcile account-level and customer-level views.
- Monitor both customer count and assets/revenue at risk, where permitted.

**2. Create an early-warning view**
- Track engagement changes, unresolved service requests, repeated contacts, and inactivity.
- Define thresholds only after examining historical distributions and false-positive rates.

**3. Improve service recovery**
- Prioritize unresolved issues and repeated-contact cases.
- Assign clear ownership, expected response times, and escalation paths.
- Measure resolution quality, not only speed.

**4. Test proactive engagement**
- Pilot tailored outreach for customers whose engagement declines.
- Use a holdout group where appropriate to estimate incremental retention.
- Ensure communications are relevant, compliant, and not overly frequent.

## 7. Measurement framework

| KPI | Definition | Use |
|---|---|---|
| Customer churn rate | Churned eligible customers ÷ eligible customers | Core retention outcome |
| Asset attrition | Assets lost from eligible cohort ÷ opening assets | Financial impact |
| Repeat-contact rate | Customers contacting again for same issue ÷ customers with issue | Service friction |
| First-contact resolution | Issues resolved on first contact ÷ eligible issues | Service effectiveness |
| Time to resolution | Elapsed time from case opening to resolution | Operational friction |
| Retention intervention lift | Retention in treatment minus retention in control | Incremental effect |

## 8. Limitations

- Entire dataset is synthetic and has no relationship to actual Ativa customer records.
- No historical company churn rate, customer base, root cause, or outcome is asserted.
- Cohort-level aggregates do not support customer-level modeling.
- Association is not causation.
- Any real deployment would require governance, access controls, privacy review, and validation of the business definition.

## 9. What this case demonstrates

- Translating a sudden KPI movement into a structured diagnostic question.
- Defining the metric before analyzing it.
- Using segmentation to locate where a problem may be concentrated.
- Separating observed patterns from causal explanations.
- Converting findings into testable service and retention actions.

## 10. Validation questions

To convert the reconstructed context into an accurate account of the historical work:
1. Was churn measured by account closure, assets leaving, inactivity, or another definition?
2. What period showed the increase?
3. Which customer segments were affected?
4. Which data sources and analytical methods did you personally use?
5. What cause or contributing factors were identified?
6. What recommendation or action followed, and was impact measured?
