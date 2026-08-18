# 📈 Amazon India Sales Data Analysis using Python

> ### 📷 Project Preview

<p align="center">
  <img src="images/cover.png.png" alt="Amazon India Sales Analysis" width="1000"/>
</p>

---

## 📌 Project Overview

This project presents a comprehensive Exploratory Data Analysis (EDA) of Amazon India sales data using Python.

The analysis focuses on uncovering meaningful business insights, identifying sales trends, understanding customer purchasing behavior, evaluating product and regional performance, and analyzing fulfillment operations.

The project transforms raw transactional data into actionable insights through data cleaning, preprocessing, feature engineering, statistical analysis, visualization, and AI-assisted exploratory analysis.

---

## 🎯 Project Objectives

- Analyze sales and revenue trends.
- Identify high-performing product categories and sizes.
- Analyze geographical sales distribution across Indian states and cities.
- Evaluate Amazon and Merchant fulfillment performance.
- Understand B2B vs B2C transaction patterns.
- Identify major revenue and quantity drivers.
- Analyze order and courier status.
- Discover customer purchasing patterns across months and days.
- Perform AI-powered exploratory analysis using advanced visualizations.

---

## 📦 Dataset Overview

The dataset contains Amazon India sales transactions recorded between **March 2022 and June 2022**.

### Dataset Statistics

- **Raw Records:** 128,976
- **Columns:** 21
- **Records after duplicate removal:** 120,229
- **Final analytical records:** 120,201
- **Analysis Period:** March 2022 – June 2022

### Key Features

| Feature | Description |
|---|---|
| Order ID | Unique identifier assigned to each order |
| Date | Date on which the order was placed |
| Status | Current order status |
| Fulfilment | Amazon or Merchant fulfillment |
| Sales Channel | Platform through which the order was received |
| Category | Product category |
| Size | Product size |
| Courier Status | Delivery progress status |
| Qty | Quantity ordered |
| Amount | Revenue generated |
| Ship City | Customer destination city |
| Ship State | Customer destination state |
| B2B | Indicates B2B or B2C transaction |
| Fulfilled-by | Fulfillment method |

---

## 🧹 Data Cleaning & Preprocessing

Several preprocessing techniques were applied to improve data quality.

### Cleaning Steps

- Identified and removed duplicate Order IDs.
- Detected approximately **6.78% duplicate records**.
- Removed unnecessary columns.
- Investigated missing values across important features.
- Applied business-rule-based treatment for `fulfilled-by`.
- Replaced missing currency values with `unknown`.
- Replaced missing Amount values with `0`.
- Removed records with incomplete geographical information.
- Converted Date into datetime format.
- Standardized categorical/text values.
- Removed leading and trailing spaces.
- Converted categorical text into a consistent uppercase format.
- Created additional temporal features:
  - Day Name
  - Month Name
  - Year

After preprocessing, the final dataset contained **120,201 records and 21 analytical features**.

---

## 📊 Exploratory Data Analysis

The project includes three major levels of analysis:

### 1. Univariate Analysis

Analysis of individual variables including:

- Order Status
- Fulfillment
- Sales Channel
- Product Category
- Product Size
- Courier Status
- Shipping State
- B2B transactions
- Monthly order activity
- Daily order activity
- Quantity distribution
- Revenue distribution

### 2. Bivariate Analysis

Relationships between:

- Status vs Quantity
- State vs Quantity
- Category vs Quantity
- State vs Revenue
- Category vs Revenue
- Fulfillment vs Revenue
- Courier Status vs Revenue
- Month vs Revenue
- Day vs Revenue

### 3. Multivariate Analysis

Advanced analysis including:

- Category & Sales Channel vs Revenue
- Category & Fulfillment vs Revenue
- Courier Status & Fulfillment vs Revenue
- Courier Status & Fulfillment vs Quantity
- Month & Day vs Revenue
- State-wise Sales vs Quantity

---

## 📈 Visualizations

The project includes multiple visualizations using **Matplotlib, Seaborn and Plotly**.

### Visual Analysis

- Distribution plots
- Bar charts
- Horizontal bar charts
- Pie/Donut charts
- Monthly sales analysis
- Daily sales analysis
- Category analysis
- State-wise analysis
- Revenue comparison
- Quantity comparison
- Fulfillment analysis
- Courier status analysis
- Multi-variable comparisons
- Geographical visualizations

---

## 🤖 AI-Powered Exploratory Data Analysis

An AI-assisted EDA section was also implemented to explore advanced visualization possibilities.

The analysis included geographical revenue visualization based on shipping states and explored advanced Plotly-based visualizations without relying on external GeoJSON files.

---

## 💡 Key Insights

- **T-Shirt** was the most frequently purchased product category.
- **M, L and XL** were among the most frequently purchased sizes.
- **Maharashtra** recorded the highest quantity sold and revenue contribution.
- **Karnataka and Telangana** were also major contributors to sales.
- **Amazon Fulfilment** handled significantly more orders than Merchant Fulfilment.
- **Amazon.in** dominated the sales channel.
- **B2B orders represented only 0.66%** of total transactions, indicating that the dataset was predominantly B2C.
- Order activity was concentrated between **April and June 2022**, with April recording the highest order volume.
- **Sunday** showed the highest order activity and strong revenue performance.
- Revenue was concentrated among a smaller number of high-performing states and product categories.
- Successful shipment and delivery statuses contributed the majority of revenue and quantity sold.

---

## 📌 Business Insights

The analysis suggests several potential business opportunities:

- Improve inventory planning for high-demand categories and sizes.
- Focus regional strategies on high-performing states.
- Optimize fulfillment operations in major markets.
- Use weekly purchasing patterns for targeted marketing campaigns.
- Develop strategies to increase B2B adoption.
- Monitor cancellation and return patterns to improve operational efficiency.
- Use geographical sales patterns for demand forecasting and inventory allocation.

---

## 🛠️ Tools & Technologies Used

### Programming & Analysis

- Python
- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn
- Plotly

### Analysis Techniques

- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Statistical Analysis
- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis
- Exploratory Data Analysis
- Geographical Analysis

---

## 📂 Project Structure

```text
Amazon-Sales-Analysis-Python/
│
├── 📁 images/
│   ├── sales_analysis.png
│   ├── category_analysis.png
│   ├── state_analysis.png
│   └── ...
│
├── 📁 notebooks/
│   └── Amazon_Sales_Analysis.ipynb
│
├── 📁 dataset/
│   └── amazon_sales.csv
│
├── 📄 requirements.txt
├── 📄 README.md
└── 📄 .gitignore
