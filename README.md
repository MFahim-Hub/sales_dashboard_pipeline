Sales Performance Analytics Pipeline
This project demonstrates a complete analytics workflow built from a raw 100,000 row sales dataset. The aim was to build a realistic pipeline similar to what a junior data analyst or analytics engineer would create in a professional environment: start with raw CSV data, validate it, clean and model it using SQL, test the results, and present the final insights in a Tableau dashboard.
The workflow uses the following tools:
Kaggle → Excel → DB Browser → DuckDB → Tableau → GitHub
All SQL, models, tests, exports, and visualisations are included in this repository.

Project Summary
The project begins with an initial exploration of the raw dataset in DB Browser for SQLite. This phase involved checking column types, identifying missing values, reviewing distinct values, and confirming that the import was successful.
The workflow then moves into DuckDB, where a staging model was created to clean and standardise the data. This included fixing data types, parsing dates, renaming columns, and resolving formatting issues. From this staging layer, three core analytical models were built:
•	sales_by_region – total sales, transactions, and average sale amount per region
•	daily_revenue – a daily revenue time series
•	sales_rep_performance – a ranked leaderboard of sales representatives
•	Sales By product – A leaderboard of highest item products
Data quality tests were run to ensure the dataset was reliable. These included checks for uniqueness, null values, negative values, and invalid dates.
The cleaned and modelled tables were exported to CSV and used to build a Tableau dashboard containing:
•	Three KPIs
•	Sales by region
•	Daily revenue trend
•	Sales representative performance
•	Sales Product performance
•	A structured layout with consistent formatting



The final result is a complete analytics pipeline showing the full journey from raw data to business insights.
Pipeline Overview
Code
Kaggle (Raw CSV)
        ↓
Excel (Initial exploration)
        ↓
DB Browser (Sanity checks and validation)
        ↓
DuckDB (Cleaning, staging, modelling, testing)
        ↓
CSV Exports (Analytics-ready tables)
        ↓
Tableau (Dashboard and insights)
        ↓
GitHub (Documentation and publishing)


 
Project Plan
1. Data Acquisition and Initial Understanding (Kaggle → Excel)
•	Download dataset
•	Explore structure, missing values, and column types
•	Define project goals and expected insights
Outcome: Clear understanding of the dataset.

2. Raw Data Validation (Excel → DB Browser)
•	Import CSV into DB Browser
•	Run sanity checks: preview rows, count records, inspect types
•	Identify nulls, duplicates, and unexpected values
•	Document issues to address later
Outcome: Validated raw dataset.

3. Data Cleaning and Modelling (DB Browser → DuckDB)
•	Upload CSV into Colab
•	Build the stg_sales staging model
•	Create core analytical models
•	Run data quality tests
•	Export final tables to CSV
Outcome: Clean, analytics ready dataset.

4. Visualisation and Insight Development (DuckDB → Tableau)
•	Import CSVs into Tableau
•	Build KPIs and charts
•	Design dashboard layout
•	Publish to Tableau Public
Outcome: Professional, interactive dashboard.

5. Documentation and Publishing (Pipeline → GitHub & LinkedIn)
•	Write project summary
•	Create README
•	Upload all files
•	Publish dashboard
•	Write LinkedIn post



Repository Structure
project/
│
├── 0 - Project Plan/
│   ├── Project Pipeline.docx
│   └── README.md
│
├── 1 - Excel/
│   └── Sales_100k.csv
│
├── 2 - DB Browser - SQL/
│   ├── Sales_data.db
│   ├── Sales_data_total_sales.sqbpro
│   └── Validation Checks.docx
│
├── 3 - DuckDB/
│   ├── 1. DuckDB SQL — Cleaning, Modelling & Testing (My Notes).docx
│   ├── Daily_Revenue.csv
│   ├── Sales_By_Region.csv
│   ├── Sales_Rep_Performance.csv
│   └── Stg_Sales.csv
│
├── 4 - Tableau/
│   ├── Sales Dashboard.png
│   ├── Sales Dashboard.pptx
│   └── STG_Sales.twb
│
└── README.md




Data Dictionary
Column	Type	Description
sales_id	TEXT	Unique transaction identifier
product_category	TEXT	Category of the product sold
sales_amount	DOUBLE	Revenue from the sale
discount	DOUBLE	Discount applied to the sale
sales_region	TEXT	Region where the sale occurred
sale_date	DATE	Date of the transaction
customer_age	INT	Age of the customer
customer_gender	TEXT	Gender of the customer
sales_rep	TEXT	Sales representative handling the transaction

Tableau Dashboard
Tableau (Please See Attached File in the Tableau section) 
The dashboard includes:
•	KPI - Total Sales
•	KPI - Total Transactions
•	KPI - Average Sale Amount
•	Sales by Region
•	Sales by Product
•	Daily Revenue Trend
•	Sales Representative Leaderboard

