# E-Commerce Sales Data Cleaning & Exploratory Analysis

**Tools:** Python | Pandas | Matplotlib

A Python-based e-commerce analytics project focused on data cleaning, exploratory data analysis (EDA), KPI analysis, sales trends, regional performance, product and category analysis, and business insights.

The project uses Pandas for data preparation and analysis, Matplotlib for data visualization, and a publicly accessible GitHub CSV file as the direct data source. This allows users to execute the analysis script on their own systems without manually downloading the dataset.

---

## 1. Project Overview

The objective of this project is to transform raw e-commerce sales data into meaningful business insights through Python-based data analysis.

The analysis follows a structured workflow:

**GitHub CSV Data Source → Pandas Data Loading → Data Cleaning → Exploratory Data Analysis → KPI Analysis → Business Insights & Recommendations**

### Project Deliverables

- Raw e-commerce sales dataset in CSV format.
- Python script covering data loading, cleaning and analysis.
- Direct CSV data integration from GitHub.
- Exploratory Data Analysis (EDA).
- Sales and business KPI analysis.
- Regional, category and product performance analysis.
- Monthly, quarterly and yearly sales trend analysis.
- Business Insights & Recommendations PDF.

---

## 2. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data loading, cleaning, transformation and analysis |
| Matplotlib | Data visualization |
| GitHub | Dataset hosting and project version control |
| CSV | Raw data storage format |

---

## 3. Dataset Overview

The project uses an e-commerce sales dataset containing transaction-level information.

The dataset includes information related to:

- Order details and order dates.
- Customer and geographical information.
- Product and category details.
- Quantity and unit price.
- Discount information.
- Order status.

**Data Source:** [View Raw Dataset (CSV)](https://github.com/anuragdwi811/E-Commerce-Sales-Data-Cleaning-Exploratory-Analysis/blob/main/ecom_sales_dataset.csv)

The CSV file is loaded directly into Pandas using its GitHub raw URL.

---

## 4. Data Loading & Reproducibility

One important implementation in this project is direct CSV integration from GitHub.

Instead of requiring users to download the dataset manually, Pandas reads the raw CSV file directly from its public GitHub URL.

```python
import pandas as pd

# Load CSV directly from GitHub
url = "PASTE_RAW_CSV_GITHUB_URL"

df = pd.read_csv(url)

# Preview dataset
print(df.head())

# Check dataset dimensions
print(df.shape)
```

This makes the project easier to reproduce and allows other users to run the analysis script using their own systems.

**Note:** An active internet connection and the required Python libraries are needed to execute the script.

---

## 5. Data Cleaning & Preparation

The raw dataset was processed to improve data quality and prepare it for analysis.

Key activities include:

- Loading and inspecting raw sales data.
- Checking dataset dimensions and data types.
- Handling duplicate records.
- Standardizing and cleaning data fields.
- Handling missing and inconsistent values.
- Converting columns into appropriate data types.
- Creating calculated fields for sales analysis.
- Preparing the cleaned dataset for exploratory analysis.

---

## 6. Exploratory Data Analysis & Business KPIs

The analysis focuses on understanding sales performance through multiple business dimensions.

### Key Performance Indicators

- Total Sales Revenue
- Total Orders
- Total Units Sold
- Average Order Value (AOV)
- Average Selling Price
- Total Discount Amount

### Business Analysis Areas

| Analysis | Business Objective |
|---|---|
| Overall Sales Analysis | Understand overall revenue performance |
| State-wise Analysis | Identify major geographical markets |
| Category-wise Analysis | Evaluate category revenue contribution |
| Product Analysis | Identify top-performing products |
| Order Status Analysis | Understand order fulfilment performance |
| Monthly Sales Analysis | Identify monthly sales trends |
| Quarterly Sales Analysis | Evaluate quarterly performance |
| Yearly Sales Analysis | Understand long-term revenue trends |

---

## 7. Business Insights & Recommendations

The analysis identified several important business findings:

- Revenue increased significantly during 2025 compared with the same period in 2024.
- Maharashtra, Karnataka and New Delhi were the major revenue-contributing states.
- Laptops, Smartphones and Electronics accounted for approximately 88.65% of total revenue.
- Premium laptops and smartphones featured among the top revenue-generating products.
- Approximately 91.81% of orders were marked as Delivered.
- July 2025 recorded the highest monthly sales.
- Q3 2025 recorded the highest quarterly sales among the analyzed quarters.

Based on these findings, business recommendations were developed around revenue growth, regional performance, category diversification, product availability, order fulfilment and discount optimization.

**Detailed Report:** [View Business Insights & Recommendations (PDF)](PASTE_PDF_GITHUB_URL)

---

## 8. How to Run This Project

Follow these steps to execute the project on your local system.

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Navigate to the project directory**

```bash
cd ecommerce-sales-data-cleaning-exploratory-analysis
```

**Step 3: Install required libraries**

```bash
pip install pandas matplotlib
```

**Step 4: Run the Python script**

```bash
python YOUR_PYTHON_FILE.py
```

The script will load the CSV dataset directly from GitHub and execute the data cleaning and analysis workflow.

No manual dataset download is required.

---

## 9. Project Structure

```text
E-Commerce-Sales-Data-Cleaning-Exploratory-Analysis/
│
├── data/
│   └── ecommerce_sales.csv
│
├── python/
│   └── ecommerce_sales_analysis.py
│
├── reports/
│   └── Business_Insights_Recommendations.pdf
│
└── README.md
```

*Folder and file names should match the actual repository structure.*

---

## 10. Key Takeaways

This project demonstrates an end-to-end Python-based data analysis workflow, covering raw data inspection, data cleaning, preparation, exploratory analysis, KPI calculation, visualization and business interpretation.

It also demonstrates how publicly hosted GitHub datasets can be integrated directly into Pandas to make analytical scripts easier to reproduce and execute across different systems.

---

**Project Focus:** Data Cleaning | Exploratory Data Analysis | Business Analytics | Sales Performance Analysis | Python
