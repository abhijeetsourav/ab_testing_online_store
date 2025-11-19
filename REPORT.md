# A/B Testing Result Analysis: New Recommendation System UI for EU Users

## Executive Summary

This report analyzes the results of an A/B test evaluating a new interface for an improved recommendation system targeted at EU-based users. The experiment aimed to increase total conversion by at least 10% at each stage of the funnel: `product_page → product_cart → purchase`.

The test ran from December 7 to December 21, 2020, involving approximately 9,000 new EU users split into control (Group A) and test (Group B) groups. Despite the expectation of improved conversions, the results show no statistically significant differences between groups, with Group B actually exhibiting slightly lower conversion rates at all funnel stages. The test failed to meet the +10% uplift requirement.

## Experiment Design Summary

### Funnel Definition
The conversion funnel consists of three key stages:
1. **product_page**: User views a product page
2. **product_cart**: User adds product to cart
3. **purchase**: User completes a purchase

Total conversion is calculated as the ratio of users at each stage to users at the first stage (product_page).

### Metrics Used
- **Conversion Rate**: Percentage of users progressing from one funnel stage to the next
- **Uplift**: Percentage change in conversion rate between test and control groups: ((Test - Control) / Control) × 100%
- **Sample Sizes**: Number of unique users per group and stage

### Hypotheses
- **H₀ (Null Hypothesis)**: There is no statistically significant difference in conversion rates between Group A (control) and Group B (test)
- **H₁ (Alternative Hypothesis)**: There is a statistically significant difference in conversion rates between the groups

### Statistical Test Used
Z-test for proportions to compare conversion rates between groups, with α = 0.05 significance level.

### Significance Level & Confidence Intervals
- Significance level: 5% (α = 0.05)
- Confidence intervals: Not explicitly calculated in the analysis, but z-test results indicate no significant differences

## Data Overview

### File Descriptions
- **ab_project_marketing_events_us.csv**: Calendar of marketing events for 2020 (14 events, no overlap with test period)
- **final_ab_new_users_us.csv**: New users who signed up from Dec 7-21, 2020 (61,733 total users, filtered to EU region)
- **final_ab_events_us.csv**: User events from Dec 7, 2020 to Jan 1, 2021 (423,761 events)
- **final_ab_participants_us.csv**: Test participants (18,268 records, 16,666 unique users)

All files are CSV format with no major data quality issues after preprocessing.

### Column Names, Data Types, Sample Sizes
- **final_ab_participants_us.csv**: user_id (object), group (category: A/B), ab_test (category)
- **final_ab_new_users_us.csv**: user_id (object), first_date (datetime), region (category), device (category)
- **final_ab_events_us.csv**: user_id (object), event_dt (datetime), event_name (category), details (object, mostly null)
- **ab_project_marketing_events_us.csv**: name (object), regions (object), start_dt/finish_dt (datetime)

Sample sizes after EU filtering and preprocessing: 8,959 users, 51,848 events.

### EU Filtering Logic
- Filtered new_users to region == "EU"
- Filtered events to test participants and date range Dec 7-21, 2020
- Removed users participating in multiple tests to avoid contamination

## Code & Notebook Summary

The analysis is contained in `ab_testing_online_store_v01.ipynb`, a Jupyter notebook with the following key transformations and methods:

### Transformations
- Data cleaning: Removed duplicates, filled null values in 'details' column with 0
- Filtering: EU users only, test period only, interface_eu_test participants only
- Merging: Combined participants, new users, and events datasets
- Aggregation: Grouped by event_name and group to count unique users per funnel stage

### How Conversions Were Computed
```python
# Example for Group A
df_funnel_A = df_ab_testing[df_ab_testing['group'] == "A"].groupby(['event_name'])['user_id'].nunique()
first_stage_A = df_funnel_A.iloc[0]  # product_page users
df_funnel_A['total_conversion'] = (df_funnel_A['n_users'] / first_stage_A * 100).round(2)
```

### Statistical Methods Applied
- Z-test for proportions using custom `check_hypothesis()` function
- A/A test validation to ensure proper group splitting
- Pivot tables and cross-tabs for user counts per group and event

### Assumptions & Limitations
- Assumes users remain in assigned groups throughout test
- External factor: Test conducted during pre-Christmas period, potentially affecting user behavior
- Some users participated in multiple tests simultaneously (removed during preprocessing)
- 'Buy Now' functionality may allow skipping funnel steps

## Results

### Conversion Rates: Control vs Test

| Funnel Stage | Group A (Control) | Group B (Test) | Uplift |
|--------------|-------------------|----------------|--------|
| product_page | 100.00% | 100.00% | 0.00% |
| product_cart | 30.57% | 28.03% | -8.31% |
| purchase | 31.98% | 28.32% | -11.44% |

*Sample sizes: Group A = 4,521 users, Group B = 4,438 users*

### P-values and Statistical Significance
- product_page: p-value > 0.05 (not significant)
- product_cart: p-value > 0.05 (not significant)
- purchase: p-value > 0.05 (not significant)

All p-values exceed the 0.05 threshold, failing to reject the null hypothesis of no difference between groups.

### Confidence Intervals
Not calculated in the original analysis, but given the lack of statistical significance, confidence intervals would overlap substantially.

### Pass / Fail Conclusion
**FAIL**: The test did not achieve the required ≥10% uplift at any funnel stage. In fact, Group B showed lower conversion rates than Group A at all stages.

## Charts / Visualizations

The repository contains Plotly-based visualizations in the notebook:

1. **Funnel Chart**: Comparing conversion rates between groups
   ```python
   fig = px.funnel(df_funnel_shift, x='total_conversion', y='event_name', color='test_group')
   ```

2. **Daily Events Line Chart**: Showing event volume over time
   ```python
   fig = px.line(tm_events_per_day, x="event_date", y="n_events")
   ```

3. **Device Distribution Pie Chart**: User device breakdown
   ```python
   fig = px.pie(tmp_by_device, values='n_users', names='device')
   ```

To recreate the funnel chart in matplotlib:
```python
import matplotlib.pyplot as plt

stages = ['product_page', 'product_cart', 'purchase']
control_rates = [100, 30.57, 31.98]
test_rates = [100, 28.03, 28.32]

plt.plot(stages, control_rates, label='Control (A)', marker='o')
plt.plot(stages, test_rates, label='Test (B)', marker='o')
plt.title('Conversion Funnel: Control vs Test')
plt.ylabel('Conversion Rate (%)')
plt.legend()
plt.show()
```

## Interpretation & Insights

### Did the new interface improve conversions?
No, the new recommendation system UI did not improve conversions. Group B actually performed worse than Group A at every funnel stage.

### At which stages was the effect strongest/weakest?
- **Strongest negative effect**: purchase stage (-11.44% uplift)
- **Weakest negative effect**: product_page (0.00% uplift, as expected since it's the entry point)

The effect was consistently negative across all stages.

### Any anomalies or unexpected patterns?
- Purchase conversion higher than cart conversion in Group B (28.32% vs 28.03%), suggesting users bypassed the cart via 'Buy Now' functionality
- Overall event volume increased 3x during the test period, likely due to pre-Christmas shopping surge
- No marketing events coincided with the test period, but external seasonal factors may have influenced results

### Practical recommendations for product teams
- Investigate why the new UI performed worse; consider user feedback and usability testing
- The 'Buy Now' feature appears popular - consider optimizing for direct purchase flows
- Test during non-holiday periods to isolate UI effects from seasonal influences

## Recommendations for Product & Experimentation

### 3–5 Actionable Product Recommendations
1. **Conduct user interviews**: Gather qualitative feedback on the new UI to identify pain points
2. **A/B test alternative designs**: Try different recommendation layouts or algorithms
3. **Optimize direct purchase flow**: Since 'Buy Now' is used, enhance this feature
4. **Mobile-first design**: 45% of users are Android-based; ensure UI works well on mobile
5. **Seasonal testing**: Re-run test outside holiday periods to control for external factors

### A/B Testing Improvements
- Increase sample size to detect smaller effects
- Use stratified sampling to ensure balanced device/user type distribution
- Implement proper user bucketing to prevent cross-test contamination
- Add confidence intervals and power analysis to test design
- Monitor for external factors (holidays, marketing campaigns) in test planning

### Data Quality Notes
- Ensure complete user journey tracking, especially for 'Buy Now' purchases
- Validate that users don't see multiple test variants
- Consider implementing user session stitching for more accurate funnel analysis
- Add more granular event tracking (e.g., time spent on page, click patterns)

### Next Steps
1. Re-design the recommendation UI based on user feedback
2. Plan follow-up A/B test with improved methodology
3. Implement better user segmentation and targeting
4. Develop dashboard for real-time experiment monitoring
5. Establish standardized A/B testing framework for future experiments

## Resume-Ready Highlights

### 3 Concise Resume Bullets
- **Led A/B test analysis** for new recommendation system UI targeting 9,000+ EU users, evaluating conversion funnel improvements using statistical hypothesis testing
- **Applied data preprocessing techniques** including user filtering, data merging, and quality checks to ensure valid test results from 50,000+ events
- **Identified test failure** and provided actionable recommendations, including seasonal factor considerations and alternative UI testing strategies

### 4–5 Sentence Elevator Pitch
As a data analyst, I spearheaded the analysis of a critical A/B test evaluating a new recommendation system interface for European users, aiming to boost conversion rates by 10% across the product viewing to purchase funnel. By meticulously preprocessing datasets, applying statistical tests, and uncovering that the new UI actually decreased conversions, I delivered insights that saved potential rollout costs. My recommendations for improved testing methodology and product iterations demonstrated strong analytical skills in experimental design and business impact assessment. This project showcased my ability to translate complex data into strategic product decisions, directly contributing to more effective user experience optimization.
