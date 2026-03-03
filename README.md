# Cyber-Spend-Elasticity-Analysis
Modeling daily spend elasticity and marginal efficiency dynamics during Cyber 2024–2025 to inform 2026 event budgeting.

1️⃣ Project Overview
Business Context

Cyber Week drives the highest paid search intensity of the year.
As budgets scale rapidly, diminishing returns risk increases.
This project evaluates:

- How daily spend impacts conversions
- Where marginal efficiency deteriorates
- How elasticity differs by market
- How to inform 2026 budget allocation

2️⃣ Data Scope

- Platform: Google Ads
- Markets: Ohio & Legacy

- Periods:
- Cyber 2024 (Nov 21–Dec 6)
- Cyber 2025 (Nov 18–Dec 4)

- Campaign Scope: Direct-response only (awareness excluded)
- Grain: Daily

Metrics used:
- Spend
- Clicks
- Impressions
- Conversions

3️⃣ Methodology
Data Preparation
- Removed awareness campaigns
- Standardized columns across years
- Aggregated to Day × Market × Year

Derived CPC, CVR, CPOC

Response Curve Modeling
Scatter analysis:
Spend vs Conversions
Spend vs CPOC
Identified saturation zones.

Elasticity Estimation
Used log-log regression:

log(Conversions)=α+βlog(Spend)
β interpreted as short-run Cyber elasticity.
Peak vs Shoulder Analysis

Compared:
CPC
CVR
CPOC
Between peak event days and shoulder days.

4️⃣ Key Findings

Example structure (replace with final numbers):
Legacy maintained efficiency up to ~$15k/day.
Ohio showed diminishing returns beyond ~$10k/day.
Elasticity:
Legacy ≈ 0.45
Ohio ≈ 0.80
Peak days justified higher scaling due to CVR lift.

5️⃣ 2026 Budget Framework

Based on saturation analysis:
Cap Ohio at ~$10–11k/day unless CVR surges.
Allow Legacy scaling up to ~$15k/day.

Prioritize peak-day allocation.

Avoid shoulder over-scaling.
