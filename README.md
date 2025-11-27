Customer Shopping Behaviour Analysis

📌 Overview

This project showcases a complete end-to-end data analytics workflow focused on understanding customer shopping behaviour.
It covers everything from loading raw data in Python to building a Power BI dashboard and creating a final presentation.
The goal is to identify patterns, trends, and insights that can guide business decisions such as customer segmentation, product strategy, and marketing optimization.

📂 Dataset

Name: `customer_shopping_behavior.csv`
Description: Contains transaction-level information such as customer demographics, product categories, purchase amounts, shopping frequency, and timestamps.
Objective: Analyze how customers shop, what drives purchases, and which segments contribute most to revenue.
Key Columns: Customer ID, Product Category, Quantity, Price, Payment Method, Date, Gender, Age Group, etc.

🛠 Tools & Technologies

Python: Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
SQL Databases: PostgreSQL / MySQL / SQL Server
Power BI: For dashboard and visuals
MS PowerPoint / Google Slides / Gamma:** For presentation
Git & GitHub: Version control and project documentation

🔍 Project Steps

1. Data Loading (Python)

 Imported dataset using Pandas
 Inspected data types, missing values, and dataset structure
 Generated initial summary statistics

2. Exploratory Data Analysis (EDA)**

 Analyzed purchase trends, seasonality, and product preferences
 Visualized customer patterns using histograms, bar charts, heatmaps, and time-series plots
 Identified outliers, correlations, and distribution patterns

3. Data Cleaning

 Handled missing values and duplicated records
 Fixed inconsistent categories and formatting issues
 Engineered new features (e.g., total spend, customer segments, day-of-week)
 Exported cleaned dataset for SQL and BI use

4. SQL Analysis

 Loaded cleaned dataset into SQL database (PostgreSQL/MySQL/SQL Server)
 Performed analytical SQL queries such as:
 Revenue trends by month
 Customer segmentation via demographics
 Product category performance
 High-value customer identification
 Validated Python EDA results using SQL outputs

5. Power BI Dashboard

 Connected cleaned dataset
 Created interactive visuals including KPIs, product performance charts, and customer segments
 Added slicers for gender, category, season, and age group
 Built a user-friendly dashboard highlighting key insights

6. Final Report

 Summarized findings, trends, and business recommendations
 Highlighted notable relationships, customer categories, and revenue drivers

7. Presentation

 Designed a clean and engaging slide deck
 Covered problem definition, methodology, insights, and actionable suggestions

📊 Dashboard

Add your dashboard screenshot or link here:
'customer_shopping_behaviour_dashboard.pbix'


📈 Results / Key Insights

 Identified top-performing product categories and seasonal demand patterns
 Highlighted the most profitable customer segments
 Found correlations between payment method, age group, and purchase size
 Revealed opportunities to improve marketing strategies and product placement
 Identified behaviour trends such as peak shopping days or gender-based category preferences


▶️ How to Run the Project

1. Clone the Repository

bash
git clone https://github.com/yourusername/customer-shopping-behaviour-analysis.git
cd customer-shopping-behaviour-analysis


2. Install Dependencies

bash
pip install -r requirements.txt


3. Run the Notebook

Open:

notebooks/customer_behavior_analysis.ipynb

4. Load Data into SQL

Use SQL scripts in the `sql/` folder
Create tables and import cleaned CSV
Run analytic queries using your preferred SQL client

5. Open Power BI Dashboard

 Open `customer_shopping_behaviour_dashboard.pbix` in Power BI Desktop
 Refresh data source if necessary

6. View the Presentation

 Slides located in the  folder
 Available in PPTX, PDF


📮 Contact

Your Name
Email: aryannjangid@gmail.com
LinkedIn: https://www.linkedin.com/in/aryan-jangid-208759363/




