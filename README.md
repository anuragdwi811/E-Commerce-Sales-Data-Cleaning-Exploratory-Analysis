# E-Commerce Sales Data Cleaning & Exploratory Analysis

**Tools:** Python | Pandas | Matplotlib

A Python-based e-commerce analytics project focused on data cleaning, exploratory data analysis (EDA), KPI analysis, sales trends, regional performance, product and category analysis, and business insights.

The project uses Pandas for data preparation and analysis, Matplotlib for visualization, and a GitHub-hosted CSV dataset loaded directly into Python.

---

## 1. Project Overview

The objective of this project is to transform raw e-commerce sales data into meaningful business insights through Python-based data analysis.

**Analysis Period:** 2023–2025 (January–October 2025)

**Project Workflow:**

GitHub CSV Dataset → Pandas Data Loading → Data Cleaning → Exploratory Data Analysis → KPI Analysis → Business Insights & Recommendations

### Project Deliverables

- Raw e-commerce sales dataset (CSV).
- Python Jupyter Notebook for data cleaning and analysis.
- Exploratory Data Analysis (EDA).
- Business KPI calculations and sales analysis.
- Business Insights & Recommendations (PDF).

### Project Files

| File | Description |
|---|---|
| [Python Analysis Notebook](Ecommerce%20Sales%20Project.ipynb) | Complete Python analysis |
| [Raw Dataset (CSV)](ecom_sales_dataset.csv) | Original e-commerce sales data |
| [Business Insights & Recommendations (PDF)](Business%20Insights%20%26%20Recommendations.pdf) | Business findings and recommendations |

---

## 2. Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data cleaning, transformation and analysis |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive Python analysis |
| GitHub | Dataset hosting and project version control |

---

## 3. Dataset Overview

The project uses an e-commerce sales dataset containing transaction-level information.

Key data fields include:

- Order details and order dates.
- Customer and geographical information.
- Product and category details.
- Quantity and unit price.
- Discount information.
- Order status.

**Dataset:** [View Raw CSV Dataset](https://raw.githubusercontent.com/anuragdwi811/E-Commerce-Sales-Data-Cleaning-Exploratory-Analysis/main/ecom_sales_dataset.csv)

The dataset is loaded directly from GitHub using Pandas, eliminating the need for manual dataset downloads.

---

## 4. Data Cleaning & Preparation

Key data preparation activities include:

- Loading and inspecting raw sales data.
- Checking dataset dimensions and data types.
- Identifying and handling duplicate records.
- Handling missing and inconsistent values.
- Standardizing data fields.
- Converting columns into appropriate data types.
- Creating calculated fields for sales analysis.
- Preparing data for exploratory analysis.

---

## 5. Exploratory Data Analysis & Business KPIs

The analysis evaluates e-commerce sales performance across multiple business dimensions.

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
| Overall Sales Analysis | Evaluate overall revenue performance |
| State-wise Analysis | Identify major geographical markets |
| Category-wise Analysis | Understand category revenue contribution |
| Product Analysis | Identify top-performing products |
| Order Status Analysis | Evaluate order fulfilment performance |
| Monthly Sales Analysis | Identify monthly sales trends |
| Quarterly Sales Analysis | Evaluate quarterly performance |
| Yearly Sales Analysis | Understand annual sales trends |

---

## 6. Business Insights & Recommendations

The analysis identified several important business findings:

- Revenue increased significantly in 2025 compared with the same period in 2024.
- Maharashtra, Karnataka and New Delhi were the major revenue-contributing states.
- Laptops, Smartphones and Electronics contributed approximately 88.65% of total revenue.
- Premium laptops and smartphones featured among the top revenue-generating products.
- Approximately 91.81% of orders were marked as Delivered.
- July 2025 recorded the highest monthly sales.
- Q3 2025 recorded the highest quarterly sales among the analyzed quarters.

Recommendations focus on revenue growth, regional performance, category diversification, product availability, order fulfilment and discount optimization.

**Detailed Report:** [Business Insights & Recommendations (PDF)](Business%20Insights%20%26%20Recommendations.pdf)

---

## 7. How to Run This Project

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Internet connection

### Step 1: Clone the Repository

```bash
git clone https://github.com/anuragdwi811/E-Commerce-Sales-Data-Cleaning-Exploratory-Analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd E-Commerce-Sales-Data-Cleaning-Exploratory-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas matplotlib notebook
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Ecommerce Sales Project.ipynb` and run the notebook cells.

**Note:** The notebook loads the CSV dataset directly from GitHub using `pd.read_csv()`. An active internet connection is required. Manual dataset downloading is not necessary.

---

## 8. Project Structure

```text
E-Commerce-Sales-Data-Cleaning-Exploratory-Analysis/
│
├── Business Insights & Recommendations.pdf
├── Ecommerce Sales Project.ipynb
├── ecom_sales_dataset.csv
└── README.md
```

---

## 9. Key Takeaways

This project demonstrates a practical Python-based data analysis workflow, covering data cleaning, preparation, exploratory analysis, KPI calculation, sales performance evaluation and business interpretation.

It also demonstrates direct integration of publicly hosted GitHub CSV data into Pandas, making the analysis easier to reproduce and execute on different systems.

---

**Project Focus:** Data Cleaning | Exploratory Data Analysis | Business Analytics | Sales Performance Analysis | Python
