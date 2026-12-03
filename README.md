
# Online Retail Sales Analysis

## Project Overview

This project was developed as part of the Year 4 Data Visualisation and Communication module at CCT College Dublin.

The project analyses a real-world online retail dataset from a gift wholesaler. Its purpose is to transform transactional data into meaningful visual insights that support business decisions and help managers understand sales performance, customer behaviour and market trends.

## Project Objectives

- Assess data quality and identify potential data issues.
- Clean and prepare transactional data for analysis.
- Explore sales performance across products, customers and countries.
- Identify sales trends and purchasing patterns.
- Create clear and informative static visualisations.
- Develop an interactive dashboard to support business decision-making.
- Communicate key findings, recommendations and limitations.

## Dataset

The Online Retail dataset was provided by the lecturer through the module's Moodle page.

The original dataset contains 541,909 transaction lines and eight variables:

- Invoice number
- Stock code
- Product description
- Quantity
- Invoice date
- Unit price
- Customer ID
- Country

Following data cleaning and feature engineering, the final analytical dataset contains 522,538 transaction lines and 12 variables.

The original dataset is not included in this repository. It must be obtained separately and placed inside the `data/` directory.

## Methodology

The project follows a structured analytical process:

1. Data import and initial exploration.
2. Data quality assessment.
3. Statistical outlier analysis using the IQR method.
4. Data cleaning and preparation.
5. Feature engineering.
6. Exploratory data analysis.
7. Static and interactive visualisation.
8. Interactive dashboard development.
9. Business recommendations and critical evaluation.

## Static Visualisations

The project uses different visualisation techniques to investigate specific business questions:

| Visualisation | Purpose |
|---|---|
| Line chart | Identify monthly sales trends |
| Horizontal bar chart | Compare product performance |
| Treemap | Explore geographical sales contributions |
| Heatmap | Identify purchasing patterns by day and hour |
| Histogram | Examine the distribution of order values |
| Scatter plot | Explore customer purchase frequency and spending |
| Box plot | Assess statistical outliers |

## Interactive Dashboard

The dashboard was developed using Plotly and ipywidgets.

It includes four key performance indicators:

- Total merchandise sales value
- Total orders
- Identifiable customers
- Average order value

The dashboard also includes:

- Interactive monthly sales chart.
- Interactive top 10 products chart.
- Geographical sales treemap.
- Purchasing activity heatmap.
- Country filter.
- Start and end date filters.
- Reset filters button.
- Interactive hover information.

All dashboard visualisations and performance indicators respond to the shared country and date filters.

## Key Findings

- Approximately £10 million in merchandise sales.
- 19,771 unique orders.
- 4,333 identifiable customers.
- Average order value of £505.87.
- Median order value of £302.20.
- November 2011 recorded the highest monthly sales value.
- The United Kingdom accounted for 84.77% of merchandise sales.
- The Regency Cakestand 3 Tier was the highest-performing product by sales value.
- Customer purchase frequency and total spending showed a strong positive relationship.

## Business Recommendations

The findings support potential improvements in:

- Inventory and seasonal demand planning.
- Product availability and promotional strategies.
- International market development.
- Customer retention and loyalty programmes.
- Operational planning based on purchasing activity.

## Limitations

The dataset covers approximately one year, limiting the identification of long-term trends and recurring seasonal patterns.

Missing customer identifiers restrict customer-level analysis. Product costs and profit margins are also unavailable.

Merchandise sales values should not be interpreted as net revenue or profit.

## Technologies and Tools

- Python
- Anaconda
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Squarify
- Plotly
- ipywidgets
- OpenPyXL
- Git and GitHub

## Project Structure

```text
Online-Retail-Sales-Analysis/
├── data/
├── notebooks/
│   └── online_retail_analysis.ipynb
├── outputs/
├── .gitignore
├── README.md
└── requirements.txt
```

## Installation and Usage

### 1. Clone the repository

Clone the GitHub repository and open the project directory.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

Place the original dataset in the following location:

```text
data/Online Retail.xlsx
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the analysis

Open `notebooks/online_retail_analysis.ipynb`.

Restart the kernel and run all cells in sequence.

The notebook contains the complete data preparation process, exploratory analysis, static visualisations, interactive dashboard, business recommendations, limitations and academic references.

## Academic References

Harvard-style references and in-text citations are included in the notebook to support the statistical methods, visualisation techniques and technologies used.

## Project Status

Completed – Data Visualisation and Communication CA2.

## Academic Information

- Institution: CCT College Dublin
- Programme: BSc (Honours) in Computing and IT
- Year: 4
- Module: Data Visualisation and Communication
- Assessment: CA2
