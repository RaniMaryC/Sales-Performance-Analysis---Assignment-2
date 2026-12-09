# Sales Performance Analysis Dashboard

## 📌 Introduction
This project is a Power BI dashboard for Sales & Profit Analysis. It helps analyze sales, profit, and target achievement across categories, sub-categories, states, and time periods through interactive visuals and slicers.

## 🎯 Objective
- Analyze Sales vs Target performance
- Identify top performing Categories, Sub-Categories, and States
- Visualize Monthly Sales Trend and Profit Margin
- Provide interactive filtering with Slicers

## 🛠️ Tools & Technologies
- Power BI Desktop
- DAX (Data Analysis Expressions)
- Excel / CSV Data

## 📊 DAX Calculations

### Calculated Columns
1. **Category Type**
   ```dax
   Category Type = [Category] & " - " & [Sub-Category]Revenue per Orderdax   Revenue per Order = [Amount] * [Quantity]Sales Categorydax   Sales Category = IF([Amount] > AVERAGE('Order Details'[Amount]), "Above Average", "Below Average")Measures
Order Countdax   Order Count = DISTINCTCOUNT('Order Details'[Order ID])Average Profit in Delhidax   Average Profit in Delhi = CALCULATE(AVERAGE('Order Details'[Profit]), 'List of Orders'[City] = "Delhi")Year-to-Date (YTD) Salesdax   Year-to-Date (YTD) Sales = TOTALYTD(SUM('Order Details'[Revenue per Order]), 'List of Orders'[Order Date])📈 Visualizations
Sales Target Achievement by Category - Clustered Column ChartMax Profit Margin by Sub-Category - Donut ChartMonthly Sales Trend - Line ChartProfit vs Quantity by Sub-Category - Scatter ChartTotal Sales Amount and Target - CardsSales Performance Matrix - MatrixGeographic Sales Analysis - MapSales Distribution by Sub-Category - TreemapOrder Count Analysis by State - Funnel Chart🎨 Dashboard Layout
Title: Sales & Profit AnalysisTop Row: KPI Cards - Total Sales, Sum of Target, Minimum TargetMiddle Row: Scatter, Treemap, FunnelBottom Row: Area Chart, Donut, Bar ChartSlicers: State, Sub-Category, Year (Button Slicer)Design: Aligned grid, clean background, thick border🚀 How to Use
Open Power BI fileUse Slicers to filter by State, Sub-Category, YearView KPIs and charts for insights

📚 Key Learning

<img width="1151" height="742" alt="image" src="https://github.com/user-attachments/assets/65b6c9f0-a24b-4f9e-be31-0fddd5b616fa" />













 Calculated Columns & MeasuresPower BI Visualizations & FormattingDashboard Alignment, Background, SlicersData Modeling & Relationships📊 Key Insights
Sales vs Target shows overall performance and gap.Category & Sub-Category analysis identifies best and worst performers.Profit vs Quantity shows higher quantity does not always mean higher profit.Monthly trend and YTD sales show growth and peak months.Geographic and Treemap insights show top regions and products.
