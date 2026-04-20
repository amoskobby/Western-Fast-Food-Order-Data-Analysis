# 🍽️ Western Fast Food Order Data Analysis — Food Delivery Intelligence Platform

**Decoding Urban Food Demand to Power Smarter, Faster, and More Profitable Delivery Operations**

---

## Project Overview

**Western Fast Food Order Data Analysis** is an end-to-end exploratory data analysis project built on real-world food aggregator order data from a New York City-based food delivery platform. The project goes beyond surface-level reporting — it reverse-engineers the demand signals, revenue patterns, customer behaviours, and operational inefficiencies that determine whether a food delivery business thrives or stalls.

The central problem: **food aggregator platforms generate enormous volumes of transactional data every day, yet most operational decisions are still made on gut instinct.** Western Fast Food Order Data Analysis demonstrates how structured EDA can surface high-value business intelligence across revenue optimisation, demand forecasting, restaurant partnerships, and customer retention.

---

## Problem Statement
West Fast food order, a multi-restaurant food aggregator, collects data on every order — from cuisine type and cost to preparation time, delivery time, customer ratings, and day of week. Despite this richness, key questions remain unanswered:

- Which restaurants and cuisines drive revenue, and which ones are dead weight?
- Why are 38% of customers not leaving feedback?
- Why does delivery take longer on weekdays despite fewer orders?
- How should promotional resources be allocated to maximise ROI?
- What share of the customer base drives repeat order volume?

This project answers all of these questions and translates the findings into concrete, actionable business recommendations.

---

## Project Name & Rationale

> **Western Fast Food Order Data Analysis** — *Where every order tells a story*

The name reflects the project's mission: transforming plate-level transactional data into boardroom-grade metrics. "NYC" anchors it geographically, signalling urban food market complexity and scale.

---

## Dataset

| Attribute | Detail |
|-----------|--------|
| Source | FoodHub order dataset |
| Records | 1,898 orders |
| Features | 9 columns |
| Time Period | Not specified (inferred operational snapshot) |
| Geography | New York City |

### Columns

| Column | Description |
|--------|-------------|
| `order_id` | Unique order identifier |
| `customer_id` | Anonymised customer identifier |
| `restaurant_name` | Name of the restaurant |
| `cuisine_type` | Type of cuisine ordered |
| `cost_of_the_order` | Order cost in USD |
| `day_of_the_week` | Weekday or Weekend |
| `rating` | Customer rating (1–5 or 'Not given') |
| `food_preparation_time` | Time taken by restaurant to prepare (minutes) |
| `delivery_time` | Time taken by delivery person (minutes) |

---

## Repository Structure

```
platemetrics-nyc/
│
├── FoodHub_Analysis_Clean.ipynb     # Main analysis notebook (EDA + advanced analysis)
├── foodhub_order.csv                # Source dataset
│
├── reports/
│   ├── PlateMetrics_Technical_Report.docx      # Technical report (full methodology + findings)
│   └── PlateMetrics_NonTechnical_Report.docx   # Business intelligence report
│
├── slides/
│   └── PlateMetrics_NYC_Advisory_Deck.pptx     # Executive advisory presentation
│
└── README.md                        # This file
```

---

## Analysis Structure (Notebook)

The notebook is structured into 6 major sections:

1. **Setup** — Library imports, data loading
2. **Data Overview & Sanity Checks** — Shape, types, missing values, descriptive stats
3. **Preliminary Questions** — Rating gap quantification, unrated order analysis
4. **Exploratory Data Analysis**
   - *Univariate*: Restaurant distribution, cuisine breakdown, cost distribution, time distributions, day-of-week patterns
   - *Bivariate/Multivariate*: Cost vs cuisine, rating vs cuisine, prep/delivery time by cuisine, weekday vs weekend by cuisine, cost vs delivery time, cost vs rating
5. **Additional Comparative Analysis** — Revenue by cuisine, rating distribution for top restaurants, end-to-end delivery time by cuisine, correlation heatmap
6. **Conclusions & Recommendations** — 7 key findings + 6 business recommendations

---

## Key Findings

| # | Finding |
|---|---------|
| 1 | **71.2% of orders are placed on weekends** — the platform is heavily weekend-dependent |
| 2 | **38.78% of orders are unrated** — a critical feedback and quality monitoring gap |
| 3 | **American cuisine leads by volume** (584 orders, ~31%); Japanese second (470) |
| 4 | **29.24% of orders cost more than $20** — a significant premium revenue segment |
| 5 | **10.54% of orders exceed 60 minutes** end-to-end — a customer experience risk |
| 6 | **Weekday delivery is 5.9 min slower** than weekends despite lower order volume |
| 7 | **Net revenue across 1,898 orders = $6,166.30** via tiered commission structure |
| 8 | **4 restaurants qualify** for high-performance promotional offers |
| 9 | **Top 3 customers placed 13, 10, and 9 orders respectively** — high LTV targets |

---

## Business Recommendations

1. **Implement a post-delivery rating prompt** — reduce the 38.78% unrated gap
2. **Launch weekday incentive campaigns** — flatten the weekend demand spike
3. **Investigate weekday routing inefficiency** — close the 5.9-minute delivery gap
4. **Activate promotions for 4 qualifying restaurants** — Meatball Shop, Shake Shack, Blue Ribbon Sushi, Blue Ribbon Fried Chicken
5. **Issue loyalty vouchers to top 3 customers** — reinforce high-LTV behaviours
6. **Develop cuisine-level pricing strategy** — French/Korean/Mediterranean have high order values but low volumes; consider targeted acquisition campaigns

---

## Technology Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core analysis language |
| pandas | Data manipulation and aggregation |
| matplotlib | Base visualisation |
| seaborn | Statistical data visualisation |
| numpy | Numerical operations |
| Jupyter Notebook | Interactive analysis environment |

---

## How to Run

```bash
# Clone or download the repository
git clone https://github.com/your-username/platemetrics-nyc.git
cd platemetrics-nyc

# Install dependencies
pip install pandas matplotlib seaborn numpy jupyter

# Launch the notebook
jupyter notebook FoodHub_Analysis_Clean.ipynb
```

> Ensure `foodhub_order.csv` is in the same directory as the notebook before running.

---

## Author

**Abdul** | ML Practitioner & Data Scientist  
*Focus: Agricultural & Food Systems Analytics | West Africa & Global Food Markets*  
GitHub: [github.com/Abdul-Pandev](https://github.com/Abdul-Pandev)

---

## License

This project is released for educational and portfolio purposes. Dataset sourced from FoodHub operational records.

---

*Western Fast Food Order Data Analysis — built not to describe data, but to move business.*
