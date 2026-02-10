🛒 Walmart Sales Data Analysis
📌 Project Overview

This project delivers a comprehensive end-to-end data analysis solution aimed at extracting actionable business insights from Walmart’s sales data.
By combining Python for data processing and PostgreSQL for advanced querying, the analysis answers key questions related to sales performance, customer behavior, and inventory trends across multiple branches and cities.

🎯 Key Objectives

🧹 Data Cleaning & Preprocessing
Used Python (Pandas) to detect and handle null values, correct inconsistencies, and ensure high data quality.

🧠 Feature Engineering
Created new features such as time_of_day, day_name, and month_name to analyze customer shopping patterns and peak sales periods.

🗄️ Database Integration
Designed a structured SQL schema and migrated the cleaned dataset into a MySQL database for efficient querying.


🧰 Tech Stack

Programming Language: 🐍 Python 3.x

Database: MySQL

Libraries: Pandas, Psycopg2, SQLAlchemy

Tools: 📒 Jupyter Notebook, 🛠️ pgAdmin / SQL Workbench

📁 Project Structure & Workflow
🔍 Data Discovery

Initial exploration of the dataset

Understanding variable distributions

Identifying missing or inconsistent values

🧪 Feature Engineering

⏰ Time of Day Analysis
Classified transactions into Morning, Afternoon, and Evening to identify peak shopping hours.

📅 Day & Month Extraction
Derived day and month names to analyze weekly trends and seasonal performance.

🏗️ Database Design

Created a well-structured SQL schema with:

Appropriate data types

Constraints such as PRIMARY KEY and NOT NULL

Efficiently loaded data from CSV → PostgreSQL

📈 Business Analysis (SQL)

Performed in-depth analysis to uncover insights such as:

🛍️ Product Analysis:
Identifying top-selling product lines and underperforming categories.

💰 Sales Trends:
Evaluating Revenue, COGS, and profitability across branches and cities.

👥 Customer Insights:
Segmenting customers by type and analyzing their contribution to total profit.

🚀 Outcome

This project demonstrates how Python + SQL can be used together to transform raw sales data into valuable business intelligence, supporting data-driven decision-making in retail environments.
