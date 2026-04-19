# supply-chain-efficiency-dashboard-powerbi
Power BI dashboard analyzing inventory, supplier performance, and supply chain efficiency

📌 Project Overview

This project presents a comprehensive **Supply Chain Efficiency & Inventory Optimization Dashboard** built using Power BI.
It enables businesses to monitor inventory levels, evaluate supplier performance, track delivery efficiency, and improve demand forecasting accuracy.

The dashboard is designed to support **data-driven decision-making** for supply chain, operations, and inventory management teams.

🎯 Objective

* Optimize inventory levels to reduce stockouts and overstocking
* Improve supplier delivery performance
* Monitor demand forecasting accuracy
* Reduce inventory holding costs
* Enhance overall supply chain efficiency

🏢 Business Use Case

Organizations often face challenges such as:

* Frequent stockouts leading to lost sales
* Excess inventory increasing holding costs
* Delayed supplier deliveries affecting operations
* Inaccurate demand forecasting

This dashboard provides actionable insights to address these challenges and improve operational performance.


👥 Target Users

* Supply Chain Analysts
* Inventory Analysts
* Operations Managers
* Procurement Teams
* Business Analysts
* Warehouse Managers


🛠️ Tools & Technologies Used

* Power BI
* Microsoft Excel
* Power Query (Data Transformation)
* DAX (Data Analysis Expressions)


📂 Dataset Description

The dataset contains 100 rows of simulated supply chain data with the following key attributes:

* Product details (ID, Name, Category)
* Supplier information
* Warehouse and regional data
* Inventory metrics (Opening, Incoming, Closing Stock)
* Reorder levels and stock status
* Delivery performance and lead time
* Demand forecast vs actual demand
* Inventory cost and turnover metrics


🔄 Data Preparation (Power Query)

The following data transformation steps were performed:

* Removed null and irrelevant values
* Standardized text fields (Supplier, Category, Location)
* Corrected data types (Date, Numeric, Percentage)
* Removed duplicate records
* Created structured time fields (Month, Quarter, Year)
* Formatted cost and percentage columns
* Cleaned and renamed columns for consistency

📐 Data Modeling

* Single-table model used for simplicity
* Optimized for fast performance and easy visualization
* Measures created using DAX for dynamic calculations

📊 Key DAX Measures

* Total Inventory
* Total Units Sold
* Stockout Count
* Reorder Count
* Average Lead Time
* On-Time Delivery %
* Forecast Accuracy %
* Inventory Holding Cost
* Inventory Turnover Ratio

📈 Dashboard Features

🔝 KPI Indicators

* Total Inventory Value
* Units Sold
* Stockout Incidents
* On-Time Delivery Rate
* Forecast Accuracy
* Inventory Turnover Ratio

📊 Visual Insights

Each visual answers a key business question:

* Which product categories are overstocked or understocked?
* Which suppliers are meeting delivery timelines and which are causing delays?
* How are inventory levels and sales trending over time?
* What proportion of deliveries are on time versus delayed?
* How does actual demand compare with forecasted demand?
* Which products require immediate attention based on stock levels and lead time?

 🎛️ Interactive Filters (Slicers)

* Region
* Supplier
* Product Category
* Warehouse Location
* Month

🎨 Dashboard Design

* Clean corporate layout
* Color-coded performance indicators:

  * Green → Good performance
  * Red/Orange → Issues and delays
* Consistent fonts and alignment
* Easy-to-read KPI cards and charts

📊 Key Insights Derived

* Identified products with high stockout risk
* Highlighted suppliers with delayed deliveries
* Detected gaps between forecasted and actual demand
* Analyzed inventory distribution across categories
* Evaluated supply chain efficiency across regions

📸 Dashboard Preview

![Dashboard Preview](Dashboard.png)

🚀 How to Use This Project

1. Download the dataset from the **Data** folder
2. Open the `.pbix` file in Power BI Desktop
3. Refresh the data if needed
4. Interact with filters and visuals
5. Analyze insights and trends

💼 Resume Value

This project demonstrates:

* Business problem-solving using data
* Power BI dashboard development
* Supply chain analytics knowledge
* Data cleaning and transformation skills
* DAX-based KPI development

🔮 Future Enhancements

* Add real-time data integration
* Implement advanced forecasting models
* Build drill-through and tooltip pages
* Integrate supplier scoring models

📢 Conclusion

This dashboard provides a complete view of supply chain performance, enabling organizations to make informed decisions, optimize inventory, and improve operational efficiency.

