# Sales and Customer Intelligence Dashboard

## Overview

This project presents a comprehensive Power BI dashboard designed to analyze sales performance, customer behavior, and return trends. It combines data modeling, DAX calculations, and interactive visuals to deliver actionable business insights.

The dashboard enables users to monitor KPIs, identify trends, and make data-driven decisions.

---

## Project Objective

The objective of this project is to:

- Analyze overall sales performance  
- Understand customer behavior and segmentation  
- Track returns and product quality issues  
- Apply time intelligence (YTD, YoY, MoM)  
- Build an interactive and insight-driven dashboard  

---

## Dashboard Highlights

### Key KPIs

- Total Sales: 119.82K  
- Units Sold: 748  
- Total Returns: 5  
- Return Rate: 0.04  

---

### Sales Analysis

- Total Sales by Year-Month (trend analysis)  
- Sales by Region (West, East, South, North)  
- Sales by Category (Furniture, Technology, Office Supplies)  
- Sales by Subcategory  

---

### Customer Insights

- Top customers by sales  
- Total customers and total orders  
- Average sale per transaction  
- Sales distribution by customer segment:
  - Consumer  
  - Corporate  
  - Home Office  

---

### Returns Analysis

- Total returns by reason:
  - Late Delivery  
  - Defective  
  - Wrong Item  
  - Customer Changed Mind  

- Return trends compared with sales over time  

---

### Time Intelligence Metrics

- Sales YTD  
- Year-over-Year (YoY) Growth  
- Month-over-Month (MoM) Growth  

---

## Data Model

- Star schema design  
- Fact tables:
  - Sales_Fact  
  - Returns_Fact  

- Dimension tables:
  - Customer_Dim  
  - Product_Dim  
  - Region_Dim  
  - Date_Dim  

- Relationships defined using primary and foreign keys  

---

## DAX Measures

### Core Measures

- Total Sales = SUM(Sales_Fact[totalamount])  
- Units Sold = SUM(Sales_Fact[unitssold])  
- Total Orders = DISTINCTCOUNT(Sales_Fact[salesid])  

---

### Customer Measures

- Total Customers = DISTINCTCOUNT(Customer_Dim[email])  
- Avg Sale per Transaction = AVERAGEX(Sales_Fact, Sales_Fact[totalamount])  

---

### Returns Measures

- Total Returns = COUNT(Returns_Fact[salesid])  
- Return Rate % = DIVIDE([Total Returns], [Units Sold])  

---

### Time Intelligence

- Sales YTD  
- Sales Last Year (LY)  
- YoY Growth  
- Sales Last Month (LM)  
- MoM Growth  

---

### Advanced Measures

- High Value Sales  
- Revenue Check (using SUMX)  
- Top Customer Sales  

---

## Filters and Interactivity

- Year filter (2024, 2025)  
- Region filter  
- Category and Subcategory filters  
- Customer segment filter  

---

## Key Insights

- Sales show a declining trend across months  
- Certain regions (e.g., West) generate higher revenue  
- Office Supplies contribute a significant portion of sales  
- Returns are relatively low, indicating good product quality  
- Customer segmentation helps identify high-value customers  
- YoY growth is strong, indicating business expansion  

---

## Tools Used

- Power BI Desktop  
- Power Query  
- DAX (Data Analysis Expressions)  

---

## Use Cases

- Sales performance tracking  
- Customer segmentation analysis  
- Business intelligence reporting  
- Portfolio and academic projects  

---

## Limitations

- Static dataset  
- Limited real-time integration  
- No predictive analytics  

---

## Future Improvements

- Add forecasting and predictive models  
- Integrate real-time data sources  
- Enhance dashboard interactivity  
- Add drill-through and advanced reports  

---

## Conclusion

This project demonstrates the use of Power BI for building a complete business intelligence solution. It combines data modeling, DAX, and visualization to provide meaningful insights into sales and customer behavior.
