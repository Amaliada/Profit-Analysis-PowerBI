# Profit-Analysis-PowerBI
Power BI interactive report analyzing sales, profit trends, and key business insights.  Data analysis and visualization project using Power BI to identify profitability drivers.  End-to-end Power BI project with dashboards, KPIs, and actionable recommendations.  Business intelligence report built in Power BI for sales and profit analysis.
# Profitability Analysis – Power BI Project

## 📖 Project Overview
This project showcases an **end-to-end Power BI report** built from scratch for *The Everything Company* to analyze profitability and identify areas for improvement.  
The Head of Finance requested a **data story** focusing on KPIs, trends, and actionable insights to guide business decisions.

The report follows a **Z-layout dashboard design**, combining high-level KPIs, trend analysis, detailed breakdowns, and interactive elements.

---

## 🎯 Objectives
- Review current product lines and identify **areas for improvement**.
- Pinpoint **low-performing products** and **unprofitable regions**.
- Provide **actionable recommendations** to increase profitability.

---

## 📊 KPIs
| KPI               | Objective                               | Data Source         |
|-------------------|-----------------------------------------|---------------------|
| **Profit**        | Financial driver of the business        | `Order Details.csv` |
| **Quantity**      | Measure of sales volume                 | `Order Details.csv` |
| **Order Volume**  | Distinct count of orders processed      | `List of Orders.csv`|

---

## 🛠 Tools & Technologies Used
- **Power BI Desktop** – Data visualization & dashboard creation  
- **Power Query** – Data cleaning & transformation  
- **CSV Files** – Source datasets (`List of Orders.csv`, `Order Details.csv`)  
- **DAX** – Measures & calculated columns  
- **Conditional Formatting** – Highlighting key patterns  
- **Kaggle Dataset** – E-commerce data  

---

## 📂 Project Structure in Power BI
1. **Data Preparation**
   - Cleaned and transformed raw CSV data using Power Query.
   - Formatted Profit and Amount as currency.
   - Joined datasets on `Order ID` with a *One-to-Many* relationship and cross filter direction set to **Both**.

2. **Visualizations**
   - **Multi-row Card** – KPIs: Profit, Quantity, # of Orders.
   - **Line & Stacked Column Chart** – Orders vs. Profit by Category over time.
   - **Matrix Heatmap** – Profit by Category and Sub-Category with conditional formatting.
   - **Scatter Chart** – Profitability by Customer with color scale for profit/loss.
   - **Tree Map** – Profitability by State.
   - **Key Influencers Chart** – Factors impacting sales amount.
   - **Q&A Visual** – Natural language query for ad-hoc analysis.

3. **Interactivity**
   - **Date Slicer** – Filter data by order date.
   - **Filters** – City, Customer Name, State, Category, Sub-Category.
   - **Play Axis** – Animated scatter chart by Sub-Category.

---

## 📌 Key Insights
- **Negative profitability** until October 2019.
- **Electronic Games** and **Tables** show consistent losses.
- 182 customers (~55%) have negative profitability.
- Loss-heavy customers are located mainly in **Madhya Pradesh** and **Maharashtra**.
- **Bookcases** and **Printers** are major revenue drivers.

---

## ✅ Recommendations
- **Address unprofitable product lines** – Review pricing and costs for Electronic Games and Tables.
- **Investigate high-loss customers** – Especially in Madhya Pradesh and Maharashtra.
- **Leverage top products** – Focus on Bookcases and Printers for upselling.
- **Refine pricing and discount policies** – Reduce unnecessary discounts for low-margin sales.

---

## 📷 Dashboard Preview
*(Add screenshots here once uploaded to repository)*  
Example:<img width="1317" height="798" alt="Screenshot 2025-08-09 172326" src="https://github.com/user-attachments/assets/7ed7a2ef-482f-4e01-ab39-7ba2c0bdb137" />

<img width="1336" height="797" alt="Screenshot 2025-08-09 173147" src="https://github.com/user-attachments/assets/6e97cd56-b2e0-4165-8009-c2de1dc50993" />



---

## 📚 Dataset Acknowledgements
This project uses an **E-commerce Data** dataset from Kaggle.  
Dataset: [Kaggle – E-commerce Data](https://www.kaggle.com/)  
Refer to Kaggle for licensing and original source information.

---

## 🚀 How to View the Report
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Interact with slicers, filters, and Q&A for exploration.

---
