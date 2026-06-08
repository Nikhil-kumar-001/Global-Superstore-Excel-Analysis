# 📊 Global Superstore Sales Analysis & Interactive Dashboard

## 📌 Project Overview

This project analyzes the **Global Superstore Dataset** using Microsoft Excel to uncover business insights related to sales performance, profitability, customer behavior, discount impact, shipping efficiency, regional performance, and growth trends.

The project demonstrates the complete analytics workflow:

- Data Cleaning & Validation
- Exploratory Data Analysis (EDA)
- Pivot Table Analysis
- KPI Development
- Dashboard Design
- Business Insight Generation
- Business Recommendations

The objective was to transform raw transactional data into meaningful insights that can support business decision-making.

---

# 🛠 Tools & Techniques Used

### Microsoft Excel

- Pivot Tables
- Pivot Charts
- Slicers
- KPI Cards
- Conditional Formatting
- Data Validation
- Data Cleaning
- Aggregation Functions
- Interactive Dashboard Design

---

# 📂 Dataset Information

The dataset contains information related to:

- Orders
- Customers
- Products
- Categories
- Sub-Categories
- Regions
- Sales
- Profit
- Discounts
- Shipping Costs
- Shipping Modes
- Order Dates

### Dataset Size

- Total Orders: **51,290**
- Time Period: **2011 – 2014**

---

# 🧹 Data Cleaning & Validation

Before analysis, several data quality checks were performed to ensure data reliability.

## Data Quality Checks

| Validation Check | Result |
|-----------------|---------|
| Missing Values | 0 |
| Negative Sales Records | 0 |
| Invalid Quantity Records | 0 |

## Data Validation Summary

| Metric | Value |
|----------|----------|
| Total Sales | $12,642,502 |
| Average Sales | $246 |
| Maximum Sales | $22,638 |
| Minimum Sales | $0.44 |
| Total Profit | $1,467,457 |
| Average Profit | $28.61 |
| Highest Profit | $8,399.98 |
| Lowest Profit | -$6,599.98 |
| Highest Discount | 85% |
| Lowest Discount | 0% |
| Average Discount | 14% |
| Total Shipping Cost | $1,352,816 |
| Average Shipping Cost | $26 |
| Total Orders | 51,290 |

---

# 📊 Dashboard Overview

The dashboard was designed to provide a high-level view of business performance through interactive slicers and KPI cards.

### KPI Cards Included

| KPI | Value |
|---------|---------|
| Total Sales | $12.64M |
| Total Profit | $1.47M |
| Total Orders | 51,290 |
| Average Discount | 14% |
| Total Shipping Cost | $1.24M |
| Profit Margin | 11.6% |

### Interactive Filters

- Segment
- Region
- Ship Mode
- Year

---

# 📈 Category Analysis

## Sales by Category

| Category | Sales |
|------------|------------|
| Technology | $4.74M |
| Furniture | $4.11M |
| Office Supplies | $3.79M |

## Profit by Category

| Category | Profit |
|------------|------------|
| Technology | $663K |
| Office Supplies | $518K |
| Furniture | $286K |

## Key Findings

- Technology generated the highest sales revenue ($4.74M).
- Technology generated the highest profit ($663K).
- Furniture generated strong sales but comparatively lower profit.
- Technology is the most valuable category from both revenue and profitability perspectives.

---

# 🏆 Sub-Category Analysis

## Top 5 Sub-Categories by Sales

| Sub-Category | Sales |
|-------------|-----------|
| Phones | $1.71M |
| Copiers | $1.51M |
| Chairs | $1.50M |
| Bookcases | $1.46M |
| Storage | $1.13M |

## Top Sub-Categories by Profit

| Sub-Category | Profit |
|-------------|-----------|
| Copiers | $258K |
| Phones | $217K |
| Bookcases | $162K |

## Loss-Making Sub-Category

| Sub-Category | Profit |
|-------------|-----------|
| Tables | -$64K |

## Highest Average Discount

| Sub-Category | Average Discount |
|-------------|------------------|
| Tables | 29% |

## Key Findings

- Phones generated the highest sales revenue.
- Copiers generated the highest profit.
- Tables were the only major loss-making sub-category.
- Tables also received the highest average discount, indicating a strong relationship between excessive discounting and negative profitability.

---

# 🌍 Regional Analysis

## Sales by Region

| Region | Sales |
|---------|---------|
| Central | $2.82M |
| South | $1.60M |
| North | $1.25M |

## Profit by Region

| Region | Profit |
|---------|---------|
| Central | $311K |
| North | $195K |
| South | $140K |

## Lowest Sales Region

| Region | Sales |
|---------|---------|
| Canada | $17K |

## Key Findings

- Central region generated the highest sales revenue.
- Central region generated the highest profit.
- Canada recorded the lowest sales among all regions.
- Central region acts as the primary business growth driver.

---

# 👥 Customer Analysis

## Top Customer by Sales

| Customer | Sales |
|-----------|-----------|
| Tom Ashbrook | $40,488 |

## Top Customer by Profit

| Customer | Profit |
|------------|------------|
| Tamara Chand | $8,673 |

## Top Loss-Making Customer

| Customer | Profit |
|------------|------------|
| Cindy Stewart | -$6,152 |

## Key Findings

- Tom Ashbrook generated the highest sales revenue.
- Tamara Chand generated the highest profit.
- Cindy Stewart generated the highest customer-level loss.
- High sales customers are not always the most profitable customers.
- Tamara Chand appears in both high-sales and high-profit groups, making her one of the most valuable customers.

---

# 🚚 Shipping Analysis

## Shipping Cost by Region

| Region | Shipping Cost |
|---------|---------------|
| Central | $296K |
| South | $169K |
| North | $131K |

## Shipping Cost by Shipping Mode

| Ship Mode | Total Shipping Cost |
|------------|--------------------|
| Standard Class | $615K |
| Second Class | $314K |
| First Class | $308K |
| Same Day | $116K |

## Average Shipping Cost by Shipping Mode

| Ship Mode | Average Cost |
|------------|------------|
| Same Day | $42.94 |
| First Class | $41.05 |
| Second Class | $30.47 |
| Standard Class | $19.97 |

## Key Findings

- Central region incurred the highest shipping cost.
- Standard Class contributed the highest total shipping cost due to shipment volume.
- Same Day shipping had the highest average cost per order.
- Standard Class remained the most cost-efficient shipping method.

---

# 💸 Discount Analysis

## Average Profit by Discount Bucket

| Discount Range | Average Profit |
|---------------|----------------|
| 0-10% | $62.60 |
| 11-20% | $27.61 |
| 21-30% | -$21.88 |
| 31-40% | -$48.86 |
| 40%+ | -$90.13 |

## Key Findings

- Profitability decreases significantly as discount levels increase.
- Discounts above 20% frequently result in losses.
- Discounts above 40% generate the largest average losses.
- Excessive discounting negatively impacts business profitability.

---

# 📅 Time Series Analysis

## Sales Growth by Year

| Year | Sales |
|---------|---------|
| 2011 | $2.26M |
| 2012 | $2.68M |
| 2013 | $3.41M |
| 2014 | $4.30M |

## Profit Growth by Year

| Year | Profit |
|---------|---------|
| 2011 | $249K |
| 2012 | $307K |
| 2013 | $406K |
| 2014 | $504K |

## Key Findings

- Sales increased consistently every year.
- Profit increased consistently every year.
- Technology remained the highest-selling category throughout the period.
- Central region showed strong year-over-year growth.
- Business growth was not primarily driven by increasing discounts, as average discount levels remained relatively stable.

---

# 📦 Order Analysis

## Orders by Category

| Category | Orders |
|------------|------------|
| Office Supplies | 31,273 |
| Technology | 10,141 |
| Furniture | 9,876 |

## Orders by Region

| Region | Orders |
|---------|---------|
| Central | 11,117 |
| South | 6,645 |
| EMEA | 5,029 |

## Orders by Shipping Mode

| Shipping Mode | Orders |
|---------------|---------|
| Standard Class | 30,775 |
| Second Class | 10,309 |
| First Class | 7,505 |
| Same Day | 2,701 |

## Most Ordered Sub-Category

| Sub-Category | Orders |
|--------------|---------|
| Binders | 6,152 |

## Discount Distribution

| Discount | Orders |
|-----------|---------|
| 0% | 29,009 |

## Key Findings

- Office Supplies generated the highest number of orders.
- Central region recorded the highest order volume.
- Standard Class was the most preferred shipping method.
- Binders were the most frequently ordered product category.
- Most orders were placed without discounts.

---

# 🎯 Business Recommendations

### 1. Optimize Discount Strategy

Reduce excessive discounting, especially for the Tables sub-category where profitability is consistently negative.

### 2. Expand Technology Product Offerings

Technology generates both the highest revenue and profit, making it a key growth category.

### 3. Improve Low-Performing Regions

Investigate low-performing markets such as Canada to identify growth opportunities.

### 4. Retain High-Value Customers

Develop loyalty and retention strategies for highly profitable customers such as Tamara Chand.

### 5. Encourage Cost-Efficient Shipping

Promote Standard Class shipping whenever possible to improve overall shipping efficiency.

### 6. Review Loss-Making Customers

Analyze purchasing patterns of loss-generating customers to reduce customer-level profitability risks.

---

# 📌 Executive Summary

The analysis reveals that:

- Technology is the strongest category in both sales and profit.
- Central region is the company's primary revenue and profit driver.
- Phones generate the highest sales while Copiers generate the highest profit.
- Tables are the only major loss-making sub-category.
- Higher discounts significantly reduce profitability.
- Standard Class shipping provides the best cost efficiency.
- Sales and profits increased consistently from 2011 to 2014.
- Customer profitability varies significantly even among high-revenue customers.

---

# 💡 Skills Demonstrated

### Data Cleaning
- Missing Value Analysis
- Data Validation
- Quality Assurance Checks

### Data Analysis
- Exploratory Data Analysis (EDA)
- Customer Analysis
- Sales Analysis
- Profitability Analysis
- Trend Analysis
- Regional Analysis

### Excel Skills
- Pivot Tables
- Pivot Charts
- Slicers
- KPI Cards
- Dashboard Design
- Data Aggregation
- Interactive Reporting

### Business Intelligence
- KPI Development
- Executive Dashboard Creation
- Business Insight Generation
- Recommendation Building
- Data Storytelling

---

# 👨‍💻 Author

**Nikhil**

Aspiring Data Analyst focused on transforming data into actionable business insights through Excel, SQL, Power BI, Python, and Business Analytics.