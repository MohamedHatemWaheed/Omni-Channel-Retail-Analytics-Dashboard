# Omni-Channel-Retail-Analytics-Dashboard
# 📊 Omni-Channel Retail Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-00599C?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-008373?style=for-the-badge)
![Data Modeling](https://img.shields.io/badge/Data_Modeling-412991?style=for-the-badge)

---

# 📌 Project Overview

This project is an end-to-end Business Intelligence solution built with **Power BI** to analyze retail sales, customer behavior, marketing performance, shipping operations, inventory, and product performance.

The dashboard combines data from different business areas into a single interactive report, helping decision-makers monitor KPIs, identify business risks, and make data-driven decisions.

The analysis is based on **50,000+ retail transactions** across multiple countries, sales channels, and product categories.

---

# 🎯 Business Problem

Retail businesses generate large amounts of data every day, but this information is often spread across different departments, making it difficult to understand overall business performance.

The goal of this project was to:

- Build a single interactive dashboard for business monitoring.
- Track sales, profit, and customer behavior.
- Evaluate marketing performance.
- Analyze shipping efficiency.
- Identify products that require attention.
- Provide business recommendations based on data.

---

# 📊 Dashboard Preview

> Add a screenshot of your dashboard here.

```markdown
![Dashboard Preview](images/dashboard_preview.png)
```

---

# 📈 Dashboard Features

The dashboard allows users to:

- Monitor Revenue, Profit, and Profit Margin.
- Track sales performance across countries and cities.
- Compare sales channels.
- Analyze product performance.
- Measure promotion effectiveness.
- Monitor customer returns.
- Compare shipping providers.
- Drill down from country to city level.
- Filter by date, product category, sales channel, and location.

---

# 💡 Executive Insights

## 1. Profit Margin Analysis

Although the business generated **$213.30M** in revenue, profitability is highly dependent on a single product.

### Key Findings

- Total Revenue: **$213.30M**
- Total Profit: **$83.35M**
- Profit Margin: **39%**
- More than **35%** of total profit comes from **Boxing Gloves**.

### Business Impact

Depending heavily on one product increases business risk. Any drop in demand or profitability for this product would have a significant impact on overall performance.

---

## 2. Marketing Performance

The analysis does not support increasing the marketing budget by 25%.

### Key Findings

- Most campaigns cost between **$120K–150K**.
- Most campaigns generate **$6M–7.5M** in revenue.
- Only a small number of campaigns generate more than **$10M**.

### Recommendation

Instead of increasing the total marketing budget:

- Increase investment in high-performing campaigns.
- Reduce spending on campaigns with lower returns.
- Monitor campaign ROI regularly.

---

## 3. Shipping Performance

Express shipping costs more while providing almost the same delivery time as Standard shipping.

### Key Findings

- Express Shipping Cost: **~$10.65 per order**
- Express Delivery Time: **4.90 Days**
- Standard Delivery Time: **4.93 Days**

### Recommendation

Review shipping contracts and reduce unnecessary logistics costs.

---

## 4. Product Performance

Some products generate low profit while belonging to categories with high return rates.

### Products for Review

- Protein Shaker 61
- Drone 119
- Low-performing products in Beauty
- Low-performing products in Home & Kitchen

Products should be reviewed based on:

- Profit contribution
- Return rate
- Customer ratings

---

## 5. Customer Returns

The overall return rate is **6.85%**.

The highest return rates are found in:

- Beauty
- Home & Kitchen

Reducing returns in these categories can improve overall profitability.

---

# 📊 Business Recommendations

Based on the analysis, the following actions are recommended:

- Diversify revenue by growing additional profitable products.
- Reallocate marketing budget toward high-performing campaigns.
- Review products with low profitability and high return rates.
- Improve product quality in high-return categories.
- Review shipping contracts to reduce logistics costs.
- Continue monitoring customer satisfaction and delivery performance.

---

# 🗂 Dataset

The dataset contains information from multiple business areas, including:

- Sales
- Customers
- Products
- Promotions
- Shipping
- Inventory
- Returns
- Geography

More than **50,000 records** were analyzed to build the final dashboard.

---

# 🧠 Data Model

The project follows a **Galaxy Schema** to support multiple fact tables while maintaining high performance.

### Fact Tables

- FactSales
- FactReturns
- FactShipping
- FactInventory
- FactPromotions

### Dimension Tables

- DimDate
- DimCustomer
- DimProduct
- DimStore
- DimGeography

### Modeling Approach

- No direct relationships between fact tables.
- All fact tables connect through shared dimensions.
- Single-direction relationships were used to prevent ambiguous filtering.

> Add your Model View screenshot here.

```markdown
![Data Model](images/data_model.png)
```

---

# 🧹 Data Cleaning

Power Query was used to clean and prepare the data before building the data model.

Main cleaning steps included:

- Removed duplicate customer records.
- Recovered missing email addresses using Self Merge.
- Recalculated missing revenue values.
- Corrected invalid quantity values.
- Fixed shipping outliers.
- Standardized delivery status values.
- Replaced missing return reasons.
- Removed unnecessary spaces and hidden characters.
- Assigned correct data types.
- Configured geographic data categories.

---

# 📐 DAX Measures

## Total Revenue

```DAX
Total Revenue =
SUM(FactSales[TotalAmount])
```

## Total Profit

```DAX
Total Profit =
SUM(FactSales[Profit])
```

## Profit Margin %

```DAX
Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)
```

## Promotion ROI

```DAX
Promotion ROI =
DIVIDE(
    SUM(FactPromotions[PromotionProfit]),
    SUM(FactPromotions[PromotionCost]),
    0
)
```

## On-Time Delivery Rate

```DAX
On Time Delivery Rate % =
DIVIDE(
    CALCULATE(
        COUNT(FactShipping[ShipmentID]),
        FactShipping[DeliveryStatus]="Delivered"
    ),
    CALCULATE(
        COUNT(FactShipping[ShipmentID]),
        FactShipping[DeliveryStatus] IN {"Delivered","Delayed"}
    ),
    0
)
```

---

# 🛠 Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Power BI Service
- Excel

---

# 📁 Repository Structure

```
├── Dashboard/
│   └── Retail_Analytics.pbix
│
├── Images/
│   ├── dashboard_preview.png
│   └── data_model.png
│
├── Documentation/
│   ├── Data_Dictionary.md
│   └── Executive_Insights.pdf
│
└── README.md
```

---

# 🚀 Skills Demonstrated

- Business Intelligence
- Data Analysis
- Dashboard Design
- Data Cleaning
- Data Modeling
- DAX
- Power Query
- KPI Development
- Business Storytelling
- Executive Reporting

---

# 👨‍💻 Author

**Mohamed Hatem Waheed**

- 💼 LinkedIn: *Add your LinkedIn profile*
- 📁 Portfolio: *Add your portfolio link*
- 🐙 GitHub: *Add your GitHub profile*

---

## ⭐ If you found this project helpful, consider giving it a star.
