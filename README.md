# Power BI Dashboard: Sales Analysis 

A hands-on Power BI project demonstrating data transformation, modeling, DAX measures, and interactive dashboard creation using real-world datasets.

## 📚 Overview
This project involves analyzing sales data from two datasets:
- `CustomerMaster.xlsx`
- `InvoiceData.txt`

The goal was to clean, model, and visualize the data to extract meaningful business insights such as sales trends, regional performance, and customer behavior.

---

## 🔧 Tools Used
- Microsoft Power BI Desktop
- Excel (.xlsx)
- Text File (.txt)
- DAX (Data Analysis Expressions)

---

## 🔄 Data Transformation Steps

1. **Import Data**
   - Created a blank Power BI report.
   - Imported both datasets via **Get Data > File > Excel / Text**.
   - Chose **"Transform Data"** to clean and prepare the data.

2. **Clean and Prepare Data**
   - Removed irrelevant columns.
   - Merged `Month`, `Day`, and `Year` into a single **Date** column using **Merge Columns** with delimiter `/`.
   - Changed data types (e.g., Date → Date, Quantity → Decimal).
   - Split columns where needed (e.g., split full name into First/Last Name) using **Split Column by Delimiter**.

3. **Apply Changes**
   - Clicked **Close & Apply** to load cleaned data into the model.

---

## 🔗 Data Modeling

- Created a relationship between `CustomerMaster` and `InvoiceData` tables using **CustomerID** as the primary key.
- Verified relationship direction and cardinality (One-to-Many).

---

## 💡 DAX Measures & Calculated Columns

Created the following DAX expressions:
- `Total Sales`: `SUM(Sales[Amount])`
- `Total Quantity`: `SUM(Sales[Quantity])`
- `Average Price`: `DIVIDE(SUM(Sales[Amount]), SUM(Sales[Quantity]))`
- `Customer Count`: `DISTINCTCOUNT(CustomerMaster[CustomerID])`

> These measures enabled dynamic calculations across visuals.

---

## 📊 Dashboard Visualizations

Designed an interactive dashboard with the following visuals:
- **Bar Charts**: Sales by Province and Customer Segment
- **Line Chart**: Monthly Sales Trend over time
- **Map Visualization**: Sales distribution by province
- **Cards**: Key metrics like Total Sales, Total Quantity, and Customer Count

All visuals are filtered interactively using slicers (e.g., Month, Province).

---

## 📄 Project Deliverables
- `PowerBI_Business_Intelligence.pdf` – Step-by-step documentation of the process.
- `powerbi.pdf` – Exported version of the final dashboard.
- `CustomerMaster.xlsx` and `InvoiceData.txt` – Datasets used 

---

## 🎯 Learning Outcomes
- Gained hands-on experience in **data cleaning**, **modeling**, and **visualization**.
- Mastered **Power BI’s Query Editor** and **DAX functions**.
- Learned how to create **interactive dashboards** for business intelligence.

---

