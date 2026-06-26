# A/B Testing Analysis — Website Conversion Rate

Statistical analysis of an A/B test comparing a new webpage design (treatment) against
the existing page (control) to determine whether the new design significantly improves
conversion rate.

## Dataset

[A/B Testing Dataset](https://www.kaggle.com/datasets/zhangluyuan/ab-testing) — 294,478 user
sessions randomly assigned to control or treatment groups, with conversion outcomes.

## Data Cleaning

- Identified 1,895 users who appeared in **both** control and treatment groups
  (sampling error) — removed entirely, since their true assigned group could not be determined.
- Removed 1,999 remaining duplicate records (same user, same group).
- Final dataset: 287,397 unique users, balanced across groups (~144K each).

## Methodology

- **H₀**: No difference in conversion rate between control and treatment.
- **H₁**: There is a difference in conversion rate between groups.
- Applied a two-proportion z-test (`statsmodels.stats.proportion.proportions_ztest`)
  with α = 0.05.

## Results

| Group     | Conversion Rate | 95% CI            |
|-----------|------------------|--------------------|
| Control   | 12.02%           | overlapping with treatment |
| Treatment | 11.89%           | overlapping with control   |

**Z-statistic:** -1.11 | **P-value:** 0.27

![A/B Test Results](ab_test_results.png)

## Conclusion

The p-value (0.27) is well above the 0.05 threshold, so we **fail to reject the null
hypothesis**. There is no statistically significant evidence that the new page design
changes conversion rate. The observed difference is consistent with random variation,
not a true effect. **Business recommendation:** do not roll out the new design based on
this experiment alone; consider testing a more differentiated design variant or running
a longer experiment with a larger sample.

## Tech Stack

Python (pandas, numpy, scipy, statsmodels, matplotlib, seaborn), Jupyter Notebook

## What this demonstrates

- Data quality auditing (detecting and correctly handling contaminated experiment groups)
- Hypothesis testing and statistical inference (two-proportion z-test)
- Confidence interval calculation and interpretation
- Translating statistical results into a clear business recommendation
- Data visualization for non-technical stakeholders
