# CRM Customer Analytics Dashboard (Excel)

An end-to-end CRM analytics project built in Microsoft Excel. It analyzes **500 customers**, **863 orders** and **2,466 customer interactions** to give a single view of sales performance, customer behavior and support quality.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Dataset](#dataset)
- [Data Cleaning and Preparation](#data-cleaning-and-preparation)
- [Dashboard KPIs](#dashboard-kpis)
- [Analysis and Insights](#analysis-and-insights)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Tools and Skills](#tools-and-skills)
- [Repository Structure](#repository-structure)
- [How to Use](#how-to-use)
- [Author](#author)

---

## Project Overview

Businesses collect customer, order and support data in separate places, which makes it hard to see the full picture. This project combines three linked datasets into one Excel workbook and builds an interactive dashboard that answers questions such as:

- How much revenue are we generating, and where does it come from?
- Which customers, cities and categories perform best?
- How much revenue is lost to cancellations and returns?
- How well is the support team resolving and responding to customer queries?

## Objectives

1. Clean and combine customer, order and interaction data.
2. Build KPIs that track sales, customer and support performance.
3. Analyze sales by year, month, category, city and payment method.
4. Understand customer demographics (gender, age group, acquisition channel).
5. Identify problem areas and give actionable business recommendations.

## Dataset

The workbook contains three linked data sheets, all connected through `Customer_ID`.

| Sheet | Records | Description |
|---|---|---|
| `Customer_Data` | 500 | Customer profile, demographics, acquisition channel, total revenue, orders, interactions and average CSAT |
| `Orders_Data` | 863 valid orders | Order date, product category, amount, order status and payment method |
| `Interaction_Data` | 2,466 | Support and engagement records: type, channel, issue category, response and resolution status, satisfaction score |

Other sheets:
- `dashboard`: headline KPIs
- `insights`: pivot tables behind the analysis
- `Read_Me`: field descriptions and data quality notes

### Key Fields

**Customer_Data:** Customer_ID, Customer_Name, Gender, Age, City, Signup_Date, Customer_Type, Acquisition_Channel, Total_Revenue, Orders, Interactions, Avg_CSAT, Last_Delivered_Order, Days_Since_Order, Age_Band

**Orders_Data:** Order_ID, Customer_ID, City, Order_Date, Year, Month, Product_Category, Order_Amount, Order_Status, Payment_Method

**Interaction_Data:** Interaction_ID, Customer_ID, Interaction_Date, Interaction_Type, Channel, Response_Status, Issue_Category, Resolution_Status, Satisfaction_Score, Interaction_Notes

## Data Cleaning and Preparation

- Removed 7 blank order rows.
- Trimmed extra whitespace in customer names.
- Handled "Unknown" values in City (8 customers) and Acquisition_Channel (6 customers).
- Handled missing satisfaction scores when calculating average CSAT.
- Created derived fields: **Age_Band**, **Total_Revenue**, **Orders**, **Interactions**, **Avg_CSAT** and **Days_Since_Order**.
- Calculated sales on **delivered orders only**, so cancelled and returned orders do not inflate revenue.

## Dashboard KPIs

| KPI | Value |
|---|---|
| Total Orders | 863 |
| Total Sales (delivered orders) | ₹67.1 lakh |
| Total Customers | 500 |
| Average Selling Price | ₹8,877 |
| Cancel + Return Rate | 12.4% (107 orders) |
| Revenue Lost | ₹9.5 lakh |
| Average Rating | 3.85 / 5 |
| Resolution Rate | 74% |
| Response Rate | 74% |

## Analysis and Insights

The `insights` sheet contains pivot tables for:

- **Year-wise sales**
- **Month-wise sales** (by year)
- **Category-wise sales**
- **City-wise sales**
- **Payment method analysis**
- **Gender distribution**
- **Age group distribution**

## Key Findings

- **Balanced categories:** Sales are spread fairly evenly across all 6 categories (Electronics, Fashion, Beauty, Home & Kitchen, Services, Grocery), so there is no single-category dependency.
- **Order outcomes:** 87.7% of orders were delivered, 8.6% were cancelled and 3.8% were returned.
- **Inactive customers:** 95 customers (19%) have never placed an order.
- **Support backlog:** 468 interactions are pending and 174 are escalated.
- **Response gap:** 26% of interactions received no response.
- **Customer base:** Customers come from 12 cities and 6 acquisition channels (Walk-in, Email Campaign, Social Media, Website, Google Ads, Referral).
- **Demographics:** The age distribution is fairly even across the 18 to 65 range, with the 36-45 group the largest.

## Recommendations

1. **Reduce cancellations and returns** by reviewing product descriptions, delivery timelines and payment-related issues.
2. **Clear the pending and escalated tickets** and set a response-time target to improve the 74% response and resolution rates.
3. **Run reactivation campaigns** for the 95 customers who have not ordered yet.
4. **Invest in the best-performing acquisition channels** after comparing revenue per channel.

## Tools and Skills

- Microsoft Excel
- Pivot Tables and Dashboard Design
- Formulas and Data Cleaning
- Data Analysis and Business Insights

## Repository Structure

```
├── crm_project.xlsx      # Dataset, pivot tables and dashboard
├── README.md             # Project documentation
└── screenshots/          # Dashboard images (optional)
```

## How to Use

1. Download or clone this repository.
2. Open `crm_project.xlsx` in Microsoft Excel.
3. Go to the `dashboard` sheet for the KPI summary.
4. Go to the `insights` sheet to explore the pivot tables.
5. Refer to `Read_Me` for field definitions.

## Author

**Aishwar Mishra**
[LinkedIn](www.linkedin.com/in/aishwar-mishra-97687723b)
