# 📊 Retail Sales Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on analyzing retail sales transaction data using Python to identify sales trends, understand customer demographics, evaluate product category performance, and generate actionable business insights.

The objective is to transform raw retail data into meaningful information that can support data-driven business decisions.

## 🎯 Project Objectives

- Analyze overall retail sales performance.
- Understand customer demographics based on age and gender.
- Identify top-performing product categories.
- Examine monthly and quarterly sales trends.
- Study relationships between numerical variables.
- Generate actionable business recommendations.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development environment |

## 📂 Dataset Information

The dataset contains **1,000 retail transactions** and the following columns:

- Transaction ID
- Date
- Customer ID
- Gender
- Age
- Product Category
- Quantity
- Price per Unit
- Total Amount

## 🧹 Data Cleaning & Preprocessing

- Checked missing values.
- Checked duplicate records.
- Standardized categorical values.
- Converted transaction dates into datetime format.
- Created customer age groups.
- Prepared data for exploratory analysis.

## 📈 Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Revenue | ₹456,000 |
| Total Transactions | 1,000 |
| Total Customers | 1,000 |
| Total Quantity Sold | 2,514 |
| Average Transaction Value | ₹456 |

## 🔍 Key Analysis & Findings

### 1. Product Category Analysis

Revenue by category:

- Electronics: ₹156,905
- Clothing: ₹155,580
- Beauty: ₹143,515

Electronics generated the highest revenue among the three categories.

### 2. Customer Demographics

Analyzed customer distribution by gender and age groups to understand the demographic composition of retail transactions.

### 3. Correlation Analysis

Price per Unit showed a strong positive relationship with Total Amount (approximately 0.85).

Quantity also showed a positive relationship with Total Amount (approximately 0.37).

### 4. Sales Trends

Monthly and quarterly sales trends were explored through time-based visualizations.

## 💡 Business Recommendations

1. Monitor Electronics category performance and identify opportunities to maintain its revenue contribution.
2. Use customer age and gender insights to improve targeted marketing campaigns.
3. Review pricing and quantity patterns to understand their impact on transaction value.
4. Track monthly and quarterly sales to support inventory and sales planning.

## ⚠️ Dataset Limitations

- The dataset does not contain individual product names, so product-level best-seller analysis is not possible.
- Each Customer ID appears only once, so meaningful repeat-purchase RFM segmentation cannot be performed using this dataset.
- A more detailed transaction-history dataset would support deeper customer segmentation.

## 📁 Project Files

```text
Retail-Sales-EDA-Analysis/
│
├── Retail_Sales_EDA.ipynb
├── retail_sales_cleaned.csv
├── Retail_Sales_EDA_Project_Presentation_Final.pptx
└── README.md
```

## 🏁 Conclusion

This project demonstrates how Python-based exploratory data analysis can help understand retail sales performance, customer demographics, and product category revenue.

By using data cleaning, statistical analysis, and visualization, the project converts raw transaction data into useful business insights and recommendations.

## 👨‍💻 Author

**Nitin Kumar**

B.Tech – Information Technology

Rajkiya Engineering College, Azamgarh

**Project:** Retail Sales Exploratory Data Analysis

**Skills:** Python | Pandas | NumPy | Matplotlib | Seaborn | Data Analysis
