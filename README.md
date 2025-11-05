Smart Inventory Management for E-Commerce
Project Overview

This project focuses on building a data-driven inventory management system for e-commerce businesses. Using transaction-level data from a Kaggle dataset, the project identifies demand patterns, cleans and transforms raw data, and applies machine learning models to forecast inventory levels. The insights are visualized using Tableau dashboards for real-time decision-making.

Smart-Inventory-Management-for-…
Objectives

Analyze historical sales data to identify seasonality and demand cycles.

Predict future inventory needs using ML models like Random Forest.

Visualize key metrics and forecasting outputs via Tableau dashboards.

Reduce stockouts & overstocking by applying proactive strategies.


Smart-Inventory-Management-for
Dataset Details
Feature	Description
Records	~530,000 transactions
Time Range	Dec 2010 – Dec 2011
Source	Kaggle – E-commerce Retail Dataset
Key Columns	InvoiceNo, StockCode, Description, Quantity, UnitPrice, Country, InvoiceDate
New Features	Sales (Quantity × UnitPrice), Time-based components


Smart-Inventory-Management-for-…

Tools & Technologies Used
Category	Tools
Data Analysis	Python (Pandas, NumPy)
Machine Learning	Random Forest, Decision Tree, Linear Regression
Visualization	Tableau, Plotly, Matplotlib
Forecasting	Time-series modeling (Planned: ARIMA, Prophet)
Workflow	Jupyter Notebook


Smart-Inventory-Management-for-…

Data Cleaning & Feature Engineering

Removed cancelled orders (Invoice ID contains 'C')
Removed negative prices and invalid quantities
Dropped null values
Created new metrics:

Sales = Quantity × UnitPrice

QuantityInv (inventory projections)

Time-based features (Month, Day, Hour)


Smart-Inventory-Management-for-…
Exploratory Data Analysis – Key Insights
Insight	Observation
Country Trends	91.5% of orders from the UK
Top Product	WHITE HANGING HEART T-LIGHT HOLDER
Sales Trend	Highest sales in Nov–Dec, lowest in January
Price Range	Most transactions between £1–£15

Smart-Inventory-Management-for-…

Forecasting Models & Results
Model	R² Score	MAE	MSE
Random Forest (Best)	0.59	6.72	1904.82
Decision Tree	0.48	8.45	2156.31
Linear Regression	0.15	11.32	4187.65
Random Forest captured non-linear demand patterns effectively.			

Smart-Inventory-Management-for-…

			
Business Impact & Recommendations

Implement Random Forest for product-level demand prediction
Prioritize high-velocity SKUs to prevent stockouts
Create seasonal stock strategies (especially before Nov–Dec)
Use Tableau dashboards for real-time monitoring

Smart-Inventory-Management-for-…

Future Enhancements

Integrate real-time inventory tracking (IoT/API)

Apply ARIMA or Prophet for time-series forecasting

Expand to multi-warehouse inventory optimization

Automate alerts for low stock / overstock using dashboards
