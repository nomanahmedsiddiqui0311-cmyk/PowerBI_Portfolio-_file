# Power BI Portfolio: Sales Analysis Dashboard

This repository contains a professional Power BI dashboard created on the Superstore dataset.  
The dashboard is designed for portfolio and interview purposes, showcasing a comprehensive sales analysis across states, regions, categories, sub-categories, and fiscal years.

**File:** `Sales Analysis.pbix`

---

## 📄 Dashboard Pages Overview

### 1. SALES ANALYSIS DASHBOARD
**Purpose:** Executive-level overview of sales and profitability.

**Visuals & Measures:**
- Total Sales, Total Profit, and Total Quantity by State  
- Total Sales and Total Profit by Region  
- Total Sales by Fiscal Year, Month, and Segment  
- KPI Cards for key metrics  
- Slicers: Year, Region, Segment, Ship Mode

---

### 2. SALES CATEGORIES DASHBOARD
**Purpose:** Deep-dive into product categories and sub-categories.

**Visuals & Measures:**
- Total Sales, Total Profit, and Total Quantity by Sub-Category and Category  
- Total Sales by Category and Segment  
- Top 5 Products by Total Sales  
- Total Sales by Sub-Category  
- KPI Cards for selected category metrics  
- Slicers: Category, Sub-Category, Year, Segment

---

### 3. SALES ANALYSIS REPORT
**Purpose:** Fiscal year analysis and customer insights.

**Visuals & Measures:**
- Fiscal Year matrix with YoY Growth  
- Category/Sub-Category P&L Matrix (Total Sales, Profit, Cost, Margin %)  
- Customer and Ship Mode insights  
- KPI Cards for key metrics  
- Slicers: Fiscal Year, State, City, Segment, Ship Mode

---

## 📅 Calendar & Fiscal Year Handling
- A Calendar table was created with Year, Quarter, Month, Date, and Fiscal Year columns.  
- Fiscal Year is defined from April to March.  
- Dataset covers 5 fiscal years (2014–2017 fiscal years → 2013–2018 calendar years).  
- All time intelligence calculations (YoY Growth, Trends) are based on this fiscal year configuration.

---

## 🧮 Measures Used
- **Total Sales** = SUM(Sales[Sales])  
- **Total Profit** = SUM(Sales[Profit])  
- **Total Quantity** = SUM(Sales[Quantity])  
- **Total Cost** = Total Sales − Total Profit  
- **Profit Margin %** = DIVIDE(Total Profit, Total Sales)  
- **YoY Growth** = (Current Year Sales − Previous Year Sales) ÷ Previous Year Sales  

---

## 🔹 Portfolio Notes
- Page-specific slicers are used for better clarity and control.  
- KPI cards summarize key metrics at a glance.  
- Professional layout:  
  - Page 1 → Executive Overview (State & Region trends)  
  - Page 2 → Product / Category Analysis  
  - Page 3 → Fiscal Year + Category P&L + Customer insights  
- Matrix tables provide structured P&L style reporting.  
- Conditional formatting applied for Profit and Margin % for clarity.

---

## 📂 Repository Contents
- `Sales Analysis.pbix` → Full Power BI Dashboard  
- `README.md` → This file with project description  

---

**Note:** This dashboard is designed for portfolio presentation and demonstrates advanced Power BI skills, including time intelligence, fiscal year handling, multi-page analysis, KPIs, slicers, and matrix reporting.