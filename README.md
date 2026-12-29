# E-Commerce Sales, Delivery & Customer Retention Analytics (Olist)

End-to-end analytics project on ~99.4K real marketplace orders using **Excel, PostgreSQL (SQL), Python, Applied AI (Hugging Face NLP), and Power BI**.

## Business Problem
An e-commerce marketplace faces delivery delays, customer complaints, and low repeat purchases. This project diagnoses **what drives revenue, why ratings drop, where logistics fail, and which customers to retain**.

## Tech Stack
- **Excel:** Initial data audit, deduplication, lookup mapping, baseline Pivot Table checks
- **PostgreSQL (SQL):** 8-table relational schema, `LEFT JOIN`, CTEs, Window Functions (`LAG`, `RANK`)
- **Python (Google Colab):** Data merging without fan-out, EDA, Welch's t-test, RFM segmentation, Cohort retention
- **Applied AI (Hugging Face):** Multilingual sentiment + zero-shot complaint tagging (`n=1,000` stratified sample) with 30-row manual audit
- **Power BI Desktop:** Star Schema data model, DAX measures, 3-page interactive executive dashboard

## Key Findings
- **Revenue & Scale:** 13M BRL revenue across 96K delivered orders (AOV: 137 | Avg Rating: 4.16 | Late Delivery: 8.1%).
- **Delivery Impact (Statistically Proven):** Late orders (~8K; 12.6 avg delivery days) drop customer ratings by **1.73 stars** vs. on-time deliveries (Welch's t-test, p < 0.001).
- **Top Delay Bottlenecks:** Highest late-order volume concentrated in **SP (2,387)**, **RJ (1,664)**, and **MG (637)**.
- **Customer Segments (RFM):** ~25K High-Value customers (`Recent Big Spender` + `Loyal High-Value`), ~22K `At-Risk High-Value`, and ~46K `One-Time / Low-Value`.
- **AI Voice of Customer (n=1,000 stratified sample):** Top complaints are **Late Delivery (42.9%)**, **Damaged / Defective (20.7%)**, **Poor Quality (12.5%)**, and **Wrong / Missing Item (9.6%)**. Manually audited 30 reviews: **90.00% Sentiment Accuracy** | **80.00% Topic Accuracy**.

## Business Recommendations
1. **Fix top 3 delay hubs (SP, RJ, MG):** Tighter carrier SLAs & proactive delay alerts can directly protect ratings and reduce the 42.9% late-delivery complaint share.
2. **Reduce transit damage (20.7% of tagged reviews):** Flag high-defect categories/sellers for packaging audits.
3. **Win back At-Risk High-Value segment (~22K):** Launch targeted retention offers instead of blanket discounts.

## Dashboard Preview
### Page 1 — Executive Overview
[page1_executive_overview.png]

### Page 2 — Delivery & Operations
[page2_delivery_operations.png]

### Page 3 — RFM & AI Voice of Customer
[page3_rfm_ai_insights.png]

## Data Source
[Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
