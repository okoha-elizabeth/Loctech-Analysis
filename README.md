# Loctech Analysis:  Enrollment, Revenue & Completion

## Project Overview
This dashboard transforms raw course data into actionable insights for academic and business stakeholders. It identifies revenue drivers, tracks student progression through the learning funnel, and highlights courses with high drop-off risk.

The project simulates a real-world dataset using Python, models it with a star schema in Power BI, and delivers an interactive report optimized for performance on large datasets.

##  Key Features
1. Executive KPIs: Total Revenue, Total Enrollments, Completion Rate, Drop-off Rate

2. Trend Analysis: Monthly enrollments to identify seasonality and growth patterns

3. Course Breakdown: Revenue and completion rate by course for resource allocation

4. Funnel Analysis: Student status funnel from In Progress - Dropped - Completed

5. Interactive Filtering: Slice by course and status to enable drill-down analysis

## Key Insights and Recommendations 
1. Revenue Concentration: AWS Cloud and Data Analytics account for 43% of total revenue. Recommend prioritizing instructor capacity and marketing for these programs.
2. Completion Gap: 11% completion vs 32% drop-off indicates friction in weeks 3-4 of most courses. Suggest A/B testing on content delivery and support interventions.
3. Funnel Drop-off: 635 of 1,149 students dropped before completion. Highest drop-off in React and Cybersecurity.
4. Seasonality: Peak enrollments in August. Align campaign spend and staff onboarding to this period.

## Future Enhancements
1. Cohort analysis to track retention by intake month
2.  Integration of NPS/CSAT to measure satisfaction impact on completion
3.  Mobile-optimized layout for field use
4.  Deployment to Power BI Service with scheduled refresh via Data Gateway
