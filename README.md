# Retail Sales Performance | Power BI Analytics Dashboard

A five-page interactive Power BI dashboard analyzing retail sales, customer purchasing behavior, product and supplier performance, stores, and promotional activity to support business performance monitoring and decision-making.

## Key Findings

| KPI | Result |
|---|---:|
| Total Sales | $3.83 billion |
| Total Orders | 300,000 |
| Total Units Sold | 1.50 million |
| Average Order Value | $12.76K |
| Unique Purchasing Customers | 50,000 |
| Active Stores | 100 |
| Active Suppliers | 200 |

*Figures reflect the full dataset with the Year filter set to All.*

- **Geographic performance:** Mumbai led the four store cities displayed, generating approximately $1.2 billion in sales.
- **Monthly performance:** December 2020 recorded the highest completed-month sales ($83.42 million), while February 2022 recorded the lowest ($72.02 million).
- **Sales growth:** Month-over-month growth peaked at 13.53% in March 2021 and reached its lowest point of −10.40% in February 2022.
- **Customer spending:** Average sales per purchasing customer were approximately $76.73K.

These insights support geographic prioritization, sales trend monitoring and customer performance analysis.

## Dashboard Previews

### 1. Executive Overview

![Executive Overview](Screenshots/01_Overview.png)

Tracks core sales KPIs, monthly performance, leading product categories and geographic sales contributions.

### 2. Sales Trend & Growth Analysis

![Sales Trend](Screenshots/02_Sales_Trend.png)

Analyzes monthly revenue, month-over-month changes and strongest and weakest sales periods.

### 3. Product & Supplier Performance

![Product and Supplier Performance](Screenshots/03_Products_Suppliers.png)

Compares products, categories, suppliers and pricing, with bookmarks for highest- and lowest-selling products by units sold.

### 4. Customer Analysis

![Customer Analysis](Screenshots/04_Customers.png)

Examines purchasing customers by city, geographic revenue, leading customers and monthly registrations.

### 5. Store & Promotion Performance

![Store and Promotion Performance](Screenshots/05_Stores_Promotions.png)

Compares store revenue, order volumes, leading promotions and sales across discount levels.

## Technical Implementation

| Tool / Skill | Application |
|---|---|
| Power BI Desktop | Interactive reports, KPI cards, slicers, navigation and bookmarks |
| Power Query | Data preparation and transformation |
| DAX | Measures, time intelligence, filter context and ranking calculations |
| Data Modeling | Relationships across orders, order items, products, customers, stores, promotions, suppliers and a dedicated calendar table |

## Data Coverage & Limitations

The analysis uses a retail sales dataset covering transactions from January 2020 through January 1, 2024. The original source and nature of the dataset have not been independently verified. Findings should therefore be interpreted within the context of the available data.

- The incomplete January 2024 reporting month is excluded from completed-month trend and growth comparisons but included in overall sales KPIs.
- The analysis focuses on sales performance, not profitability. Promotional sales comparisons do not establish causal effectiveness.

## Explore the Dashboard

**[Download the Interactive Power BI Dashboard (.pbix)](PowerBI/Retail_Sales_Performance.pbix)**

Open the downloaded file in Microsoft Power BI Desktop. Use the Year slicers, page navigation and product-ranking bookmarks to explore the report.

| Repository Folder | Contents |
|---|---|
| `PowerBI/` | Interactive Power BI report (.pbix) |
| `Screenshots/` | Previews of all five dashboard pages |
| `documentation/` | [Data dictionary and relational data model](documentation/data_dictionary.md) |

## Author

**Loretta Fiattor**   
Tax Technology & Transformation | Finance Transformation | Data Analytics & Automation | Notre Dame MBA ’26

[LinkedIn](https://www.linkedin.com/in/loretta-fiattor/) · [GitHub](https://github.com/LorettaFiattor)
