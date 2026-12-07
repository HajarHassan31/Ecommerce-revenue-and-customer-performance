# Ecommerce-revenue-and-customer-performance
# Wadi Market: Growing Revenue, Changing Customers, and Emerging Business Risks

**E-commerce Business Performance Analysis | 2023–2025**

## Project Overview

What if a company's revenue looked impressive, but the numbers behind it could not be fully trusted?

This project explores the business performance of Wadi Market, a fictional Riyadh-based e-commerce retailer operating through three sales channels: Web, App, and Marketplace.

Although the business experienced year-over-year revenue growth, leadership needed a clearer understanding of what was driving that growth, how customers were behaving, and whether the reported financial figures were reliable.

The objective was to transform complex transactional data into a consistent set of business metrics, uncover performance patterns, and provide actionable recommendations to support better business decisions.

## The Business Challenge

The analysis was built around several important business questions:
- How fast is revenue growing?
- What is the average order value (AOV)?
- Which sales channels contribute most to revenue?
- How concentrated is revenue among high-value customers?
- Are customers returning to make additional purchases?
- What is the financial impact of product returns and order cancellations?
- Can the reported revenue figures be trusted?

### A Critical Data Quality Issue

A previous analysis overstated revenue by 40% because order items were joined directly with payment records.

Since an order could have multiple payment transactions due to split payments, this created duplicated order values.

Before analyzing business performance, I addressed this issue by aggregating order values and payment transactions separately at the order level before joining them.

This ensured that the analysis was built on a more reliable revenue foundation.

## Dataset & Data Sources

The project uses six interconnected business datasets:
- Orders
- Order Items
- Payments
- Returns
- Customers
- Products & Categories

The datasets cover business transactions and customer activity from 2023 to 2025.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL / PostgreSQL | Data inspection, transformation, aggregation, reconciliation, and business metric calculations |
| Power BI | Interactive dashboard development and business performance visualization |
| Microsoft Excel | Supporting raw data inspection and cross-checking records |

## Analytical Approach

The analysis followed a structured business-focused workflow.

### 1. Data Inspection & Validation
- Reviewed the available datasets and their relationships.
- Examined order statuses and payment records.
- Identified multiple payment transactions per order.
- Investigated data quality risks that could affect revenue calculations.

### 2. Revenue Definition & Reconciliation
- Established a consistent revenue scope using Paid, Shipped, and Delivered orders.
- Aggregated order values and payment transactions separately at the order level.
- Prevented duplicated revenue caused by split-payment joins.
- Calculated net revenue after subtracting processed return refunds within the defined revenue scope.

### 3. Business Performance Analysis
Analyzed the following areas:
- Revenue trends and year-over-year growth.
- Average Order Value (AOV).
- Revenue contribution and performance by sales channel.
- Returns and cancellations.
- Customer revenue concentration.
- Repeat purchase behavior and customer retention.

### 4. Dashboard Development
Developed a Power BI dashboard to communicate the findings through business-focused KPIs and visualizations.

## Key Findings

### 1. Revenue Growth
Revenue increased consistently across the three-year period.

| Year | Revenue |
|---|---:|
| 2023 | SAR 2.04M |
| 2024 | SAR 2.77M |
| 2025 | SAR 4.01M |

Revenue grew by approximately 36.0% in 2024 and 45.0% in 2025.

### 2. Changing Channel Performance
- Web remained the largest revenue channel, although its revenue share declined from 69.2% to 51.4%.
- App revenue share increased from 20.9% to 38.2%.
- In 2025, App order volume slightly exceeded Web order volume.

### 3. Customer Revenue Concentration
- The top 10% of customers generated 54.4% of total revenue.
- The top 20% contributed 70.5%.
- The bottom 50% contributed only 7.6%.

This highlights the importance of managing high-value customer relationships while developing the broader customer base.

### 4. Returns & Cancellations
- Grocery & Gourmet recorded the highest return rate at 5.9%.
- Electronics generated the highest departmental refund value at SAR 280,583.25.
- App and Web cancellation rates increased again in 2025, while Marketplace cancellations continued to decline.

### 5. Repeat Purchase Behavior
| Cohort | Lifetime Repeat Rate | 90-Day Repeat Rate |
|---|---:|---:|
| 2023 | 94.4% | 68.5% |
| 2024 | 89.2% | 60.1% |
| 2025 | 59.4% | 48.1% |

**Important:** The 2025 cohort is subject to right-censoring because customers had less observation time to make a second purchase before the dataset ended. Therefore, its lifetime repeat rate should not be directly compared with earlier cohorts without considering this limitation.

## Business Recommendations

1. **Protect High-Value Customers:** Strengthen relationships with key customers while expanding the broader customer base.
2. **Improve Customer Retention:** Introduce targeted second-purchase campaigns and monitor repeat purchase behavior using consistent observation windows.
3. **Optimize Channel Performance:** Support the growing App channel while maintaining Web's strong revenue contribution.
4. **Reduce Return Impact:** Investigate the high return frequency in Grocery & Gourmet and the significant refund value associated with Electronics.
5. **Strengthen Financial Reporting:** Standardize revenue definitions and improve reconciliation across transactional tables.
6. **Monitor Sustainable Growth:** Evaluate revenue, AOV, retention, returns, and cancellations together.

## Project Deliverables

- SQL analysis using PostgreSQL.
- Power BI business performance dashboard.
- Business-focused case study documenting the analytical process, findings, and recommendations.

## Key Takeaway

Strong revenue growth does not tell the whole business story.

Understanding where revenue comes from, how customers behave, and whether financial metrics are reliable is essential for evaluating business performance.

This project demonstrates how data validation, structured SQL analysis, and business-focused visualization can turn complex transactional data into actionable insights.

---

**Prepared by: Hajar Hassan**

Data Analyst | SQL | PostgreSQL | Power BI | Business Analysis
